## WebApp 및 Paper 실시간 조회

WebApp은 Collector에 저장된 데이터를 HTTP API와 WebSocket으로 제공합니다. Paper는 이 데이터를 브라우저에서 조회할 수 있는 웹 화면입니다. Swagger에서 API 목록이 보이더라도 Paper를 사용하려면 별도로 설치해야 합니다.

### 1. 실행 방식 선택

| 구분 | 내장 WebApp | 별도 WebApp |
|---|---|---|
| 기동 경로 | `server/startup.sh` | `webapp/startup.sh` |
| 설정 파일 | `server/conf/scouter.conf` | `webapp/conf/scouter.conf` |
| Collector 접속 | 127.0.0.1과 Collector의 TCP 수신 포트 | 접속 대상 서버 주소와 계정을 지정 |
| HTTP 포트 | 기본 6180(아래 예시와 `run-local.sh`에서는 6188 사용) | 기본 6188 |

통합 배포본에서는 Telegraf 입력이 기본으로 켜져 있습니다. API를 사용하지 않아도 HTTP 포트가 열릴 수 있으므로 [Collector의 Telegraf 설정](https://github.com/TEC-OpenSource/scouter/wiki/Installation)을 확인하세요.

아래에서는 내장 WebApp과 별도 WebApp 중 하나를 선택해 실행하는 방법을 설명합니다. 두 방식을 같은 서버에서 함께 사용한다면 서로 다른 HTTP 포트를 지정하세요.

### 2. 내장 WebApp 설정

로컬에서 API 목록을 확인하려면 [Collector 설정](https://github.com/TEC-OpenSource/scouter/wiki/Installation)에서 `net_http_server_enabled`를 true로 변경합니다. 아래 설정을 반영한 뒤 Collector를 재기동하세요.

```properties
net_http_server_enabled=true
net_http_port=6188
net_http_api_enabled=true
net_http_api_swagger_enabled=true
net_http_api_auth_ip_enabled=true
net_http_api_allow_ips=localhost,127.0.0.1,0:0:0:0:0:0:0:1,::1
net_http_api_auth_session_enabled=true
```

```bash
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:6188/swagger/
```

HTTP 200 응답이 오면 각 API의 인증과 데이터 조회가 정상적으로 동작하는지 확인합니다.

위 설정의 허용 IP 목록은 API 접근에만 적용됩니다. HTTP 서버가 요청을 받는 네트워크 인터페이스는 제한하지 않으므로 외부 접속 범위를 별도로 관리하세요. Swagger를 사용하지 않는다면 `net_http_api_swagger_enabled=false`로 지정합니다.

### 3. 별도 WebApp 설정

`webapp/conf/scouter.conf`에 아래 내용을 입력합니다. `COLLECTOR_IP`, `USER_ID`, `PASSWORD`는 실제 접속할 Collector의 주소와 계정 정보로 바꿔 주세요. 계정 정보가 들어 있는 설정 파일은 읽기 권한을 제한하고 저장소에 등록하지 마세요.

```properties
net_collector_ip_port_id_pws=COLLECTOR_IP:6100:USER_ID:PASSWORD
net_http_port=6188
net_http_api_auth_ip_enabled=true
net_http_api_allow_ips=127.0.0.1,::1
net_http_api_auth_session_enabled=true
net_http_api_swagger_enabled=false
```

```bash
cd "$SCOUTER_HOME/webapp"
./startup.sh
tail -n 100 nohup.out
```

로그에서 Collector에 정상적으로 접속하고 로그인했는지 확인합니다. 다른 서버에서 접속하려면 접속 환경에 맞게 허용 IP를 변경하세요. WebApp을 종료하려면 해당 `webapp` 디렉터리에서 `bash ./stop.sh`를 실행합니다.

### 4. Paper 실시간 구독

1. Paper에서 접속할 WebApp과 조회할 서버, 객체, 성능 지표를 선택합니다.
2. Paper는 WebSocket에 연결한 뒤 `/scouter/v1/ws/paper/realTime`으로 구독 조건을 전송합니다.
3. WebApp은 구독 조건을 서버별로 모아 5초마다 XLog, 방문자 수, 실행 중인 서비스와 카운터를 조회합니다.
4. WebApp은 조회 결과 중 각 세션에서 구독한 데이터만 전송합니다. 연결이 끊기면 해당 세션의 구독 정보를 삭제합니다.

아래는 [ClientParams](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.webapp/src/main/java/scouterx/webapp/layer/websock/dto/ClientParams.java)를 기준으로 작성한 구독 메시지 예시입니다. 서버 ID, 객체 해시, 객체 유형, 카운터명은 조회하려는 대상에 맞게 변경하세요.

```json
{
  "serverId": 1,
  "objHashes": [12345678],
  "objTypes": ["javaee"],
  "counterNames": ["TPS", "HeapUsed"],
  "xlogLoop": 0,
  "xlogIndex": 0,
  "xlogMaxCount": 10000
}
```

새 메시지를 보내면 해당 세션의 구독 조건 전체가 바뀝니다. 기존 조건을 유지하려면 변경할 항목과 함께 계속 사용할 조건도 모두 전송하세요.

브라우저 개발자 도구에서 WebSocket 연결 상태와 `MESSAGE`, `XLOG`, `VISITOR`, `ACTIVE_SERVICE_객체유형`, `COUNTER` 메시지를 확인합니다. 연결 안내만 표시된다면 구독 조건이 Collector에 수집된 데이터와 일치하는지 확인하세요.

### 5. 운영 화면 및 계정 관리

- 과거 지표를 조회하면 조회 시작일에 사용하던 객체명이 표시됩니다. 당시 기록이 없으면 현재 Agent명을 표시하고, Agent명도 없으면 객체 해시를 표시합니다.
- 전체 서버에서 Agent 목록을 가져오지 못하면 직전 목록을 유지합니다. 목록에 Agent가 보이더라도 마지막으로 지표를 수집한 시각을 함께 확인하세요.
- 계정 정보에 휴대전화 번호를 등록할 수 있습니다. 계정이나 그룹을 삭제하면 파일과 메모리에 모두 반영됩니다. 그룹 정책을 정상적으로 저장했는데도 실패로 표시되던 오류도 수정했습니다.

[Web API 문서](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.document/tech/Web-API-Guide_kr.md) · [PaperGlobalWebSocket.java](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.webapp/src/main/java/scouterx/webapp/layer/websock/PaperGlobalWebSocket.java) · [운영 및 장애 확인](https://github.com/TEC-OpenSource/scouter/wiki/Troubleshooting)