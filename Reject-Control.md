## 중복 HTTP 요청 제어

동일 IP에서 짧은 시간에 같은 서비스를 반복 호출하는 경우 Java Agent에서 요청을 제한한다. Collector는 공통 정책과 차단 목록을 관리하고 각 Agent는 보관 중인 정책으로 요청별 허용 여부를 판단한다.

> 중복 요청 제어, 중앙 연동 및 자동 차단은 기본적으로 비활성화되어 있다. 거래번호와 요청 본문은 비교하지 않는다. 같은 IP를 사용하는 여러 사용자의 요청이 함께 집계될 수 있으므로 테스트 환경에서 적용 범위를 먼저 확인한다.

### 1. 판별 기준

정적 리소스와 제외 IP 및 URL은 검사하지 않는다. 중앙 차단 목록을 확인한 후 아래 규칙을 적용한다.

| 구분 | 판별 기준 | 예시 |
|---|---|---|
| CONCURRENT | 처리 중인 요청 수가 허용 한도에 도달한 경우 | 한도가 1건이면 첫 요청 처리 중 두 번째 요청 거부 |
| INTERVAL | 직전 허용 시점부터 최소 간격이 지나지 않은 경우 | 1,000ms 설정 시 직전 요청이 종료되어도 1초 이내 재호출 거부 |
| RATE | 첫 호출부터 지정한 구간 내 누적 횟수가 기준에 도달한 경우 | 10초간 기준이 5건이면 5번째 요청부터 거부 |

RATE는 현재 요청을 포함하여 횟수를 계산한다. Agent별로 처리 건수를 관리하므로 동일 요청이 여러 WAS에 분산되면 전체 건수와 각 Agent의 집계값이 다를 수 있다.

### 2. 단일 Agent 설정

아래는 [Java Agent](https://github.com/TEC-OpenSource/scouter/wiki/Agent)의 `conf/scouter.conf`에 동시 요청 제한만 적용하는 예시이다. 테스트 대상 JVM에서만 적용한다.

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

`url_enabled`가 true이면 IP와 서비스명을 조합하고 false이면 IP만 사용한다. `interval_ms`의 기본값은 1,000ms이므로 동시 요청만 검사할 때는 위와 같이 0으로 지정한다. 거부 시 기본 안내 문구를 반환하며 `control_reject_duplicated_ip_redirect_url_enabled`와 `control_reject_duplicated_ip_redirect_url`로 전환할 URL을 지정할 수 있다.

**구간별 횟수만 제한하는 경우**

앞의 설정에서 아래 항목을 변경한다. `interval_ms=0`과 `control_reject_duplicated_ip_enabled=true`를 유지한다.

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

대상 Agent의 실제 객체 유형이 `reject_control_target_obj_types`에 포함되어야 한다. Collector는 기본 2초 주기로 정책 및 차단 목록의 버전을 확인한다. 변경된 정보는 Agent에 전달하고 Agent에서 탐지한 내역을 회신받는다. 중앙에 지정한 항목을 우선 적용하고 나머지는 Agent 설정을 사용한다.

### 4. 정책 조회 및 차단 관리

[WebApp](https://github.com/TEC-OpenSource/scouter/wiki/WebApp)에서 인증 후 `/scouter/v1/reject-control` 하위 API를 사용한다.

| 메서드 | 경로 | 용도 |
|---|---|---|
| GET | `/status` | 차단 목록과 탐지 내역 확인 |
| GET | `/policy` | 중앙 정책 확인 |
| PUT | `/policy` | 중앙 정책 전체 교체 |
| POST | `/block` | IP 또는 IP와 서비스명 조합으로 차단 |
| DELETE | `/block` | 등록한 IP와 URL 기준으로 개별 해제 |

중앙 정책은 `control_reject_duplicated_ip_` 접두사를 제외한 키를 사용한다. 변경 전 `GET /policy` 결과를 보관한다. `PUT /policy`에서 생략한 키는 각 Agent의 로컬 설정을 따르므로 기존에 유지할 키까지 포함한다.

자동 차단을 활성화하면 기본적으로 `RATE` 탐지 누적 3건을 기준으로 차단한다. 구간별 호출 횟수와 차단 사유의 누적 횟수는 별도이다. 중앙 차단 목록은 `db_dir/reject_control.dat`에 저장되며 관리자가 해제할 때까지 유지된다.

### 5. 적용 결과 확인 및 해제

1. 제외 IP에 해당하지 않는 테스트 PC에서 동일 서비스와 다른 서비스를 각각 호출한다. 프록시를 사용하는 경우 Agent에 기록된 실제 IP를 확인한다.
2. 동시 요청 제한은 첫 요청이 처리 중인 상태에서 확인한다. RATE는 동일 Agent의 동일 구간에서 기준 횟수 전후의 응답을 비교한다.
3. 중앙 연동 시 탐지 내역과 차단 목록을 구분하여 확인한다. 개별 차단을 해제한 후 동기화 주기가 지나면 정상 호출 여부를 다시 확인한다.
4. 기능을 해제할 때 중앙 정책의 `enabled`와 Agent의 `control_reject_duplicated_ip_enabled`를 모두 확인한다. 중앙 연동만 중단하면 Agent의 기존 정책이 남을 수 있다.

[요청 판별](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.agent.java/src/main/java/scouter/agent/trace/DuplicatedIpRejectControl.java) · [정책 동기화](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.server/src/main/scala/scouter/server/core/RejectControlBroadcaster.scala) · [관리 API](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.webapp/src/main/java/scouterx/webapp/layer/controller/RejectControlController.java)