## Agent 설치 및 추적 설정

Java Agent는 모니터링할 애플리케이션의 JVM 옵션에 추가합니다. OS 자원을 수집하는 Host Agent는 별도 프로세스로 실행합니다. 두 Agent는 각자의 설정 파일을 사용합니다.

### 1. 배포 경로 및 버전 확인

대상 서버에 [통합 배포 파일](https://github.com/TEC-OpenSource/scouter/wiki/Build)을 복사하고 [설치 방법](https://github.com/TEC-OpenSource/scouter/wiki/Installation)에 따라 압축을 풉니다. 아래 예시에서는 Collector와 Agent를 같은 서버에 설치합니다.

```bash
export SCOUTER_HOME="$HOME/apps/scouter-2.21.4/scouter"
java -version
```

| 대상 JVM | Java Agent 경로 |
|---|---|
| Java 8 | `$SCOUTER_HOME/agent.java` |
| Java 21 이상 | `$SCOUTER_HOME/agent.java21plus` |

빌드 서버의 JDK와 WAS를 실행하는 JDK는 다를 수 있습니다. WAS 기동 스크립트나 서비스 설정에서 실제로 사용하는 JVM 버전을 확인한 후 그에 맞는 Agent를 선택하세요. 아래 예시는 Java 21 기준입니다.

```bash
export AGENT_HOME="$SCOUTER_HOME/agent.java21plus"
ls -l "$AGENT_HOME/scouter.agent.jar" "$AGENT_HOME/conf/scouter.conf"
```

### 2. Java Agent 설정

`$AGENT_HOME/conf/scouter.conf`에 다음 내용을 입력합니다. Collector가 다른 서버에 있다면 `127.0.0.1`을 Collector의 통신용 IP로 변경하세요.

```properties
obj_name=WAS-01
net_collector_ip=127.0.0.1
net_collector_udp_port=6100
net_collector_tcp_port=6100
```

한 서버에서 여러 JVM을 실행할 때는 `WAS-01`, `WAS-02`처럼 서로 다른 객체명을 지정합니다. 여러 인스턴스가 하나의 Agent 디렉터리를 공유한다면 인스턴스마다 설정 파일을 따로 만들고 `-Dscouter.config`에 각 파일의 절대 경로를 지정하세요.

### 3. JVM 옵션 적용

**JAR 파일로 실행하는 경우**

```bash
java -javaagent:"$AGENT_HOME/scouter.agent.jar" \
     -Dscouter.config="$AGENT_HOME/conf/scouter.conf" \
     -jar application.jar
```

`application.jar`를 실제 파일명으로 바꾸고 JVM 옵션은 `-jar` 앞에 지정합니다.

**Tomcat에서 실행하는 경우**

`$CATALINA_BASE/bin/setenv.sh`에 기존 옵션을 유지한 채 아래 설정을 추가합니다. Tomcat 실행 계정에서 Agent 경로를 확인한 뒤 Tomcat을 재기동합니다.

```bash
AGENT_HOME="$HOME/apps/scouter-2.21.4/scouter/agent.java21plus"
CATALINA_OPTS="$CATALINA_OPTS -javaagent:$AGENT_HOME/scouter.agent.jar"
CATALINA_OPTS="$CATALINA_OPTS -Dscouter.config=$AGENT_HOME/conf/scouter.conf"
export CATALINA_OPTS
```

기동 로그에서 `[SCOUTER]` 표시와 Agent 버전, 실제로 로드한 JAR 경로를 확인합니다. Client에서 `WAS-01`을 선택하고 애플리케이션에 테스트 요청을 보낸 뒤 XLog와 프로파일이 표시되는지 확인하세요.

애플리케이션이 정상적으로 기동하지 않으면 추가한 JVM 옵션을 제거하고 다시 기동한 뒤 적용 전후의 로그를 비교합니다.

### 4. 서비스 추적 범위 설정

```properties
hook_class_exclude_classes=sample.common.HealthCheck,sample.common.VersionInfo
hook_service_patterns=sample.order.OrderService.*
hook_service_exclude_patterns=sample.order.OrderService.getStatus
```

- `hook_class_exclude_classes`에 등록한 클래스는 바이트코드 변환 대상에서 제외됩니다. 여러 클래스를 지정할 때는 패키지를 포함한 전체 클래스명을 쉼표로 구분합니다.
- 위 예시에서는 `OrderService`의 메서드 중 `getStatus`를 제외한 나머지를 서비스 시작점으로 지정합니다. 특정 메서드를 서비스 시작점에서 제외해도 클래스의 다른 메서드는 계속 계측할 수 있습니다.
- 이름이 같은 메서드 중 인자가 없는 `void getStatus()`만 제외하려면 `sample.order.OrderService.getStatus()V`로 지정합니다. JVM 메서드 서명은 `javap -s`로 확인할 수 있습니다.

설정을 변경한 뒤 대상 JVM을 재기동합니다. 추적 대상에 포함한 메서드와 제외한 메서드를 각각 호출해 결과를 비교하세요.

### 5. Host Agent 설치

`$SCOUTER_HOME/agent.host/conf/scouter.conf`에 객체명과 수집 서버의 접속 정보를 입력합니다.

```properties
obj_name=HOST-01
net_collector_ip=127.0.0.1
net_collector_udp_port=6100
net_collector_tcp_port=6100
```

```bash
cd "$SCOUTER_HOME/agent.host"
./host.sh
tail -n 100 nohup.out
```

Client에서 `HOST-01`의 CPU, 메모리, 디스크 지표가 갱신되는지 확인합니다. Host Agent를 종료하려면 해당 `agent.host` 디렉터리에서 `bash ./stop.sh`를 실행하세요. Host Agent를 종료해도 Java Agent는 계속 실행됩니다.

[Java Agent 설정 예제](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.agent.java/conf/scouter.conf) · [Host Agent 설정 예제](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.agent.host/conf/scouter.conf) · [중복 HTTP 요청 제어](https://github.com/TEC-OpenSource/scouter/wiki/Reject-Control)