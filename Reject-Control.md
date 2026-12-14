## 중복 HTTP 요청 제어

같은 IP에서 짧은 시간에 같은 서비스를 반복해서 호출하면 Java Agent가 요청을 제한할 수 있습니다. Collector는 공통 정책과 차단 목록을 관리합니다. 각 Agent는 저장해 둔 정책을 바탕으로 요청을 허용할지 판단합니다.

> 기본 설정에서는 중복 요청 제어, 중앙 연동, 자동 차단이 모두 꺼져 있습니다. Java Agent는 거래번호와 요청 본문을 비교하지 않으므로 같은 IP를 공유하는 여러 사용자의 요청이 함께 집계될 수 있습니다. 테스트 환경에서 먼저 적용 범위를 확인하세요.

### 1. 판별 기준

Java Agent는 정적 리소스와 예외로 등록한 IP 및 URL을 검사 대상에서 제외합니다. 나머지 요청은 중앙 차단 목록을 먼저 확인한 뒤 다음 규칙을 적용합니다.

| 구분 | 판별 기준 | 예시 |
|---|---|---|
| CONCURRENT | 처리 중인 요청 수가 허용 한도에 도달한 경우 | 한도가 1건이면 첫 요청 처리 중 두 번째 요청 거부 |
| INTERVAL | 직전 허용 시점부터 최소 간격이 지나지 않은 경우 | 1,000ms 설정 시 직전 요청이 종료되어도 1초 이내 재호출 거부 |
| RATE | 첫 호출부터 지정한 시간 동안 누적 요청 수가 기준에 도달한 경우 | 기준이 10초에 5건이면 5번째 요청부터 거부 |

RATE는 현재 요청까지 포함해 횟수를 계산합니다. 각 Agent가 요청 수를 따로 집계하기 때문에 요청이 여러 WAS로 분산되면 개별 Agent의 집계값과 전체 요청 수가 다를 수 있습니다.

### 2. 단일 Agent 설정

동시 요청 수만 제한하려면 [Java Agent](https://github.com/TEC-OpenSource/scouter/wiki/Agent)의 `conf/scouter.conf`를 아래와 같이 설정합니다. 이 예시는 테스트용 JVM에만 적용하세요.

```properties
control_reject_duplicated_ip_enabled=true
control_reject_duplicated_ip_url_enabled=true
control_reject_duplicated_ip_concurrent_enabled=true
control_reject_duplicated_ip_max_concurrent_count=1
control_reject_duplicated_ip_interval_ms=0
control_reject_duplicated_ip_rate_enabled=false
control_reject_duplicated_ip_exclude_url_patterns=/health,/ready
control_reject_duplicated_ip_exclude_ips=127.0.0.1,0:0:0:0:0:0:0:1
```

`url_enabled`를 true로 설정하면 IP와 서비스명을 함께 비교하고, false로 설정하면 IP만 비교합니다. `interval_ms`의 기본값은 1,000ms입니다. 동시 요청 수만 제한하려면 위 예시처럼 0으로 설정하세요.

요청을 거부하면 기본 안내 문구를 반환합니다. 다른 페이지로 이동시키려면 `control_reject_duplicated_ip_redirect_url_enabled`를 활성화하고 `control_reject_duplicated_ip_redirect_url`에 이동할 주소를 지정합니다.

**구간별 횟수만 제한하는 경우**

앞의 예시에서 `interval_ms=0`과 `control_reject_duplicated_ip_enabled=true`는 그대로 두고 아래 항목만 변경합니다.

```properties
control_reject_duplicated_ip_concurrent_enabled=false
control_reject_duplicated_ip_rate_enabled=true
control_reject_duplicated_ip_rate_window_ms=10000
control_reject_duplicated_ip_rate_max_count=5
control_reject_duplicated_ip_rate_block_ms=0
```

### 3. Collector 연동

**Collector의 `server/conf/scouter.conf`**

```properties
reject_control_enabled=true
reject_control_sync_interval_ms=2000
reject_control_target_obj_types=javaee,java
reject_control_auto_block_enabled=false
```

**Java Agent의 `conf/scouter.conf`**

```properties
control_reject_central_enabled=true
```

먼저 대상 Agent의 객체 유형이 `reject_control_target_obj_types`에 포함되어 있는지 확인합니다.

Collector는 기본적으로 2초마다 정책과 차단 목록의 버전을 확인합니다. 변경 사항이 있으면 Agent에 전달하고, Agent가 탐지한 내역을 받아옵니다. 중앙 정책에 지정한 항목은 해당 값을 우선 적용하고, 나머지는 각 Agent의 로컬 설정을 따릅니다.

### 4. 정책 조회 및 차단 관리

[WebApp](https://github.com/TEC-OpenSource/scouter/wiki/WebApp)에서 인증을 마치면 `/scouter/v1/reject-control` 아래의 API로 정책을 조회하고 차단 목록을 관리할 수 있습니다.

| 메서드 | 경로 | 용도 |
|---|---|---|
| GET | `/status` | 차단 목록과 탐지 내역 확인 |
| GET | `/policy` | 중앙 정책 확인 |
| PUT | `/policy` | 중앙 정책 전체 교체 |
| POST | `/block` | IP 또는 IP와 서비스명 조합으로 차단 |
| DELETE | `/block` | 등록한 IP와 URL 기준으로 개별 해제 |

중앙 정책에서는 Agent 설정 키에서 `control_reject_duplicated_ip_` 접두사를 뺀 이름을 사용합니다.

변경하기 전에 `GET /policy` 결과를 보관하세요. `PUT /policy`는 중앙 정책 전체를 교체합니다. 생략한 키에는 각 Agent의 로컬 설정이 적용되므로 기존 값을 유지할 키도 요청에 포함해야 합니다.

자동 차단을 켜면 기본 설정에서는 `RATE`가 누적 3회 탐지될 때 차단합니다. 이 기준은 서비스 호출 횟수와 별도로 집계한 RATE 탐지 횟수에 적용됩니다.

Collector는 중앙 차단 목록을 `db_dir/reject_control.dat`에 저장합니다. 중앙 차단은 관리자가 직접 해제할 때까지 유지됩니다.

### 5. 적용 결과 확인 및 해제

1. 예외 목록에 없는 IP를 사용하는 테스트 PC에서 같은 서비스를 반복 호출한 뒤 다른 서비스도 호출합니다. 프록시를 사용한다면 Agent에 어떤 IP가 기록됐는지 확인하세요.
2. 동시 요청 제한을 확인하려면 첫 요청을 처리하는 동안 두 번째 요청을 보냅니다. RATE를 확인할 때는 같은 Agent에서 같은 시간 구간에 처리한 요청을 대상으로 제한 횟수에 도달하기 전후의 응답을 비교합니다.
3. Collector와 연동했다면 탐지 내역과 차단 목록을 각각 확인합니다. 개별 차단을 해제한 뒤 다음 동기화가 끝나면 서비스를 다시 호출해 정상 응답을 확인하세요.
4. 기능을 끌 때는 중앙 정책의 `enabled`와 Agent의 `control_reject_duplicated_ip_enabled`를 모두 확인합니다. 중앙 연동만 끄면 Agent에 기존 정책이 남을 수 있습니다.

[요청 판별](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.agent.java/src/main/java/scouter/agent/trace/DuplicatedIpRejectControl.java) · [정책 동기화](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.server/src/main/scala/scouter/server/core/RejectControlBroadcaster.scala) · [관리 API](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.webapp/src/main/java/scouterx/webapp/layer/controller/RejectControlController.java)