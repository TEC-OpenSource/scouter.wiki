## 운영 및 장애 확인

설치 후에는 Collector 기동, Agent 접속, 지표 수집, 거래 조회 순으로 확인한다. 특정 화면에서만 데이터가 누락되면 같은 시각의 동일 객체를 Client와 WebApp에서 비교한다.

### 1. 빌드 및 실행

| 증상 | 확인 항목 | 조치 |
|---|---|---|
| `maven not found.` | `command -v mvn` 및 `MAVEN_HOME` | Maven 설치 디렉터리와 PATH를 수정하고 `mvn -version` 확인 |
| Java 21용 Agent 누락 | Maven의 Java 버전 및 프로필 | JDK 21을 지정한 후 [통합 빌드](https://github.com/TEC-OpenSource/scouter/wiki/Build)의 첫 번째 실패 모듈부터 확인 |
| `Packaged artifacts missing.` | `scouter.server.boot/target`의 JAR 및 lib | `--skip-build`를 제외하고 `./run-local.sh` 재실행 |
| `Already running, or a stale lock exists` | 동일 디렉터리에서 실행한 서버와 `.run-lock` 확인 | 기존 프로세스가 종료된 경우에만 빈 `target/local-scouter/.run-lock` 디렉터리를 `rmdir`로 제거 |
| `Address already in use` | TCP 및 UDP 6100, HTTP 수신 포트 | 사용 중인 프로세스와 인스턴스별 설정 파일 확인. 변경한 포트는 접속 측에도 적용 |

### 2. Agent 및 거래 수집

**대상 객체가 표시되지 않는 경우**

1. WAS 기동 로그에서 Java Agent 버전과 JAR 경로를 확인한다.
2. JVM의 `-Dscouter.config` 경로와 해당 설정의 `obj_name`, `net_collector_ip`를 대조한다.
3. Collector의 TCP 및 UDP 수신 IP와 포트를 각각 확인한다. TCP 접속에 성공해도 UDP 데이터 수신까지 확인된 것은 아니다.
4. 같은 이름을 사용하는 다른 JVM이 있는지 확인하고 객체별 최근 수집 시각을 대조한다.

**성능 지표는 갱신되지만 XLog가 없는 경우**

모니터링 대상 서비스에 테스트 요청을 보낸 후 조회 시간과 객체 범위를 확인한다. 서비스 시작점과 제외 대상이 중복되는 경우 [추적 설정](https://github.com/TEC-OpenSource/scouter/wiki/Agent)을 확인한다. 단순히 JVM이 기동된 상태에서는 조회할 거래가 없을 수 있다.

**응답 시간이 증가한 경우**

[XLog](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.document/client/Reading-XLog_kr.md)에서 지연이 발생한 시간대를 선택하고 같은 서비스의 정상 거래와 지연 거래를 비교한다. 프로파일에서 SQL, 외부 호출 및 메서드별 소요 시간을 확인한다. 같은 시각의 Active Service, CPU, Heap 및 GC 지표를 대조해 여러 서비스가 함께 지연되었는지 확인한다.

### 3. G1에서 Minor GC 및 Major GC 횟수가 0으로 표시되는 경우

Temurin 21.0.13의 G1 환경에서 `System.gc()`를 3회 호출한 후 메모리를 반복 할당하였다. 아래는 해당 실행에서 확인한 누적 횟수이다.

| 구분 | JVM | Scouter |
|---|---:|---:|
| 전체 GC | 7건 | 7건 |
| G1 Young Generation / Minor GC | 4건 | 0건 |
| G1 Old Generation / Major GC | 3건 | 0건 |

[SysJMX.java](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.common/src/main/java/scouter/util/SysJMX.java)의 `getCurrentProcGcInfo()`에서 전체 횟수는 먼저 합산하고 수집기 명칭에 따라 유형별 횟수를 구분한다. `Young`과 `Old`를 각각 소문자 `young`, `old`와 비교하여 유형별 집계가 누락되었다.

해당 버전에서 유형별 횟수가 0건이면 같은 JVM의 GarbageCollectorMXBean 또는 GC 로그를 함께 확인한다. 대소문자 구분 없이 명칭을 판별하도록 수정이 필요한 사항이다. 재현 시 메모리 할당에 따른 GC 횟수는 환경에 따라 달라질 수 있다.

### 4. 기능별 확인 사항

| 증상 | 확인 순서 |
|---|---|
| 정상 요청도 거부됨 | [Agent에서 확인한 IP 및 서비스명](https://github.com/TEC-OpenSource/scouter/wiki/Reject-Control) → 제외 규칙 → 중앙 차단 목록 → 동시 요청 수와 호출 간격 |
| 중앙 정책 변경 후에도 기존 동작 유지 | Collector의 대상 객체 유형 → Agent 중앙 연동 설정 → 동기화 주기 → 중앙과 로컬 설정 비교 |
| XLog는 조회되지만 Kafka 메시지가 없음 | [xprof 설치](https://github.com/TEC-OpenSource/scouter/wiki/Kafka) → 플러그인 등록 로그 → 대상 객체 해시 → 큐 포화 및 크기 제한 → 브로커 전송 오류 |
| Swagger는 열리지만 Paper가 갱신되지 않음 | [WebApp](https://github.com/TEC-OpenSource/scouter/wiki/WebApp)과 Collector 간 접속 → WebSocket 연결 → 구독 조건 → 서버별 수신 메시지 및 데이터 시각 |

### 5. 자료 보관

장애 발생 시각, 발생 서버, 객체명 및 거래 ID를 기준으로 로그를 보관한다. 패키지 설치 시 `server/nohup.out`과 `server/logs`, 로컬 실행 시 `target/local-scouter/logs`를 우선 확인한다. 공유 자료에서는 계정 정보, SQL 바인드 값 및 업무 데이터를 제거한다.

[프로젝트 소개](https://github.com/TEC-OpenSource/scouter/wiki/Home) · [빌드 및 패키징](https://github.com/TEC-OpenSource/scouter/wiki/Build) · [Collector 설치](https://github.com/TEC-OpenSource/scouter/wiki/Installation)