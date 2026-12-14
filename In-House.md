## 인하우스 개발 내역

2026년 12월 14일 기준으로 [원본 master](https://github.com/scouter-project/scouter/commit/14dcf269159cc5eb64b1557fedcc3a300b0edab8)와 [인하우스 master](https://github.com/TEC-OpenSource/scouter/commit/dacce601f7d394ca75688b8b948a9991ec61a916)의 차이를 정리했습니다. 원본에서 가져온 변경 사항은 자체 개발 내역에서 제외했습니다.

| 항목 | 변경 내역 |
|---|---|
| 루트 POM 버전 | 2.21.3 → 2.21.4 |
| 병합 PR | 7건(원본 동기화 1건 포함) |
| 추가 커밋 | 개발 14건, 병합 8건 |
| 변경 파일 | 신규 26개, 수정 65개 |
| 변경량 | 5,263줄 추가, 820줄 삭제(문서 및 빌드 설정 포함) |

[전체 변경 비교](https://github.com/TEC-OpenSource/scouter/compare/14dcf269159cc5eb64b1557fedcc3a300b0edab8...dacce601f7d394ca75688b8b948a9991ec61a916)

### 빌드 환경 및 Java Agent

JDK 21에서 Collector를 빌드할 수 있도록 Scala 버전을 2.11.12에서 2.13.18로 올리고 컬렉션 변환 코드를 수정했습니다. Jetty와 Jersey 버전은 상위 POM에서 함께 관리하도록 변경했으며, WebApp에서 JSON 변환 중 발생하던 오류도 수정했습니다.

기존에는 Java 21용 Agent를 별도로 빌드해야 했습니다. 이제 JDK 21에서 통합 빌드를 실행하면 Java 8용 Agent까지 함께 생성됩니다. 두 버전의 파일이 서로 덮어쓰이지 않도록 Java 8용 빌드 결과는 `target/java8`에 저장합니다. [빌드 및 패키징](https://github.com/TEC-OpenSource/scouter/wiki/Build)

[Agent 설정](https://github.com/TEC-OpenSource/scouter/wiki/Agent)에서 클래스 전체를 계측 대상에서 제외하거나 특정 메서드만 서비스 시작점에서 제외할 수 있습니다.

프로세스 CPU 사용 시간과 사용률은 실시간으로 조회할 수 있습니다. 5분 단위로 조회할 때는 해당 5분간의 CPU 사용 시간 합계와 평균 사용률을 표시합니다.

### 운영 기능

| 구분 | 기존 동작 | 변경 내역 |
|---|---|---|
| [HTTP 요청](https://github.com/TEC-OpenSource/scouter/wiki/Reject-Control) | 동시 요청 수에 따른 제한 | IP 단독 또는 IP와 서비스명 조합으로 반복 요청 판별, Collector에서 정책과 차단 목록 관리 |
| [데이터 연계](https://github.com/TEC-OpenSource/scouter/wiki/Kafka) | 서버 플러그인에 수집 이벤트 제공 | xprof에서 XLog와 프로파일을 별도 메시지로 발행하고 동일 거래에 공통 키 적용 |
| [Paper](https://github.com/TEC-OpenSource/scouter/wiki/WebApp) | 개별 조회 API 및 기본 WebSocket 제공 | 구독 조건을 서버별로 모아 조회한 뒤 세션별로 전송 |
| [운영 관리](https://github.com/TEC-OpenSource/scouter/wiki/WebApp) | 현재 Agent명 기준 조회 및 계정·그룹 관리 | 과거 객체명 조회, 계정 정보와 그룹 정책 처리 보완 |

### PR별 변경 이력

| 병합일 | PR | 주요 변경 내역 |
|---|---|---|
| 2026.03.23 | [#3](https://github.com/TEC-OpenSource/scouter/pull/3) | JDK 21 빌드, Scala 변경, Server 및 WebApp 실행 오류 수정 |
| 2026.10.06 | [#4](https://github.com/TEC-OpenSource/scouter/pull/4) | 요청 제어, JVM 지표, 계측 제외, Paper 조회 및 계정 관리 |
| 2026.10.15 | [#6](https://github.com/TEC-OpenSource/scouter/pull/6) | xprof 플러그인 추가, Agent 동시 패키징 수정 |
| 2026.10.15 | [#7](https://github.com/TEC-OpenSource/scouter/pull/7) | 서비스 추적 제외 규칙, Java 8용 빌드 경로 분리 |
| 2026.10.23 | [#8](https://github.com/TEC-OpenSource/scouter/pull/8) | 그룹 정책 수정 결과 반환 오류 해결, 로컬 실행 스크립트 추가 |
| 2026.10.28 | [#9](https://github.com/TEC-OpenSource/scouter/pull/9) | WebSocket 반복 로그 정리 |
| 2026.12.13 | [#10](https://github.com/TEC-OpenSource/scouter/pull/10) | 원본 master 동기화 및 빌드 설정 충돌 해결 |

### 검증 결과

Temurin 21.0.13과 Maven 3.10.2로 통합 배포본을 빌드하고 Java 8용과 Java 21용 Agent가 모두 포함된 것을 확인했습니다. Java 21용 Agent 로드, 로컬 Collector 접속, Swagger 응답을 각각 확인했습니다. xprof 비동기 발행 큐 단위 테스트는 3건 모두 통과했습니다.

G1 환경에서는 JVM과 Scouter의 전체 GC 횟수가 일치했지만, Minor GC와 Major GC 횟수는 모두 집계에서 빠졌습니다. 자세한 내용은 [Minor GC 및 Major GC 횟수 집계 누락](https://github.com/TEC-OpenSource/scouter/wiki/Troubleshooting) 항목을 참고하세요.

Java 8 JVM에서의 실행, 여러 Agent의 동시 연동, 실제 Kafka 송수신과 부하 시험은 진행하지 않았습니다.

[프로젝트 소개](https://github.com/TEC-OpenSource/scouter/wiki/Home) · [로컬 실행](https://github.com/TEC-OpenSource/scouter/wiki/Getting-Started) · [빌드 및 패키징](https://github.com/TEC-OpenSource/scouter/wiki/Build)