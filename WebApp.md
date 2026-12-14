## WebApp 및 Paper 실시간 조회

WebApp은 Collector에 저장된 자료를 HTTP API와 WebSocket으로 제공한다. Paper는 이 데이터를 조회하는 별도의 웹 화면이다. Swagger에서 API 목록을 확인하는 작업과 Paper 화면을 설치하는 작업을 구분한다.

### 1. 실행 방식 선택

| 구분 | 내장 WebApp | 별도 WebApp |
|---|---|---|
| 기동 경로 | `server/startup.sh` | `webapp/startup.sh` |
| 설정 파일 | `server/conf/scouter.conf` | `webapp/conf/scouter.conf` |
| Collector 접속 | 127.0.0.1과 Collector의 TCP 수신 포트 | 접속 대상 서버 주소와 계정을 지정 |
| HTTP 포트 | 기본 6180. 아래 예시 및 `run-local.sh`는 6188 | 기본 6188 |

통합 배포본은 Telegraf 입력이 기본으로 활성화되어 있다. API를 사용하지 않아도 HTTP 수신이 필요할 수 있으므로 [Collector의 Telegraf 설정](https://github.com/TEC-OpenSource/scouter/wiki/Installation)을 확인한다.

같은 서버에서 두 방식을 함께 사용하는 경우 HTTP 포트가 중복되지 않도록 한다. 아래 예시는 한 가지 방식만 선택하여 실행하는 경우이다.

### 2. 내장 WebApp 설정

[Collector 설정](https://github.com/TEC-OpenSource/scouter/wiki/Installation)에서 `net_http_server_enabled`를 true로 변경하고 아래 내용을 반영한 후 재기동한다. 로컬에서 API 목록을 확인하는 예시이다.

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

HTTP 200 응답을 확인한다. 이후 API별 인증과 데이터 조회 여부를 확인한다. 위 설정의 IP 목록은 API 접근 조건이다. HTTP 포트 전체의 수신 인터페이스를 제한하지 않으므로 외부 접속 범위는 별도로 관리한다. Swagger를 사용하지 않는 환경에서는 `net_http_api_swagger_enabled=false`로 지정한다.

### 3. 별도 WebApp 설정

`webapp/conf/scouter.conf`에 아래 항목을 지정한다. `COLLECTOR_IP`, `USER_ID`, `PASSWORD`는 접속 대상에 맞게 변경하고 설정 파일의 읽기 권한을 제한한다. 사용자 정보가 포함된 파일은 저장소에 등록하지 않는다.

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

Collector 접속 및 로그인 결과를 확인한다. 다른 서버에서 접속할 때는 허용 IP를 실제 접속 환경에 맞게 구성한다. 종료 시 해당 `webapp` 디렉터리에서 `bash ./stop.sh`를 실행한다.

### 4. Paper 실시간 구독

1. Paper에서 접속할 WebApp과 조회할 서버, 객체 및 성능 지표를 선택한다.
2. WebSocket 연결 후 `/scouter/v1/ws/paper/realTime`으로 구독 조건을 전송한다.
3. WebApp은 서버별로 조건을 통합하여 5초마다 XLog, 방문자 수, 실행 중인 서비스 및 카운터를 조회한다.
4. 서버별 조회 결과에서 세션별 구독 조건에 해당하는 자료를 전송한다. 연결을 종료하면 해당 세션의 구독 정보를 제거한다.

아래는 [ClientParams](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.webapp/src/main/java/scouterx/webapp/layer/websock/dto/ClientParams.java)를 기준으로 작성한 메시지 예시이다. 서버 ID, 객체 해시, 객체 유형 및 카운터명은 조회할 대상의 실제 값으로 변경한다.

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

구독 조건을 변경하면 해당 세션의 설정을 교체한다. 변경할 항목만 보내면 기존 조건이 누락될 수 있으므로 전체 조건을 전송한다. 브라우저 개발자 도구에서 WebSocket 연결 상태 및 `MESSAGE`, `XLOG`, `VISITOR`, `ACTIVE_SERVICE_객체유형`, `COUNTER` 메시지를 확인한다. 연결 안내만 수신되는 경우 구독 조건과 Collector의 실제 데이터를 대조한다.

### 5. 운영 화면 및 계정 관리

- 과거 지표 조회 시 조회 시작일의 객체명을 우선 적용한다. 이력이 없으면 현재 Agent명, 객체 해시 순으로 표시한다.
- 전체 서버의 Agent 조회에 실패한 경우 직전 목록을 유지한다. 목록에 표시되더라도 마지막 지표 수집 시각을 함께 확인한다.
- 계정에 휴대전화 번호 항목을 추가하고 계정 및 그룹 삭제 내역을 파일과 메모리에 반영하였다. 그룹 정책 저장 성공 시 실패를 반환하던 오류를 수정하였다.

[Web API 문서](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.document/tech/Web-API-Guide_kr.md) · [PaperGlobalWebSocket.java](https://github.com/TEC-OpenSource/scouter/blob/dacce601f7d394ca75688b8b948a9991ec61a916/scouter.webapp/src/main/java/scouterx/webapp/layer/websock/PaperGlobalWebSocket.java) · [운영 및 장애 확인](https://github.com/TEC-OpenSource/scouter/wiki/Troubleshooting)