# Claude × SAP WebGUI 연동

SAP GUI를 브라우저로 여는 WebGUI(SAP GUI for HTML)에 접속하고, 크롬 확장 프로그램(Claude in Chrome)으로 Claude가 SAP 화면을 직접 조작하게 한 기록입니다. 접속이 막힌 원인을 단계별로 찾아 해결했습니다.

| | |
|---|---|
| 기간 / 인원 | 2026.12.27 / 1명 |
| 환경 | 교육용 SAP 서버 · Windows · Chrome · Claude in Chrome |
| 연결 방식 | SICF 서비스 `/sap/bc/gui/sap/its/webgui` (HTTPS) |
| 현재 상태 | SE11 조회, SE38 프로그램 복사 · 코드 수정 · 저장 · 활성화 · 실행까지 확인. SPRO 컨피그는 테스트 전 |

[![SE11](images/10_claude_se11.jpg)](images/10_claude_se11.jpg)

Claude가 SE11에서 테이블을 조회한 화면입니다. `PSCNT`가 NUMC라서 SQL `SUM`을 쓸 수 없다는 점을 여기서 확인했습니다.

## 프로그램 수정 테스트

기존 ALV 리포트를 `$TMP`에 복사한 뒤, Claude가 SE38에서 FORM 2개를 GROUP BY 방식으로 교체하고 저장 · 활성화 · 실행했습니다.

- 메인 프로그램, Include 5개, GUI Status, 화면을 함께 복사
- 한글 주석과 문자열이 깨지지 않고 저장됨
- 실행 결과 30건, 총계 7,612,500으로 기존 방식의 결과와 일치
- 원본 프로그램은 수정하지 않음

## 구성

```mermaid
flowchart LR
  A[Claude] -->|클릭 · 입력 · 화면 읽기| B[내 PC의 Chrome]
  B -->|HTTPS| C[ICM / SICF webgui]
  C --> D[SAP 트랜잭션]
```

로그인은 사용자가 직접 하고, Claude는 로그인된 브라우저를 이어서 사용합니다.

## 막힌 곳과 해결

| 증상 | 원인 | 해결 |
|---|---|---|
| `DNS_PROBE_FINISHED_NXDOMAIN` | SICF가 만든 주소의 서버 이름을 PC가 찾지 못함 | SAP Logon에 등록된 IP로 접속 |
| `Logon through HTTP is not possible; logon ticket is active for HTTPS only` | 서버가 HTTPS에서만 로그온 티켓을 발급 | HTTPS 포트(인스턴스 00 → `44300`)로 접속 |
| "연결이 비공개로 설정되어 있지 않습니다" | 이름 대신 IP로 접속해 인증서와 주소가 일치하지 않음 | SAP Logon의 IP와 같은지 확인한 뒤 진행 |

## 따라 하기

### 1. WebGUI가 켜져 있는지 확인

트랜잭션 `SICF` → Service Name에 `WEBGUI` → 실행(F8)

![SICF](images/01_sicf.png)

`default_host/sap/bc/gui/sap/its` 아래의 `webgui`(SAP GUI for HTML)를 찾습니다. `echo`, `error` 아래의 webgui는 다른 서비스입니다.

![트리](images/02_sicf_tree.png)

더블클릭했을 때 `Service (Active)`로 나오면 켜져 있는 것입니다. 활성화 · 비활성화는 서버 전체에 적용되므로 직접 바꾸지 않습니다.

![Active](images/03_service_active.png)

### 2. 주소 확인

`webgui` 우클릭 → Test Service를 누르면 브라우저가 열립니다. 서버 이름을 찾지 못하면 아래 화면이 나옵니다.

![NXDOMAIN](images/04_nxdomain.png)

SAP Logon → 서버 우클릭 → Properties → Connection에서 Application Server(IP)와 인스턴스 번호를 확인합니다. SAProuter 문자열이 채워져 있으면 브라우저로 바로 접속하지 못할 수 있습니다.

![SAP Logon](images/05_saplogon_ip.png)

### 3. HTTPS로 접속

HTTP(8000)로는 로그인 화면이 떠도 로그인되지 않습니다.

![HTTP 로그인 실패](images/07_http_login_fail.png)

HTTPS 포트로 접속합니다. 기본 포트는 `443 + 인스턴스 번호`이고, 다르면 `SMICM` → Goto → Services에서 확인합니다.

```
https://<서버 IP>:44300/sap/bc/gui/sap/its/webgui?sap-client=<클라이언트>
```

![인증서 경고](images/08_https_cert.png)

로그인하면 SAP Easy Access가 브라우저에 나옵니다.

![Easy Access](images/09_easy_access.jpg)

## MCP 방식과 비교

[Claude Code × SAP MCP 연동](../claude-code-sap-mcp)과 목적이 다릅니다. 두 방식 모두 같은 S/4HANA 교육용 서버에서 저장 · 활성화까지 확인했습니다.

| | MCP (ADT API) | WebGUI (브라우저) |
|---|---|---|
| 다루는 것 | ABAP 소스 · DDIC 객체 | SAP 화면 전체 |
| 방식 | API로 소스를 텍스트로 주고받음 | 화면을 보고 클릭 · 입력 |
| 준비 | Node.js, MCP 서버, ADT 서비스, 접속 정보 파일 | Chrome 확장 프로그램, webgui 서비스 |
| 비밀번호 | PC의 환경 변수나 `.env`에 저장 | 사용자가 매번 직접 입력 |
| 속도 | 긴 소스도 한 번에 조회 | 화면마다 몇 초 |
| 컨피그 · 트랜잭션 | 어려움 | 적합 |
| 확인한 범위 | 소스 조회, 프로그램 생성 · 저장 · 활성화 성공 (이전 ECC 서버에서는 저장 실패) | SE11 조회, SE38 코드 저장 · 활성화 · 실행 성공 |

- **소스 분석 · 코드 작성** → MCP. 여러 Include를 한 번에 읽고 비교할 수 있습니다.
- **SPRO 컨피그 · 마스터 데이터 · 테이블 조회 · 실행 결과 확인** → WebGUI. 화면이 있는 작업은 대부분 가능합니다.
- 하나만 준비한다면 설치가 적고 범위가 넓은 WebGUI가 시작하기 쉽습니다.

## 사용 원칙

- 비밀번호는 Claude에 전달하지 않고 직접 입력합니다.
- 조회부터 시작하고, 저장 · 활성화 전에는 변경 내용을 확인합니다.
- 인증서 경고는 IP를 확인한 교육용 서버에서만 넘어가고, 공용 와이파이에서는 접속하지 않습니다.

서버 주소와 계정은 이미지와 문서에서 모두 가렸습니다.
