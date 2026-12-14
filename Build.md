## 빌드 및 패키징

인하우스 기능이 포함된 Collector, WebApp, Host Agent 및 Java Agent를 하나의 배포 파일로 생성한다. 서버만 실행할 경우 [로컬 실행](https://github.com/TEC-OpenSource/scouter/wiki/Getting-Started)을 참고한다.

### 1. 빌드 환경 구성

| 항목 | 확인한 환경 | 용도 |
|---|---|---|
| OS | macOS arm64 | Bash 스크립트 실행 |
| Java | Eclipse Temurin 21.0.13 | Collector 및 Agent 빌드 |
| Maven | 3.10.2 | 의존성 다운로드, 모듈 빌드 및 패키징 |
| Scala | 2.13.18 | 상위 POM에서 버전 관리 |

[Temurin JDK 21](https://adoptium.net/temurin/releases/?version=21)과 [Apache Maven](https://maven.apache.org/download.cgi)을 설치한다. Git, Bash 및 tar를 사용할 수 있어야 한다. 사내 Maven 저장소를 사용하는 경우 첫 빌드 전에 `~/.m2/settings.xml`의 미러 설정을 확인한다.

```bash
# Linux 설치 경로 예시
export JAVA_HOME=/opt/jdk-21
export MAVEN_HOME=/opt/apache-maven-3.10.2
export PATH="$JAVA_HOME/bin:$MAVEN_HOME/bin:$PATH"
```

```bash
# macOS에서 JDK 21을 선택하는 경우
export JAVA_HOME="$(/usr/libexec/java_home -v 21)"
export PATH="$JAVA_HOME/bin:$PATH"
```

사용하는 OS에 맞는 설정만 적용한 후 아래 내용을 확인한다.

```bash
command -v java
command -v mvn
java -version
mvn -version
```

`build_package.sh`는 PATH의 `java`로 버전을 확인한다. `MAVEN_HOME`이 있으면 해당 경로의 Maven을 호출하며 실제 프로필은 Maven 실행 JVM에 따라 결정된다. JDK 21로 통합 배포본을 생성하려면 두 명령의 Java 버전이 일치해야 한다.

### 2. 소스 다운로드

```bash
git clone --branch master https://github.com/TEC-OpenSource/scouter.git
cd scouter
git rev-parse HEAD
```

이 문서의 검증 기준은 `dacce601f7d394ca75688b8b948a9991ec61a916`이다. 동일한 결과를 재현할 때는 새로 복제한 디렉터리에서 다음 명령으로 버전을 고정한다.

```bash
git switch --detach dacce601f7d394ca75688b8b948a9991ec61a916
```

### 3. 통합 빌드

실행 중인 로컬 서버와 빌드 디렉터리를 분리한다. `clean` 단계에서 기존 `target`을 정리하므로 로컬 수집 데이터를 보관하는 경로에서 실행하지 않는다.

```bash
bash -e ./build_package.sh
```

`-e`는 앞 단계에서 오류가 발생하면 다음 패키징 단계로 넘어가지 않도록 지정한 Bash 옵션이다. [빌드 스크립트](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/build_package.sh)는 아래 두 명령을 순서대로 실행한다. 스크립트를 실행한 경우 다시 실행할 필요가 없다.

```bash
mvn -Dmaven.test.skip=true clean install
mvn -Dmaven.test.skip=true -f ./scouter.deploy/pom.xml clean package
```

1. [상위 POM](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/pom.xml)의 `java-21-plus` 프로필을 적용하여 서버와 각 모듈을 빌드한다.
2. [Java Agent POM](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.agent.java/pom.xml)에서 Java 8용 Agent를 추가 빌드한다. Java 8용 빌드에는 `java-8-plus` 프로필을 적용하고 `java-21-plus`를 해제한다.
3. `target/whole-pack-working/`에 모듈별 tar 파일을 모은다.
4. [배포 POM](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.deploy/pom.xml)에서 각 모듈을 풀어 통합 파일을 생성한다.

### 4. 배포 파일 확인

```bash
PACKAGE=scouter.deploy/target/scouter-all-2.21.4.tar.gz
test -s "$PACKAGE" && tar -tzf "$PACKAGE" | grep -E '^scouter/[^/]+/$'
tar -tzf "$PACKAGE" | grep -E '/(scouter\.agent|scouter\.host|scouter-server-boot|scouter\.webapp)\.jar$'
```

| 배포 파일 내 경로 | 용도 |
|---|---|
| `scouter/server/scouter-server-boot.jar` | Collector 및 내장 WebApp |
| `scouter/agent.host/scouter.host.jar` | OS 자원 수집 |
| `scouter/agent.java/scouter.agent.jar` | Java 8용 Agent |
| `scouter/agent.java21plus/scouter.agent.jar` | Java 21 이상용 Agent |
| `scouter/webapp/scouter.webapp.jar` | 별도 실행용 WebApp |

파일명은 루트 POM 버전에 따라 달라진다. xprof는 별도 산출물로 생성된다. Client와 Paper 화면도 위 압축 파일에 포함되지 않는다.

### 5. 필요한 모듈만 빌드하는 경우

저장소 최상위 디렉터리에서 실행한다.

```bash
# Collector와 내장 WebApp
mvn -pl scouter.server.boot -am -Dmaven.test.skip=true -Dmaven.javadoc.skip=true package

# Kafka 발행 플러그인
mvn -pl scouter.plugin.server.xprof -am -Dmaven.test.skip=true clean package
```

`-pl`은 빌드할 모듈을 지정하고 `-am`은 해당 모듈이 의존하는 프로젝트도 함께 빌드한다. 통합 빌드에서는 테스트를 생략하므로 [xprof 단위 테스트](https://github.com/TEC-OpenSource/scouter/wiki/Kafka)는 별도로 실행한다.

[Collector 설치](https://github.com/TEC-OpenSource/scouter/wiki/Installation) · [Agent 설치](https://github.com/TEC-OpenSource/scouter/wiki/Agent) · [빌드 오류 확인](https://github.com/TEC-OpenSource/scouter/wiki/Troubleshooting)