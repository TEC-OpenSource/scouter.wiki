## Collector 설치 및 기동

Linux 서버에서 [통합 빌드](https://github.com/TEC-OpenSource/scouter/wiki/Build)로 생성한 `scouter-all-2.21.4.tar.gz`를 설치하는 예시이다. 최초 설치는 Collector와 Agent를 같은 서버에서 확인하고, 서버를 분리할 경우 수신 IP와 Agent의 전송 주소를 함께 변경한다.

### 1. 설치 전 확인

JDK 21을 설치하고 실행 계정에서 `java -version`을 확인한다. 설치 디렉터리와 수집 데이터 및 로그 경로에 쓰기 권한이 필요하다.

| 접속 주체 | 대상 | 기본 예시 | 용도 |
|---|---|---|---|
| Java Agent, Host Agent | Collector | UDP 6100 | 성능 데이터 전송 |
| Agent, Client, 별도 WebApp | Collector | TCP 6100 | 접속 및 조회, Agent 통신 |
| 브라우저, Paper | WebApp | HTTP 6188 | HTTP API 및 WebSocket. 내장 WebApp 사용 시 별도 활성화 |

기동 전에 동일 포트를 사용하는 프로세스가 있는지 확인한다. Linux에서는 `ss -lntup`, macOS에서는 `lsof -nP -i :6100 -i :6188`을 사용한다.

### 2. 배포 파일 압축 해제

배포 파일이 있는 디렉터리에서 실행한다. 예시의 설치 경로는 `$HOME/apps/scouter-2.21.4/scouter`이다. 기존 설치 경로와 겹치지 않는 새 디렉터리를 사용한다.

```bash
PACKAGE="$PWD/scouter-all-2.21.4.tar.gz"
INSTALL_DIR="$HOME/apps/scouter-2.21.4"
mkdir -p "$HOME/apps"
if mkdir "$INSTALL_DIR" && tar -xzf "$PACKAGE" -C "$INSTALL_DIR"; then
    export SCOUTER_HOME="$INSTALL_DIR/scouter"
    cd "$SCOUTER_HOME/server" && ls -l scouter-server-boot.jar startup.sh stop.sh conf/scouter.conf
fi
```

설치 디렉터리가 이미 존재하면 작업을 중단하고 기존 파일을 확인한다. 다른 터미널에서 작업할 때도 `SCOUTER_HOME`을 동일하게 지정한다.

### 3. 수집 서버 설정

`$SCOUTER_HOME/server/conf/scouter.conf`에 아래 항목을 설정한다. 동일한 키가 있는 경우 기존 값을 변경한다.

```properties
net_tcp_listen_ip=127.0.0.1
net_tcp_listen_port=6100
net_udp_listen_ip=127.0.0.1
net_udp_listen_port=6100
db_dir=./database
log_dir=./logs
net_http_server_enabled=false
```

- 같은 서버에서만 수집할 경우 위 설정을 사용한다.
- 다른 서버에서 접속할 경우 TCP 및 UDP 수신 IP를 Collector의 통신용 IP로 변경한다. Agent의 `net_collector_ip`에도 동일한 주소를 입력한다. 내장 WebApp은 127.0.0.1로 접속한다. TCP 수신 IP를 특정 외부 인터페이스로 한정하면 내장 WebApp의 접속이 실패할 수 있다. 이 경우 별도 WebApp을 사용하거나 루프백과 통신용 IP 모두에서 수신하도록 구성하고 접속 가능한 출발지를 제한한다.
- 수집 데이터와 로그의 상대 경로는 기동 디렉터리를 기준으로 한다. 별도 디스크 사용 시 절대 경로와 실행 계정의 쓰기 권한을 확인한다.
- 웹 조회가 필요한 경우 [WebApp 설정](https://github.com/TEC-OpenSource/scouter/wiki/WebApp)을 추가한다. HTTP 수신이 필요하지 않으면 아래 Telegraf 설정까지 확인한다.

**Telegraf를 사용하지 않는 경우**

통합 배포본의 `server/conf/scouter-telegraf.xml`에는 Telegraf 입력이 활성화되어 있다. [Collector 설정 처리](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.server/src/main/java/scouter/server/Configure.java#L1088-L1091) 과정에서 HTTP 서버를 활성화하므로 `net_http_server_enabled=false`만 지정해도 기본 HTTP 6180 포트가 열릴 수 있다.

Telegraf와 HTTP를 모두 사용하지 않는 경우 `scouter-telegraf.xml`에서 `<TelegrafConfig>` 바로 아래의 `<enabled>true</enabled>`를 `<enabled>false</enabled>`로 변경한다. 개별 측정 항목의 설정은 유지한다. 재기동 후 TCP 6100은 수신하고 HTTP 6180은 수신하지 않는지 확인한다. Telegraf를 사용하는 경우 해당 설정을 유지하고 HTTP 접근 범위와 포트 중복 여부를 확인한다.

### 4. 기동 및 확인

```bash
cd "$SCOUTER_HOME/server"
mkdir -p database logs
./startup.sh
tail -n 100 nohup.out
ls -lt logs
```

[startup.sh](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.server.boot/assembly/scripts/startup.sh)는 `./lib`에서 라이브러리를 읽고 기본 최대 Heap을 1 GiB로 지정한다. 기동 직후 프로세스가 종료되지 않았는지 확인하고, Linux에서 다음 명령으로 TCP와 UDP 수신 상태를 각각 확인한다.

```bash
ss -lnt | grep -E ':(6100|6180|6188)\b'
ss -lnu | grep ':6100'
```

Client에서 수집 서버의 접속 주소와 TCP 포트를 등록한다. 최초 계정 설정은 [설치 문서](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.document/main/Setup_kr.md)를 확인하고 외부 접속을 허용하기 전에 초기 비밀번호를 변경한다. [Agent 설치](https://github.com/TEC-OpenSource/scouter/wiki/Agent) 후 대상 객체와 지표가 표시되는지 확인한다.

### 5. 종료 및 재기동

```bash
cd "$SCOUTER_HOME/server"
bash ./stop.sh
```

[stop.sh](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.server.boot/assembly/scripts/stop.sh)는 현재 디렉터리의 `*.scouter` 파일을 삭제하여 종료를 요청한다. 반드시 해당 인스턴스의 설치 경로에서 실행한다. 프로세스 종료와 수신 포트 해제를 확인한 후 `./startup.sh`를 실행한다.

### 6. 버전 변경 시 확인 사항

1. 적용 중인 버전과 JDK, 설정 파일, 계정 정보, 플러그인 및 추가 라이브러리를 확인한다.
2. 기존 Collector를 종료한 후 `conf`, `db_dir`, `log_dir` 및 별도 관리 파일을 백업한다. 중앙 차단을 사용하는 경우 `db_dir/reject_control.dat`도 확인한다.
3. 새 디렉터리에 압축을 풀고 기존 설정과 신규 설정을 비교하여 필요한 항목만 반영한다. 두 Collector가 같은 데이터 디렉터리를 동시에 사용하지 않도록 한다.
4. 신규 버전에서 기존 데이터 조회, Agent 접속, 신규 거래 수집과 API 응답을 확인한다. 문제가 발생하면 신규 서버를 종료하고 기존 버전과 변경 전 백업을 기준으로 복구한다.

[Agent 설치](https://github.com/TEC-OpenSource/scouter/wiki/Agent) · [WebApp 설정](https://github.com/TEC-OpenSource/scouter/wiki/WebApp) · [운영 및 장애 확인](https://github.com/TEC-OpenSource/scouter/wiki/Troubleshooting)