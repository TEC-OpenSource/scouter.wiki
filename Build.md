## 빌드 및 패키징

통합 빌드를 실행하면 인하우스 기능을 포함한 Collector, WebApp, Host Agent, Java Agent를 하나의 배포 파일로 만들 수 있습니다. 개발 PC에서 서버만 실행하려면 [로컬 실행](https://github.com/TEC-OpenSource/scouter/wiki/Getting-Started)을 참고하세요.

### 1. 빌드 환경 구성

| 항목 | 확인한 환경 | 용도 |
|---|---|---|
| OS | macOS arm64 | Bash 스크립트 실행 |
| Java | Eclipse Temurin 21.0.13 | Collector 및 Agent 빌드 |
| Maven | 3.10.2 | 의존성 다운로드, 모듈 빌드 및 패키징 |
| Scala | 2.13.18 | 상위 POM에서 버전 관리 |

[Temurin JDK 21](https://adoptium.net/temurin/releases/?version=21)과 [Apache Maven](https://maven.apache.org/download.cgi)을 설치하고 Git, Bash, tar를 사용할 수 있는지 확인합니다. 사내 Maven 저장소를 사용한다면 첫 빌드 전에 `~/.m2/settings.xml`의 미러 설정도 확인하세요.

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

사용 중인 OS에 맞는 설정을 적용한 뒤 다음 명령으로 Java와 Maven의 실행 경로와 버전을 확인합니다.

```bash
command -v java
command -v mvn
java -version
mvn -version
```

`build_package.sh`는 PATH에서 찾은 `java`로 버전을 확인합니다. `MAVEN_HOME`을 설정했다면 해당 경로의 Maven을 사용합니다. 실제 빌드 프로필은 Maven을 실행하는 JVM에 따라 달라지므로 두 명령의 출력에 모두 Java 21이 표시되는지 확인하세요.

### 2. 소스 다운로드

```bash
git clone --branch master https://github.com/TEC-OpenSource/scouter.git
cd scouter
git rev-parse HEAD
```

이 문서에서는 `dacce601f7d394ca75688b8b948a9991ec61a916` 커밋으로 빌드를 확인했습니다. 같은 버전으로 빌드하려면 새로 복제한 디렉터리에서 다음 명령을 실행하세요.

```bash
git switch --detach dacce601f7d394ca75688b8b948a9991ec61a916
```

### 3. 통합 빌드

통합 빌드의 `clean` 단계에서는 기존 `target` 디렉터리를 삭제합니다. 로컬 서버의 설정과 수집 데이터가 지워지지 않도록 별도의 작업 디렉터리에서 빌드하세요.

```bash
bash -e ./build_package.sh
```

Bash의 `-e` 옵션을 지정하면 빌드가 실패했을 때 패키징 단계로 넘어가지 않고 실행을 중단합니다.

[빌드 스크립트](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/build_package.sh)는 다음 두 명령을 순서대로 실행합니다. 이미 스크립트를 실행했다면 아래 명령을 따로 실행할 필요가 없습니다.

```bash
mvn -Dmaven.test.skip=true clean install
mvn -Dmaven.test.skip=true -f ./scouter.deploy/pom.xml clean package
```

1. [상위 POM](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/pom.xml)의 `java-21-plus` 프로필을 적용해 서버와 각 모듈을 빌드합니다.
2. [Java Agent POM](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.agent.java/pom.xml)의 설정에 따라 Java 8용 Agent를 추가로 빌드합니다. Java 8용 빌드에서는 `java-8-plus` 프로필을 적용하고 `java-21-plus`는 해제합니다.
3. 모듈별 tar 파일을 `target/whole-pack-working/`에 모읍니다.
4. [배포 POM](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.deploy/pom.xml)의 설정에 따라 각 모듈의 압축을 풀고 하나의 배포 파일로 묶습니다.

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

배포 파일명은 루트 POM의 버전에 따라 달라집니다. xprof 플러그인은 별도 파일로 생성되며, Client와 Paper 화면도 통합 배포 파일에 포함되지 않습니다.

### 5. 필요한 모듈만 빌드하는 경우

빌드하려는 모듈에 맞는 명령을 저장소 최상위 디렉터리에서 실행합니다.

```bash
# Collector와 내장 WebApp
mvn -pl scouter.server.boot -am -Dmaven.test.skip=true -Dmaven.javadoc.skip=true package

# Kafka 발행 플러그인
mvn -pl scouter.plugin.server.xprof -am -Dmaven.test.skip=true clean package
```

`-pl`로 빌드할 모듈을 지정합니다. `-am`을 함께 사용하면 해당 모듈에 필요한 프로젝트도 빌드합니다. 통합 빌드에서는 테스트를 생략하므로 [xprof 단위 테스트](https://github.com/TEC-OpenSource/scouter/wiki/Kafka)는 별도로 실행하세요.

[Collector 설치](https://github.com/TEC-OpenSource/scouter/wiki/Installation) · [Agent 설치](https://github.com/TEC-OpenSource/scouter/wiki/Agent) · [빌드 오류 확인](https://github.com/TEC-OpenSource/scouter/wiki/Troubleshooting)