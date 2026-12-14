## XLog 및 프로파일 Kafka 전송

xprof는 Collector가 수집한 XLog와 프로파일을 JSON으로 변환해 Kafka로 전송하는 서버 플러그인입니다. XLog에서는 거래 처리 시간과 오류 정보를, 프로파일에서는 거래의 단계별 수행 내역을 확인할 수 있습니다.

| 구분 | 내용 |
|---|---|
| 기본 토픽 | `scouter.xlog.profile` |
| 메시지 키 | `objHash:txid` |
| 발행 단위 | XLog와 프로파일을 각각 별도 메시지로 발행 |
| 처리 순서 | 수집 이벤트 복사 → 메모리 큐 등록 → 작업 스레드에서 해석 및 JSON 변환 → Kafka 전송 |

xprof는 같은 거래의 XLog와 프로파일에 동일한 메시지 키를 부여합니다. 수신 시스템에서는 이 키를 사용해 도착 순서와 관계없이 두 메시지를 연결할 수 있습니다. 프로파일 수집 여부와 전송 결과에 따라 한쪽 메시지만 도착할 수도 있습니다.

### 1. 빌드 및 테스트

[통합 빌드](https://github.com/TEC-OpenSource/scouter/wiki/Build)를 실행하면 xprof 플러그인도 빌드됩니다. 다만 `scouter-all` 압축 파일에는 포함되지 않으므로 플러그인 파일을 따로 설치해야 합니다. 플러그인만 다시 빌드하려면 저장소 최상위 디렉터리에서 다음 명령을 실행하세요.

```bash
mvn -pl scouter.plugin.server.xprof -am -Dmaven.test.skip=true clean package
ls -l scouter.plugin.server.xprof/target/scouter-plugin-server-xprof-2.21.4.jar
ls -l scouter.plugin.server.xprof/target/lib
```

아래 테스트를 실행하려면 같은 버전의 상위 POM, Server, Common이 로컬 Maven 저장소에 설치되어 있어야 합니다. 통합 빌드의 `clean install` 단계에서 이 모듈들을 설치합니다.

```bash
mvn -f scouter.plugin.server.xprof/pom.xml test -Dmaven.test.skip=false -DskipTests=false
```

[AsyncPublisherTest](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.plugin.server.xprof/src/test/java/scouter/plugin/server/kafka/profile/AsyncPublisherTest.java)는 작업이 제출 순서대로 처리되는지, 큐가 가득 차면 새 작업을 거부하는지, 종료할 때 대기 작업을 버리고 자원을 정리하는지 확인합니다. 3건의 테스트를 모두 통과해도 실제 Kafka 송수신은 별도로 확인해야 합니다.

### 2. 플러그인 설치

1. Collector를 종료하고 기존 `server/lib`와 `server/conf/scouter.conf`를 백업합니다.
2. `target/scouter-plugin-server-xprof-2.21.4.jar`와 `target/lib/*.jar`를 수집 서버로 복사합니다. 파일명이 `-sources.jar` 또는 `-javadoc.jar`로 끝나는 파일은 제외합니다.
3. 복사한 라이브러리를 `server/lib`에 있는 파일과 비교합니다. 통합 배포본에는 Jackson과 SLF4J가 이미 포함되어 있습니다. 같은 파일은 중복 설치하지 말고 버전이 다르면 다른 플러그인과의 호환성을 확인하세요.
4. `$SCOUTER_HOME/server/lib/`에 플러그인 JAR를 복사하고 아직 설치되지 않은 의존 라이브러리를 추가합니다. 기존에 단일 JAR로 배포한 플러그인이 있다면 새 버전과 함께 로드되지 않도록 주의하세요.

### 3. Collector 설정

아래 예시는 Collector와 Kafka 브로커가 같은 서버에 있는 경우입니다. 실제 브로커 주소와 토픽, 접근 권한, 전송할 데이터 범위를 확인한 뒤 `server/conf/scouter.conf`에 설정을 추가합니다.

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
| `enabled` | 플러그인 설치 시 기본값은 true. 전송 준비가 끝날 때까지 false로 설정 |
| `include_objHashs` | 대상 객체 해시를 쉼표로 구분. 빈 값은 전체 대상 |
| `queue_capacity` | 대기 가능한 작업 수. 변경 시 Collector 재기동 필요 |
| `max_profile_bytes` | 복사 전 원본 프로파일 크기 제한. 기본 1 MiB |
| `max_block_ms` | 발행 스레드에서 Kafka 메타데이터 및 버퍼를 기다리는 시간 |

큐에 1 MiB 크기의 프로파일이 256건 쌓이면 원본 데이터만 약 256 MiB를 차지합니다. 큐 크기를 정할 때는 JSON 변환과 Kafka 버퍼에 필요한 메모리도 고려하세요.

### 4. 전송 확인

Collector를 재기동한 뒤 로그에 `KafkaProfilePlugin=>xlog`와 `KafkaProfilePlugin=>profile`이 모두 표시되는지 확인합니다. 이 배포본에서는 Kafka 발행을 끈 상태에서 두 이벤트가 등록되는 것까지 확인했습니다.

실제 전송을 확인하려면 테스트 토픽을 조회할 권한이 필요합니다. Kafka 설치 디렉터리에서 아래 명령을 실행한 뒤 대상 서비스에 테스트 요청을 보냅니다.

```bash
bin/kafka-console-consumer.sh \
  --bootstrap-server 127.0.0.1:9092 \
  --topic scouter.xlog.profile \
  --property print.key=true
```

Client에 표시된 객체 해시와 거래 ID가 수신한 메시지 키와 일치하는지 확인합니다. 확인을 마치면 `Ctrl+C`로 종료합니다.

프로파일에는 SQL과 업무 데이터가 포함될 수 있으므로 실제 메시지 원문을 공개 문서나 로그에 남기지 마세요.

### 5. 전송 누락 확인

큐가 가득 차거나 프로파일 크기가 제한을 초과하면 이벤트가 유실될 수 있습니다. Kafka 초기화에 실패하거나 종료 시 대기 작업을 폐기할 때도 마찬가지입니다. 플러그인은 유실된 이벤트를 파일에 보관하거나 다시 발행하지 않습니다.

Kafka 초기화에 실패하면 30초 동안 데이터를 폐기하고, 그 이후에 들어온 이벤트로 초기화를 다시 시도합니다. `dropped` 누적값에는 Kafka 비동기 전송 실패가 포함되지 않으므로 전송 오류 로그도 함께 확인하세요.

[플러그인 설정 및 의존성](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.plugin.server.xprof/README.md) · [운영 및 장애 확인](https://github.com/TEC-OpenSource/scouter/wiki/Troubleshooting)