## Collector 설치 및 기동

Linux 서버에 [통합 빌드](https://github.com/TEC-OpenSource/scouter/wiki/Build)로 만든 `scouter-all-2.21.4.tar.gz`를 설치하는 방법을 안내합니다. 아래 예시에서는 Collector와 Agent를 같은 서버에 설치합니다. 서로 다른 서버에 설치한다면 Collector의 수신 IP와 Agent의 전송 주소를 함께 변경하세요.

### 1. 설치 전 확인

JDK 21을 설치한 뒤 Collector를 실행할 계정으로 `java -version`을 실행해 버전을 확인합니다. 실행 계정으로 설치 디렉터리와 수집 데이터 및 로그 저장 경로에 파일을 쓸 수 있어야 합니다.

| 접속 주체 | 대상 | 포트 예시 | 용도 |
|---|---|---|---|
| Java Agent, Host Agent | Collector | UDP 6100 | 성능 데이터 전송 |
| Agent, Client, 별도 WebApp | Collector | TCP 6100 | 접속 및 조회, Agent 통신 |
| 브라우저, Paper | WebApp | HTTP 6188 | HTTP API 및 WebSocket. 내장 WebApp 사용 시 별도 활성화 |

기동 전에 다른 프로세스가 같은 포트를 사용 중인지 확인합니다. Linux에서는 `ss -lntup`, macOS에서는 `lsof -nP -i :6100 -i :6188`으로 확인할 수 있습니다.

### 2. 배포 파일 압축 해제

배포 파일이 있는 디렉터리에서 아래 명령을 실행합니다. 이 예시의 설치 경로는 `$HOME/apps/scouter-2.21.4/scouter`입니다. 기존 설치 파일을 덮어쓰지 않도록 새 디렉터리를 사용하세요.

```bash
PACKAGE="$PWD/scouter-all-2.21.4.tar.gz"
INSTALL_DIR="$HOME/apps/scouter-2.21.4"
mkdir -p "$HOME/apps"
if mkdir "$INSTALL_DIR" && tar -xzf "$PACKAGE" -C "$INSTALL_DIR"; then
    export SCOUTER_HOME="$INSTALL_DIR/scouter"
    cd "$SCOUTER_HOME/server" && ls -l scouter-server-boot.jar startup.sh stop.sh conf/scouter.conf
fi
```

설치 디렉터리가 이미 있다면 작업을 멈추고 기존 파일부터 확인하세요. 다른 터미널에서 작업을 이어갈 때는 `SCOUTER_HOME`을 같은 경로로 설정합니다.

### 3. 수집 서버 설정

`$SCOUTER_HOME/server/conf/scouter.conf`에 아래 설정을 추가합니다. 이미 같은 키가 있다면 기존 값만 변경하세요.

```properties
net_tcp_listen_ip=127.0.0.1
net_tcp_listen_port=6100
net_udp_listen_ip=127.0.0.1
net_udp_listen_port=6100
db_dir=./database
log_dir=./logs
net_http_server_enabled=false
```

- Collector와 Agent가 같은 서버에 있다면 위 설정을 그대로 사용합니다.
- 다른 서버에서 접속하려면 TCP와 UDP 수신 IP를 Collector의 통신용 IP로 변경하고 Agent의 `net_collector_ip`에도 같은 주소를 입력합니다.
- 내장 WebApp은 127.0.0.1로 Collector에 접속합니다. TCP 수신 IP를 특정 외부 인터페이스로 한정하면 내장 WebApp이 접속하지 못할 수 있습니다. 이때는 별도 WebApp을 사용하거나, 루프백과 통신용 IP에서 모두 요청을 받도록 설정한 뒤 접속을 허용할 출발지 IP를 제한하세요.
- 수집 데이터와 로그의 상대 경로는 Collector를 실행한 디렉터리를 기준으로 합니다. 별도 디스크에 저장한다면 절대 경로를 지정하고 실행 계정에 쓰기 권한이 있는지 확인합니다.
- 웹에서 지표를 조회하려면 [WebApp 설정](https://github.com/TEC-OpenSource/scouter/wiki/WebApp)을 추가합니다. HTTP를 사용하지 않는다면 아래의 Telegraf 설정도 확인하세요.

**Telegraf를 사용하지 않는 경우**

통합 배포본의 `server/conf/scouter-telegraf.xml`에서는 Telegraf 입력이 기본으로 켜져 있습니다. Telegraf 입력이 켜져 있으면 [Collector 설정 처리](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.server/src/main/java/scouter/server/Configure.java#L1088-L1091) 과정에서 HTTP 서버도 함께 활성화됩니다. 이 때문에 `net_http_server_enabled=false`로 설정해도 HTTP 기본 포트인 6180이 열릴 수 있습니다.

Telegraf와 HTTP를 모두 사용하지 않는다면 `scouter-telegraf.xml`에서 `<TelegrafConfig>` 바로 아래의 `<enabled>true</enabled>`를 `<enabled>false</enabled>`로 변경하세요. 개별 측정 항목의 설정은 그대로 둡니다. 재기동 후 TCP 6100 포트는 열려 있고 HTTP 6180 포트는 닫혀 있는지 확인합니다.

Telegraf를 사용한다면 기존 설정을 유지하고 HTTP 접근 범위와 포트 중복 여부를 확인하세요.

### 4. 기동 및 확인

```bash
cd "$SCOUTER_HOME/server"
mkdir -p database logs
./startup.sh
tail -n 100 nohup.out
ls -lt logs
```

[startup.sh](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.server.boot/assembly/scripts/startup.sh)는 `./lib`에서 라이브러리를 읽어 들입니다. 최대 Heap 크기의 기본값은 1 GiB입니다. 기동 직후 프로세스가 종료되지 않았는지 확인합니다. Linux에서는 아래 명령으로 TCP와 UDP의 수신 상태를 각각 확인할 수 있습니다.

```bash
ss -lnt | grep -E ':(6100|6180|6188)\b'
ss -lnu | grep ':6100'
```

Client에 수집 서버의 주소와 TCP 포트를 등록합니다. 계정을 처음 설정할 때는 [설치 문서](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.document/main/Setup_kr.md)를 참고하고, 외부 접속을 허용하기 전에 초기 비밀번호를 변경하세요. [Agent 설치](https://github.com/TEC-OpenSource/scouter/wiki/Agent)를 마치면 Client에 대상 객체와 지표가 표시되는지 확인합니다.

### 5. 종료 및 재기동

```bash
cd "$SCOUTER_HOME/server"
bash ./stop.sh
```

[stop.sh](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.server.boot/assembly/scripts/stop.sh)는 현재 디렉터리의 `*.scouter` 파일을 삭제해 종료를 요청합니다. 종료할 인스턴스의 설치 경로에서 실행하세요. 프로세스가 종료되고 수신 포트가 해제된 것을 확인한 뒤 `./startup.sh`를 실행합니다.

### 6. 버전 변경 시 확인 사항

1. 현재 사용 중인 Collector와 JDK 버전, 설정 파일, 계정 정보, 플러그인과 추가 라이브러리를 확인합니다.
2. 기존 Collector를 종료하고 `conf`, `db_dir`, `log_dir`과 별도로 관리하는 파일을 백업합니다. 중앙 차단을 사용한다면 `db_dir/reject_control.dat`도 백업에 포함됐는지 확인하세요.
3. 새 디렉터리에 압축을 풀고 기존 설정과 비교해 필요한 항목만 반영합니다. 두 Collector가 같은 데이터 디렉터리를 동시에 사용하지 않도록 주의하세요.
4. 새 버전에서 기존 데이터가 조회되고 Agent가 접속하는지 확인합니다. 새 거래가 수집되고 API가 정상적으로 응답하는지도 확인합니다. 문제가 생기면 새 Collector를 종료하고 기존 버전과 변경 전 백업으로 복구합니다.

[Agent 설치](https://github.com/TEC-OpenSource/scouter/wiki/Agent) · [WebApp 설정](https://github.com/TEC-OpenSource/scouter/wiki/WebApp) · [운영 및 장애 확인](https://github.com/TEC-OpenSource/scouter/wiki/Troubleshooting)