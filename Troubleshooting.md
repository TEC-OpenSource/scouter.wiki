## 운영 및 장애 확인

설치 후에는 Collector 기동, Agent 접속, 지표 수집, 거래 조회 순으로 확인합니다. 특정 화면에서만 데이터가 보이지 않는다면 Client와 WebApp에서 같은 객체와 시간대를 선택해 조회 결과를 비교하세요.

### 1. 빌드 및 실행

| 증상 | 확인 항목 | 조치 |
|---|---|---|
| `maven not found.` | `command -v mvn` 및 `MAVEN_HOME` | Maven 설치 경로와 PATH를 바로잡은 뒤 `mvn -version`으로 확인합니다. |
| Java 21용 Agent 누락 | Maven이 사용하는 Java 버전과 프로필 | JDK 21을 지정한 뒤 [통합 빌드](https://github.com/TEC-OpenSource/scouter/wiki/Build) 로그에서 처음 실패한 모듈을 확인합니다. |
| `Packaged artifacts missing.` | `scouter.server.boot/target`의 JAR 및 lib | `--skip-build` 옵션을 빼고 `./run-local.sh`를 다시 실행합니다. |
| `Already running, or a stale lock exists` | 같은 디렉터리에서 실행한 서버와 `.run-lock` | 기존 프로세스가 종료된 경우에만 빈 `target/local-scouter/.run-lock` 디렉터리를 `rmdir`로 삭제합니다. |
| `Address already in use` | TCP 및 UDP 6100, HTTP 수신 포트 | 포트를 사용 중인 프로세스와 인스턴스별 설정을 확인합니다. 포트를 변경했다면 접속하는 쪽에도 같은 값을 적용합니다. |

### 2. Agent 및 거래 수집

**대상 객체가 표시되지 않는 경우**

1. WAS 기동 로그에서 Java Agent 버전과 JAR 경로를 확인합니다.
2. JVM의 `-Dscouter.config`가 가리키는 파일을 열고 `obj_name`과 `net_collector_ip`가 올바른지 확인합니다.
3. Collector에서 TCP와 UDP의 수신 IP와 포트를 각각 확인합니다. TCP 접속에 성공했더라도 UDP 데이터가 들어오는지는 별도로 확인해야 합니다.
4. 같은 객체명을 사용하는 다른 JVM이 있는지 확인하고 각 객체의 마지막 수집 시각을 비교합니다.

**성능 지표는 갱신되지만 XLog가 없는 경우**

JVM을 기동한 뒤 아직 요청이 들어오지 않았다면 조회할 거래가 없을 수 있습니다. 모니터링 대상 서비스에 테스트 요청을 보내고 조회 시간과 객체 범위에 해당 요청이 포함되는지 확인합니다. 그래도 XLog가 보이지 않으면 [추적 설정](https://github.com/TEC-OpenSource/scouter/wiki/Agent)에서 서비스 시작점이 제외 대상에도 포함되어 있는지 확인하세요.

**응답 시간이 증가한 경우**

[XLog](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.document/client/Reading-XLog_kr.md)에서 응답이 느려진 시간대를 선택하고 같은 서비스의 정상 거래와 지연 거래를 비교합니다. 각 거래의 프로파일을 열어 SQL 실행, 외부 호출, 개별 메서드에 걸린 시간을 확인합니다. 여러 서비스에서 동시에 지연이 발생했다면 같은 시간대의 Active Service, CPU, Heap, GC 지표도 함께 비교하세요.

### 3. G1에서 Minor GC 및 Major GC 횟수가 0으로 표시되는 경우

Temurin 21.0.13의 G1 환경에서 `System.gc()`를 3회 호출한 뒤 메모리를 반복해서 할당했습니다. 이때 JVM과 Scouter가 집계한 누적 횟수는 다음과 같습니다.

| 구분 | JVM | Scouter |
|---|---:|---:|
| 전체 GC | 7건 | 7건 |
| G1 Young Generation / Minor GC | 4건 | 0건 |
| G1 Old Generation / Major GC | 3건 | 0건 |

[SysJMX.java](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.common/src/main/java/scouter/util/SysJMX.java)의 `getCurrentProcGcInfo()`는 먼저 전체 GC 횟수를 합산한 뒤 수집기 이름으로 GC 유형을 구분합니다. 이때 이름에 포함된 `Young`과 `Old`를 각각 소문자 `young`, `old`와 비교합니다. 대소문자가 일치하지 않아 두 유형의 횟수가 모두 집계에서 빠졌습니다.

이 버전에서 유형별 GC 횟수가 0건으로 표시되면 같은 JVM의 GarbageCollectorMXBean이나 GC 로그와 비교하세요. 이 문제를 해결하려면 수집기 이름을 비교할 때 대소문자를 구분하지 않도록 코드를 수정해야 합니다. 같은 방법으로 재현하더라도 메모리 할당으로 발생하는 GC 횟수는 환경에 따라 달라질 수 있습니다.

### 4. 기능별 확인 사항

| 증상 | 확인 순서 |
|---|---|
| 정상 요청도 거부됨 | [Agent에서 확인한 IP 및 서비스명](https://github.com/TEC-OpenSource/scouter/wiki/Reject-Control) → 제외 규칙 → 중앙 차단 목록 → 동시 요청 수와 호출 간격 |
| 중앙 정책 변경 후에도 기존 동작 유지 | Collector의 대상 객체 유형 → Agent 중앙 연동 설정 → 동기화 주기 → 중앙과 로컬 설정 비교 |
| XLog는 조회되지만 Kafka 메시지가 없음 | [xprof 설치](https://github.com/TEC-OpenSource/scouter/wiki/Kafka) → 플러그인 등록 로그 → 대상 객체 해시 → 큐 포화 및 크기 제한 → 브로커 전송 오류 |
| Swagger는 열리지만 Paper가 갱신되지 않음 | [WebApp](https://github.com/TEC-OpenSource/scouter/wiki/WebApp)과 Collector 간 접속 → WebSocket 연결 → 구독 조건 → 서버별 수신 메시지 및 데이터 시각 |

### 5. 자료 보관

장애가 발생한 시각과 서버, 객체명, 거래 ID를 기준으로 관련 로그를 모아 보관합니다. 배포 파일로 설치했다면 `server/nohup.out`과 `server/logs`를, 로컬에서 실행했다면 `target/local-scouter/logs`를 먼저 확인하세요. 로그를 공유하기 전에 계정 정보, SQL 바인드 값, 업무 데이터를 제거합니다.

[프로젝트 소개](https://github.com/TEC-OpenSource/scouter/wiki/Home) · [빌드 및 패키징](https://github.com/TEC-OpenSource/scouter/wiki/Build) · [Collector 설치](https://github.com/TEC-OpenSource/scouter/wiki/Installation)