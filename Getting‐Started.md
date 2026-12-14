## 로컬 실행

개발 PC에서 Collector와 내장 WebApp을 함께 실행하는 방법이다. 배포 파일을 생성하거나 별도 WebApp을 설치하지 않고 API와 Swagger를 확인할 수 있다. Paper 화면은 별도 프로젝트에서 실행한다.

### 1. 실행 환경 확인

Git, Bash, JDK 21 및 Maven이 필요하다. 아래는 macOS 기준이며 Linux에서는 `JAVA_HOME`을 JDK 21 설치 경로로 변경한다.

```bash
export JAVA_HOME="$(/usr/libexec/java_home -v 21)"
export PATH="$JAVA_HOME/bin:$PATH"
java -version
mvn -version
```

두 명령의 Java 버전이 모두 21인지 확인한다. Maven이 사용하는 JDK가 다르면 [빌드 환경](https://github.com/TEC-OpenSource/scouter/wiki/Build)을 확인한다.

### 2. 소스 다운로드 및 실행

```bash
git clone https://github.com/TEC-OpenSource/scouter.git
cd scouter
git rev-parse --short HEAD
./run-local.sh
```

[run-local.sh](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/run-local.sh)는 `scouter.server.boot`와 의존 모듈을 빌드한 후 서버를 포그라운드로 실행한다. 처음 실행할 때 Maven 의존성 다운로드가 필요하다. 실행 중인 터미널을 유지하고 별도 터미널에서 다음 작업을 진행한다.

### 3. 기동 확인

```bash
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:6188/swagger/
```

정상 기동 시 `200`이 출력된다. 브라우저에서 [Swagger](http://127.0.0.1:6188/swagger/)를 열어 API 목록을 확인한다. WebApp 로그의 `Successfully log in to 127.0.0.1:6100`은 내장 WebApp에서 Collector에 접속한 결과이다. Agent를 설치하기 전에는 모니터링 대상이 표시되지 않을 수 있다.

| 구분 | 최초 실행 시 설정 |
|---|---|
| Collector | `127.0.0.1`, TCP 및 UDP `6100` |
| Web API | `http://127.0.0.1:6188/scouter/v1` |
| 설정 파일 | `target/local-scouter/conf/scouter.conf` |
| 수집 데이터 | `target/local-scouter/database/` |
| 로그 | `target/local-scouter/logs/` |

> 수집 포트의 수신 IP와 HTTP 접속 범위는 별도이다. 로컬 실행 시 HTTP 서버는 모든 인터페이스에서 수신할 수 있다. 개발 PC에서 외부의 6188 접근을 제한하고 API 인증 설정을 유지한다.

### 4. 종료 및 재기동

실행한 터미널에서 `Ctrl+C`로 종료한다. 소스 변경 없이 기존 빌드 결과를 사용하는 경우 다음과 같이 실행한다.

```bash
./run-local.sh --skip-build
```

설정 파일이 있으면 기존 값을 유지한다. 스크립트의 최초 설정을 변경한 경우에도 이미 생성된 파일에는 자동 반영되지 않는다. 소스 변경 후에는 `--skip-build` 옵션을 제외한다.

루트의 `target` 아래에 설정과 수집 데이터가 함께 저장된다. 같은 소스에서 `mvn clean` 또는 통합 빌드를 실행하기 전에 필요한 데이터를 별도 경로에 보관한다.

[빌드 및 패키징](https://github.com/TEC-OpenSource/scouter/wiki/Build) · [Agent 설치](https://github.com/TEC-OpenSource/scouter/wiki/Agent) · [실행 오류 확인](https://github.com/TEC-OpenSource/scouter/wiki/Troubleshooting)