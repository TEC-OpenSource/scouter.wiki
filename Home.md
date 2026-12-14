# Scouter

Scouter는 Java 애플리케이션의 응답 시간과 서버 자원 사용량을 모니터링하는 오픈소스 APM입니다. XLog에서는 서비스별 응답 시간과 오류를 확인할 수 있습니다. 개별 거래의 프로파일을 열면 SQL 실행과 외부 호출에 각각 시간이 얼마나 걸렸는지 알 수 있습니다.

[TEC-OpenSource/scouter](https://github.com/TEC-OpenSource/scouter)는 [scouter-project/scouter](https://github.com/scouter-project/scouter)를 기반으로 사내 운영 환경에 맞게 개선한 버전입니다.

JDK 21 기반의 빌드 환경을 지원하며, 중복 HTTP 요청 제어, XLog 및 프로파일의 Kafka 전송, Paper를 통한 실시간 모니터링 기능을 제공합니다.

> 이 Wiki에서는 인하우스 버전 **2.21.4**의 [master 기준 커밋](https://github.com/TEC-OpenSource/scouter/commit/dacce601f7d394ca75688b8b948a9991ec61a916)에 맞춰 설치와 빌드 방법을 안내합니다. 인하우스 기능을 사용하려면 TEC-OpenSource의 소스로 빌드한 배포 파일을 사용하세요.

## 시작하기

| 작업 | 참고 문서 |
|---|---|
| 처음 설치하는 경우 | [빌드 환경 구성 및 배포 파일 생성](https://github.com/TEC-OpenSource/scouter/wiki/Build) → [Collector 설치](https://github.com/TEC-OpenSource/scouter/wiki/Installation) → [Agent 설치](https://github.com/TEC-OpenSource/scouter/wiki/Agent) |
| 배포 파일이 이미 있는 경우 | [Collector 설치 및 기동](https://github.com/TEC-OpenSource/scouter/wiki/Installation) |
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
| WebApp | HTTP API와 WebSocket 제공 | Collector에 내장하거나 별도 서버에서 실행 |
| Client | XLog, 프로파일 및 성능 지표 조회 | 운영자 PC |
| [Paper](https://github.com/scouter-contrib/scouter-paper) | 웹 브라우저에서 실시간 지표 조회 | 별도 웹 화면 |
| xprof | XLog와 프로파일을 거래 단위로 Kafka에 발행 | Collector 플러그인 |

## 주요 기능

- [Java Agent 설정](https://github.com/TEC-OpenSource/scouter/wiki/Agent)에서 추적할 서비스와 계측에서 제외할 클래스를 지정할 수 있습니다.
- [중복 HTTP 요청 제어](https://github.com/TEC-OpenSource/scouter/wiki/Reject-Control) 기능을 사용하면 IP와 서비스명을 기준으로 동시 요청 수, 호출 간격, 구간별 호출 횟수를 제한할 수 있습니다.
- [Kafka 연계](https://github.com/TEC-OpenSource/scouter/wiki/Kafka) 기능은 같은 거래의 XLog와 프로파일에 동일한 메시지 키를 부여합니다. 수신 시스템에서는 이 키로 두 메시지를 연결할 수 있습니다.
- [Paper 실시간 조회](https://github.com/TEC-OpenSource/scouter/wiki/WebApp) 기능은 데이터를 서버별로 모아 조회한 뒤 각 세션의 구독 조건에 맞춰 전송합니다.

## 관련 자료

[원본 한글 문서](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.document/index_kr.md) · [Client 사용 방법](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.document/client/How-To-Use-Client_kr.md) · [XLog 분석 방법](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.document/client/Reading-XLog_kr.md) · [License](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/LICENSE.md)