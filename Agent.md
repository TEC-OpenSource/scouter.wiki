## Agent 설치 및 추적 설정

Java Agent는 모니터링 대상 JVM에 옵션으로 적용한다. Host Agent는 OS 자원을 수집하는 별도 프로세스로 기동한다. 두 Agent는 각각의 설정 파일을 사용한다.

### 1. 배포 경로 및 버전 확인

대상 서버로 [통합 배포 파일](https://github.com/TEC-OpenSource/scouter/wiki/Build)을 전달한 후 [설치 방법](https://github.com/TEC-OpenSource/scouter/wiki/Installation)에 따라 압축을 해제한다. 아래는 Collector와 Agent를 같은 서버에 설치한 예시이다.

```bash
export SCOUTER_HOME="$HOME/apps/scouter-2.21.4/scouter"
java -version
```

| 대상 JVM | Java Agent 경로 |
|---|---|
| Java 8 | `$SCOUTER_HOME/agent.java` |
| Java 21 이상 | `$SCOUTER_HOME/agent.java21plus` |

빌드 서버의 JDK와 실제 WAS를 실행하는 JDK가 다를 수 있다. WAS의 기동 스크립트나 서비스 설정에서 실행 JVM을 확인한다. 아래 예시는 Java 21 기준이다.

```bash
export AGENT_HOME="$SCOUTER_HOME/agent.java21plus"
ls -l "$AGENT_HOME/scouter.agent.jar" "$AGENT_HOME/conf/scouter.conf"
```

### 2. Java Agent 설정

`$AGENT_HOME/conf/scouter.conf`에 아래 항목을 설정한다. Collector가 다른 서버에 있으면 `127.0.0.1`을 Collector의 통신용 IP로 변경한다.

```properties
obj_name=WAS-01
net_collector_ip=127.0.0.1
net_collector_udp_port=6100
net_collector_tcp_port=6100
```

한 서버에서 여러 JVM을 기동하는 경우 `WAS-01`, `WAS-02`와 같이 객체명을 구분한다. 하나의 Agent 디렉터리를 공유하는 경우 설정 파일을 인스턴스별로 분리하고 `-Dscouter.config`에 각 파일의 절대 경로를 지정한다.

### 3. JVM 옵션 적용

**실행 JAR**

```bash
java -javaagent:"$AGENT_HOME/scouter.agent.jar" \
     -Dscouter.config="$AGENT_HOME/conf/scouter.conf" \
     -jar application.jar
```

`application.jar`를 실제 파일명으로 변경한다. JVM 옵션은 `-jar` 앞에 입력한다.

**Tomcat**

`$CATALINA_BASE/bin/setenv.sh`에서 기존 옵션을 유지하고 아래 두 항목을 추가한다. 서비스 실행 계정에서 경로를 확인한 후 Tomcat을 재기동한다.

```bash
AGENT_HOME="$HOME/apps/scouter-2.21.4/scouter/agent.java21plus"
CATALINA_OPTS="$CATALINA_OPTS -javaagent:$AGENT_HOME/scouter.agent.jar"
CATALINA_OPTS="$CATALINA_OPTS -Dscouter.config=$AGENT_HOME/conf/scouter.conf"
export CATALINA_OPTS
```

기동 로그에서 `[SCOUTER]`와 Agent 버전, 로딩한 JAR 경로를 확인한다. Client에서 `WAS-01`을 선택한 후 테스트 요청을 호출하여 XLog와 프로파일을 확인한다. 애플리케이션 기동에 문제가 있으면 추가한 JVM 옵션을 제거하고 재기동하여 적용 전후 로그를 비교한다.

### 4. 서비스 추적 범위 설정

```properties
hook_class_exclude_classes=sample.common.HealthCheck,sample.common.VersionInfo
hook_service_patterns=sample.order.OrderService.*
hook_service_exclude_patterns=sample.order.OrderService.getStatus
```

- `hook_class_exclude_classes`에 등록한 클래스는 바이트코드 변환 대상에서 제외한다. 전체 클래스명을 쉼표로 구분한다.
- 위 예시에서는 `OrderService`의 메서드를 서비스 시작점으로 지정하고 `getStatus`를 제외한다. 서비스 시작점에서 제외하더라도 해당 메서드가 속한 클래스 전체를 계측 대상에서 제외하는 것은 아니다.
- 오버로딩한 메서드 중 인자가 없는 `void getStatus()`만 제외하려면 `sample.order.OrderService.getStatus()V`로 지정한다. JVM 메서드 서명은 `javap -s`로 확인한다.

설정 변경 후 대상 JVM을 재기동하고 포함한 메서드와 제외한 메서드를 각각 호출하여 결과를 비교한다.

### 5. Host Agent 설치

`$SCOUTER_HOME/agent.host/conf/scouter.conf`에 수집 서버를 지정한다.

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

Client에서 `HOST-01`의 CPU, 메모리 및 디스크 지표가 갱신되는지 확인한다. 종료 시 해당 `agent.host` 디렉터리에서 `bash ./stop.sh`를 실행한다. Host Agent 종료와 Java Agent 해제는 별도 작업이다.

[Java Agent 설정 예제](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.agent.java/conf/scouter.conf) · [Host Agent 설정 예제](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.agent.host/conf/scouter.conf) · [중복 HTTP 요청 제어](https://github.com/TEC-OpenSource/scouter/wiki/Reject-Control)