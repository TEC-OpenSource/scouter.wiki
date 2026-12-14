## 인하우스 개발 내역

2026년 12월 14일 기준 [원본 master](https://github.com/scouter-project/scouter/commit/14dcf269159cc5eb64b1557fedcc3a300b0edab8)와 [인하우스 master](https://github.com/TEC-OpenSource/scouter/commit/dacce601f7d394ca75688b8b948a9991ec61a916)를 비교하였다. 원본에서 반영된 변경 사항은 자체 개발 내역에서 제외하였다.

| 항목 | 변경 내역 |
|---|---|
| 루트 POM 버전 | 2.21.3 → 2.21.4 |
| 병합 PR | 7건. 원본 동기화 1건 포함 |
| 추가 커밋 | 개발 14건, 병합 8건 |
| 변경 파일 | 신규 26개, 수정 65개 |
| 변경량 | 5,263줄 추가, 820줄 삭제. 문서 및 빌드 설정 포함 |

[전체 변경 비교](https://github.com/TEC-OpenSource/scouter/compare/14dcf269159cc5eb64b1557fedcc3a300b0edab8...dacce601f7d394ca75688b8b948a9991ec61a916)

### 빌드 환경 및 Java Agent

JDK 21에서 Collector를 빌드할 수 있도록 Scala 버전을 2.11.12에서 2.13.18로 변경하고 컬렉션 변환 코드를 수정하였다. Jetty와 Jersey 버전 관리를 상위 POM으로 통합하고 WebApp의 JSON 변환 오류를 수정하였다.

기존에는 Java 21용 Agent를 별도 명령으로 생성하였다. JDK 21 빌드 시 Java 8용 Agent를 함께 생성하도록 변경하고 버전 간 파일 충돌을 방지하기 위해 Java 8용 산출물을 `target/java8`에 분리하였다. [빌드 및 패키징](https://github.com/TEC-OpenSource/scouter/wiki/Build)

클래스 전체를 바이트코드 변환 대상에서 제외하는 기능과 특정 메서드만 서비스 시작점에서 제외하는 기능을 추가하였다. 프로세스 CPU 사용 시간과 사용률은 실시간 값과 5분 집계값을 제공한다. 5분 단위로 사용 시간은 합계, 사용률은 평균을 산출한다. [Agent 설정](https://github.com/TEC-OpenSource/scouter/wiki/Agent)

### 운영 기능

| 구분 | 기존 동작 | 변경 내역 |
|---|---|---|
| [HTTP 요청](https://github.com/TEC-OpenSource/scouter/wiki/Reject-Control) | 동시 요청 수에 따른 제한 | 동일 IP 또는 IP와 서비스명 조합으로 반복 요청 판별. Collector에서 정책과 차단 목록 관리 |
| [데이터 연계](https://github.com/TEC-OpenSource/scouter/wiki/Kafka) | 서버 플러그인에 수집 이벤트 제공 | xprof에서 XLog와 프로파일을 별도 메시지로 발행하고 동일 거래에 공통 키 적용 |
| [Paper](https://github.com/TEC-OpenSource/scouter/wiki/WebApp) | 개별 조회 API 및 기본 WebSocket 제공 | 서버별 구독 조건 통합 조회 후 세션별 전송 |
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

Temurin 21.0.13과 Maven 3.10.2를 사용하여 통합 배포본을 생성하고 Java 8용과 Java 21용 Agent 파일을 확인하였다. Java 21용 Agent 로딩, 로컬 Collector 접속 및 Swagger 응답을 확인하였다. xprof 비동기 발행 큐 단위 테스트 3건을 통과하였다.

G1 환경에서 전체 GC 횟수는 일치하였으나 [Minor GC 및 Major GC 횟수 집계 누락](https://github.com/TEC-OpenSource/scouter/wiki/Troubleshooting)을 확인하였다. Java 8 JVM에서의 기동, 다중 Agent 연동, 실제 Kafka 송수신 및 부하 시험은 검증 범위에서 제외하였다.

[프로젝트 소개](https://github.com/TEC-OpenSource/scouter/wiki/Home) · [로컬 실행](https://github.com/TEC-OpenSource/scouter/wiki/Getting-Started) · [빌드 및 패키징](https://github.com/TEC-OpenSource/scouter/wiki/Build)