## 로컬 실행

개발 PC에서 Collector와 내장 WebApp을 함께 실행하면 통합 배포 파일을 만들거나 WebApp을 따로 설치하지 않고도 API와 Swagger를 확인할 수 있습니다. Paper 화면은 별도 프로젝트에서 실행합니다.

### 1. 실행 환경 확인

Git, Bash, JDK 21, Maven이 필요합니다. 아래 명령은 macOS 기준입니다. Linux에서는 `JAVA_HOME`에 JDK 21 설치 경로를 지정하세요.

```bash
export JAVA_HOME="$(/usr/libexec/java_home -v 21)"
export PATH="$JAVA_HOME/bin:$PATH"
java -version
mvn -version
```

두 명령의 출력에 모두 Java 21이 표시되는지 확인합니다. Maven이 다른 JDK를 사용한다면 [빌드 환경](https://github.com/TEC-OpenSource/scouter/wiki/Build)에서 경로 설정을 확인하세요.

### 2. 소스 다운로드 및 실행

```bash
git clone https://github.com/TEC-OpenSource/scouter.git
cd scouter
git rev-parse --short HEAD
./run-local.sh
```

[run-local.sh](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/run-local.sh) 스크립트는 `scouter.server.boot`와 필요한 모듈을 빌드한 뒤 서버를 포그라운드로 실행합니다. 처음 실행할 때는 Maven이 의존성을 내려받는 데 시간이 걸릴 수 있습니다.

서버를 실행한 터미널은 그대로 두고 새 터미널에서 다음 명령을 실행하세요.

### 3. 기동 확인

```bash
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:6188/swagger/
```

서버가 정상적으로 기동하면 `200`이 출력됩니다. 브라우저에서 [Swagger](http://127.0.0.1:6188/swagger/)를 열면 API 목록을 볼 수 있습니다.

WebApp 로그에 `Successfully log in to 127.0.0.1:6100`이 표시되면 내장 WebApp이 Collector에 정상적으로 접속한 상태입니다. Agent를 설치하기 전에는 모니터링 대상이 표시되지 않을 수 있습니다.

| 구분 | 최초 실행 시 설정 |
|---|---|
| Collector | `127.0.0.1`, TCP 및 UDP `6100` |
| Web API | `http://127.0.0.1:6188/scouter/v1` |
| 설정 파일 | `target/local-scouter/conf/scouter.conf` |
| 수집 데이터 | `target/local-scouter/database/` |
| 로그 | `target/local-scouter/logs/` |

> Collector의 수신 IP를 로컬로 제한해도 HTTP 서버는 모든 네트워크 인터페이스에서 요청을 받을 수 있습니다. 개발 PC의 6188 포트로 들어오는 외부 접속을 제한하고 API 인증 설정을 유지하세요.

### 4. 종료 및 재기동

서버를 실행한 터미널에서 `Ctrl+C`를 누르면 종료됩니다. 소스를 변경하지 않았다면 다음 명령으로 기존 빌드 결과를 사용해 다시 실행할 수 있습니다.

```bash
./run-local.sh --skip-build
```

기존 설정 파일이 있으면 스크립트의 기본값을 바꿔도 해당 파일은 그대로 유지됩니다. 소스를 변경했다면 `--skip-build` 옵션을 빼고 실행하세요.

설정 파일과 수집 데이터는 저장소 최상위의 `target` 디렉터리에 함께 저장됩니다. 같은 저장소에서 `mvn clean`이나 통합 빌드를 실행하기 전에는 필요한 파일을 다른 경로에 백업하세요.

[빌드 및 패키징](https://github.com/TEC-OpenSource/scouter/wiki/Build) · [Agent 설치](https://github.com/TEC-OpenSource/scouter/wiki/Agent) · [실행 오류 확인](https://github.com/TEC-OpenSource/scouter/wiki/Troubleshooting)