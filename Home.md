# Scouter

Scouter는 Java 애플리케이션의 처리 시간과 서버 자원 사용량을 수집하는 오픈소스 APM이다. 서비스별 응답 시간과 오류를 XLog에서 확인하고, 개별 거래의 프로파일을 통해 SQL 실행 및 외부 호출에 소요된 시간을 확인할 수 있다.

[TEC-OpenSource/scouter](https://github.com/TEC-OpenSource/scouter)는 [scouter-project/scouter](https://github.com/scouter-project/scouter)를 기반으로 JDK 21 빌드 환경을 구성하고, 중복 HTTP 요청 제어, Kafka 전송 및 Paper 실시간 조회 기능을 추가하였다.

> 이 Wiki의 설치 및 빌드 방법은 인하우스 버전 **2.21.4**의 [master 기준 커밋](https://github.com/TEC-OpenSource/scouter/commit/dacce601f7d394ca75688b8b948a9991ec61a916)을 대상으로 한다. 원본 프로젝트의 배포 파일에는 아래의 자체 개발 내역이 포함되지 않는다.

## 시작하기

| 작업 | 참고 문서 |
|---|---|
| 처음 설치하는 경우 | [빌드 환경 구성 및 배포 파일 생성](https://github.com/TEC-OpenSource/scouter/wiki/Build) → [Collector 설치](https://github.com/TEC-OpenSource/scouter/wiki/Installation) → [Agent 설치](https://github.com/TEC-OpenSource/scouter/wiki/Agent) |
| 배포 파일을 전달받은 경우 | [Collector 설치 및 기동](https://github.com/TEC-OpenSource/scouter/wiki/Installation)부터 진행 |
| 개발 PC에서 Web API만 확인하는 경우 | [로컬 실행](https://github.com/TEC-OpenSource/scouter/wiki/Getting-Started) |
| 원본과의 차이점을 확인하는 경우 | [인하우스 개발 내역](https://github.com/TEC-OpenSource/scouter/wiki/In-House) |
| 응답 지연 또는 수집 누락을 확인하는 경우 | [운영 및 장애 확인](https://github.com/TEC-OpenSource/scouter/wiki/Troubleshooting) |

## 구성

```text
Java Application ─ Java Agent ─┐               ┌─ Client
                               ├─ Collector ───┼─ WebApp ─ Paper
OS ─────────────── Host Agent ─┘               └─ xprof ── Kafka
```

| 구성 요소 | 주요 기능 | 설치 위치 |
|---|---|---|
| Java Agent | HTTP 요청, SQL, 외부 호출, JVM Heap 및 GC 수집 | 모니터링 대상 JVM |
| Host Agent | CPU, 메모리, 디스크 및 네트워크 사용량 수집 | 모니터링 대상 서버 |
| Collector | Agent 접속 관리, 성능 데이터 저장 및 조회, 요청 제어 정책 배포 | 수집 서버 |
| WebApp | HTTP API와 WebSocket 제공. Collector에 내장하거나 별도 실행 | 수집 서버 또는 별도 서버 |
| Client | XLog, 프로파일 및 성능 지표 조회 | 운영자 PC |
| [Paper](https://github.com/scouter-contrib/scouter-paper) | 웹 브라우저에서 실시간 지표 조회 | 별도 웹 화면 |
| xprof | XLog와 프로파일을 거래 단위로 Kafka에 발행 | Collector 플러그인 |

## 주요 기능

- [Java Agent 설정](https://github.com/TEC-OpenSource/scouter/wiki/Agent)에서 추적할 서비스와 계측에서 제외할 클래스를 지정한다.
- [중복 HTTP 요청 제어](https://github.com/TEC-OpenSource/scouter/wiki/Reject-Control)에서 IP와 서비스명 기준으로 동시 요청 수, 호출 간격 및 구간별 호출 횟수를 제한한다.
- [Kafka 연계](https://github.com/TEC-OpenSource/scouter/wiki/Kafka)에서 동일 거래의 XLog와 프로파일을 공통 메시지 키로 연계한다.
- [Paper 실시간 조회](https://github.com/TEC-OpenSource/scouter/wiki/WebApp)에서 서버별로 조회한 결과를 각 세션의 구독 조건에 따라 전송한다.

## 관련 자료

[원본 한글 문서](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.document/index_kr.md) · [Client 사용 방법](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.document/client/How-To-Use-Client_kr.md) · [XLog 분석 방법](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.document/client/Reading-XLog_kr.md) · [License](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/LICENSE.md)