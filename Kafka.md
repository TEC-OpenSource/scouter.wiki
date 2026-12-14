## XLog 및 프로파일 Kafka 전송

xprof는 Collector에서 수집한 XLog와 프로파일을 JSON으로 변환하여 Kafka로 전송하는 서버 플러그인이다. XLog에는 거래 처리 시간과 오류 정보가 포함되며 프로파일에는 거래 단계별 수행 내역이 포함된다.

| 구분 | 내용 |
|---|---|
| 기본 토픽 | `scouter.xlog.profile` |
| 메시지 키 | `objHash:txid` |
| 발행 단위 | XLog와 프로파일을 각각 별도 메시지로 발행 |
| 처리 순서 | 수집 이벤트 복사 → 메모리 큐 등록 → 작업 스레드에서 해석 및 JSON 변환 → Kafka 전송 |

동일한 거래의 두 메시지에 같은 키를 부여한다. 수신 시스템에서는 메시지의 도착 순서 대신 키를 기준으로 연계한다. 프로파일 수집 여부 및 전송 결과에 따라 한쪽 메시지만 수신될 수 있다.

### 1. 빌드 및 테스트

[통합 빌드](https://github.com/TEC-OpenSource/scouter/wiki/Build) 시 플러그인도 빌드되지만 `scouter-all` 압축 파일에는 포함되지 않는다. 플러그인만 다시 빌드할 경우 소스 최상위 디렉터리에서 실행한다.

```bash
mvn -pl scouter.plugin.server.xprof -am -Dmaven.test.skip=true clean package
ls -l scouter.plugin.server.xprof/target/scouter-plugin-server-xprof-2.21.4.jar
ls -l scouter.plugin.server.xprof/target/lib
```

동일 버전의 상위 POM, Server 및 Common이 로컬 Maven 저장소에 설치된 경우 아래 명령으로 테스트한다. 통합 빌드의 `clean install` 단계에서 해당 모듈을 설치한다.

```bash
mvn -f scouter.plugin.server.xprof/pom.xml test -Dmaven.test.skip=false -DskipTests=false
```

[AsyncPublisherTest](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.plugin.server.xprof/src/test/java/scouter/plugin/server/kafka/profile/AsyncPublisherTest.java)는 작업 순서, 큐 포화 시 신규 작업 거부, 종료 시 대기 작업 폐기 및 자원 정리를 확인한다. 3건 모두 통과해도 실제 Kafka 송수신은 별도로 확인해야 한다.

### 2. 플러그인 설치

1. Collector를 종료하고 기존 `server/lib`와 `server/conf/scouter.conf`를 백업한다.
2. `target/scouter-plugin-server-xprof-2.21.4.jar`와 `target/lib/*.jar`를 수집 서버로 전달한다. `-sources.jar`와 `-javadoc.jar`는 제외한다.
3. `server/lib`의 기존 라이브러리와 비교한다. 통합 배포본에는 Jackson과 SLF4J가 포함되어 있다. 동일한 파일은 중복 설치하지 않고 버전이 다른 경우 다른 플러그인과의 호환성을 확인한다.
4. 플러그인 JAR와 누락된 의존 JAR를 `$SCOUTER_HOME/server/lib/`에 설치한다. 기존 단일 JAR 방식의 플러그인과 신규 버전이 함께 로딩되지 않도록 한다.

### 3. Collector 설정

`server/conf/scouter.conf`에 다음 내용을 추가한다. 아래 주소는 같은 서버에 Kafka 브로커가 있는 경우의 예시이다. 실제 브로커 주소와 토픽, 접근 권한 및 전송할 데이터 범위를 먼저 확인한다.

```properties
ext_plugin_kafka_profile_enabled=true
ext_plugin_kafka_profile_bootstrap=127.0.0.1:9092
ext_plugin_kafka_profile_topic=scouter.xlog.profile
ext_plugin_kafka_profile_include_objHashs=
ext_plugin_kafka_profile_queue_capacity=256
ext_plugin_kafka_profile_max_profile_bytes=1048576
ext_plugin_kafka_profile_max_block_ms=100
ext_plugin_kafka_profile_debug=false
```

| 설정 | 적용 기준 |
|---|---|
| `enabled` | 플러그인이 설치된 경우 기본값 true. 전송 준비 전에는 false로 지정 |
| `include_objHashs` | 대상 객체 해시를 쉼표로 구분. 빈 값은 전체 대상 |
| `queue_capacity` | 대기 가능한 작업 수. 변경 시 Collector 재기동 필요 |
| `max_profile_bytes` | 복사 전 원본 프로파일 크기 제한. 기본 1 MiB |
| `max_block_ms` | 발행 스레드에서 Kafka 메타데이터 및 버퍼를 기다리는 시간 |

프로파일 256건이 각각 1 MiB인 경우 대기 중인 원본 데이터만 최대 약 256 MiB이다. JSON 변환과 Kafka 버퍼에 필요한 메모리를 추가로 고려한다.

### 4. 전송 확인

Collector를 재기동하고 로그에서 `KafkaProfilePlugin=>xlog`와 `KafkaProfilePlugin=>profile` 등록 내역을 확인한다. 이번 배포본에서는 발행을 비활성화한 상태에서 두 이벤트의 등록을 확인하였다.

테스트 토픽에 조회 권한이 있는 경우 Kafka 설치 디렉터리에서 아래 명령을 실행한 후 대상 서비스에 테스트 요청을 보낸다.

```bash
bin/kafka-console-consumer.sh \
  --bootstrap-server 127.0.0.1:9092 \
  --topic scouter.xlog.profile \
  --property print.key=true
```

Client에서 확인한 거래의 객체 해시 및 거래 ID와 메시지 키를 비교한다. 확인 후 `Ctrl+C`로 종료한다. 프로파일에 SQL과 업무 데이터가 포함될 수 있으므로 실제 메시지 원문을 공개 문서나 로그에 남기지 않는다.

### 5. 전송 누락 확인

큐 포화, 프로파일 크기 초과, Kafka 초기화 실패 및 종료 시 대기 작업 폐기로 이벤트가 유실될 수 있다. 플러그인에서 별도 파일로 보관하거나 재발행하지 않는다. 초기화 실패 후 30초 동안은 데이터를 폐기하고 이후 이벤트에서 초기화를 재시도한다. `dropped` 누적값에 Kafka 비동기 전송 실패는 포함되지 않으므로 전송 오류 로그도 함께 확인한다.

[플러그인 설정 및 의존성](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.plugin.server.xprof/README.md) · [운영 및 장애 확인](https://github.com/TEC-OpenSource/scouter/wiki/Troubleshooting)