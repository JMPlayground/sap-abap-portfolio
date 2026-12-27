# Claude Code × SAP MCP 연동

Claude Code에 MCP 서버를 붙여, 교육용 SAP 서버의 ABAP 소스를 자연어로 조회 · 수정하는 개발 환경입니다. ECC 서버에서 막혔던 쓰기(저장 · 활성화)의 원인을 추적했고, S/4HANA 서버에서는 생성부터 활성화까지 성공했습니다.

| | |
|---|---|
| 기간 / 인원 | 2026.04.27 ~ 04.29 구축, 2026.12 쓰기 문제 재조사 · S/4HANA 연결 / 1명 |
| 환경 | SAP ECC, S/4HANA 2023 (교육용 서버) · Windows · Claude Code · Node.js |
| 연결 방식 | ADT REST API (`/sap/bc/adt`) |
| 현재 상태 | S/4HANA는 읽기 · 생성 · 저장 · 활성화 확인. ECC는 읽기만 동작 |

## 구성

```mermaid
flowchart LR
  A[Claude Code] -->|MCP| B[SAP MCP 서버]
  B -->|ADT REST API| C[SAP ECC · S/4HANA]
  A -->|MCP| D[Playwright]
  A -->|MCP| E[Notion]
```

## S/4HANA에서 쓰기 성공 (2026.12.27)

[sap-adt-mcp](https://github.com/yzonur/sap-adt-mcp)를 S/4HANA 2023(`SAP_BASIS` 758 SP03) 교육용 서버에 연결해, Claude Code에서 프로그램 생성 · 저장 · 문법 검사 · 활성화까지 마쳤습니다. `invalid lock handle` 오류는 나오지 않았습니다.

[![저장 · 활성화 결과](images/05_save_activate_result.png)](images/05_save_activate_result.png)

| 확인 항목 | 결과 |
|---|---|
| 접속 검증 | OK (HTTP 200) |
| 소스 읽기 | Include 1개를 읽고 FORM 2개의 역할을 설명 (10초) |
| 생성 · 저장 | `ZD18_MCP_TEST`를 패키지에 생성, 지정한 TR에 기록 |
| 문법 검사 · 활성화 | 오류 · 경고 없음, 비활성 버전 없음 |
| 소스 재확인 | SAP에서 다시 읽은 소스가 보낸 내용과 일치 (한글 포함) |
| 실행 | SAP GUI에서 실행해 문구와 날짜 출력 확인 |

## 따라 하기 (Windows · PowerShell)

준비물은 Node.js 22.19 이상, Claude Code, SAP 계정, 서버의 ADT 서비스(`/sap/bc/adt`)입니다.

### 1. 비밀번호를 환경 변수로 등록

설정 파일에 비밀번호를 직접 적지 않기 위한 단계입니다. 아래 명령을 실행하고 비밀번호를 입력합니다.

```powershell
[Environment]::SetEnvironmentVariable("SAP_PW", (Read-Host "SAP password"), "User")
```

PowerShell을 새로 열어야 적용됩니다. `[bool]$env:SAP_PW`가 `True`면 등록된 것입니다. 이 값은 Windows 사용자 환경 변수에 암호화 없이 저장되므로 공용 PC에서는 쓰지 않습니다.

### 2. 설정 파일 만들기

`<...>` 세 종류를 자기 값으로 바꿔 붙여 넣습니다. 처음에는 `readOnly`를 `true`로 둡니다.

```powershell
New-Item -ItemType Directory -Force "$HOME\.sap-adt-mcp" | Out-Null
@'
{
  "defaultSystem": "<SID>",
  "readOnly": true,
  "reporting": { "enabled": false },
  "systems": {
    "<SID>": {
      "host": "https://<서버 IP>:44300",
      "client": "100",
      "language": "EN",
      "user": "<SAP 계정>",
      "password": "env:SAP_PW",
      "rejectUnauthorized": false
    }
  }
}
'@ | Set-Content "$HOME\.sap-adt-mcp\config.json" -Encoding ascii
```

| 항목 | 의미 |
|---|---|
| `readOnly` | `true`면 저장 · 활성화 · 삭제를 모두 차단 |
| `reporting.enabled` | 기본값이 `true`(오류 보고를 제작자에게 전송)라서 끔 |
| `rejectUnauthorized` | `false`면 인증서 검증 생략. IP로 접속하는 교육용 서버라서 사용했고, 운영 서버에는 쓰지 않음 |

### 3. 접속 확인 후 Claude Code에 등록

```powershell
cmd /c "npx -y sap-adt-mcp --validate-config"
cmd /c "claude mcp add --scope user sap-adt -- cmd /c npx -y sap-adt-mcp"
cmd /c "claude mcp list"
```

첫 명령에서 `OK (HTTP 200)`, 마지막 명령에서 `sap-adt ... Connected`가 나오면 연결된 것입니다.

![접속 확인과 등록](images/01_validate_and_register.png)

### 4. 읽기부터 테스트

다른 SAP MCP가 함께 등록돼 있으면 사용할 서버를 프롬프트에 적습니다.

> sap-adt MCP만 사용해. include (이름) 소스를 읽고, get_data와 calc_data가 하는 일을 세 줄로 설명해줘. 읽기만 하고 수정은 하지 마.

![소스 읽기](images/02_read_source.png)

### 5. 쓰기 허용

`readOnly`를 `false`로 바꾸고 Claude Code를 다시 켭니다.

```powershell
$f = "$HOME\.sap-adt-mcp\config.json"
(Get-Content $f -Raw) -replace '"readOnly"\s*:\s*true', '"readOnly": false' | Set-Content $f -Encoding ascii
```

![읽기 전용 해제](images/03_readonly_off.png)

이 상태에서는 수정뿐 아니라 삭제와 TR 릴리즈도 가능합니다. 작업이 끝나면 `true`로 되돌립니다.

### 6. 새 프로그램으로 저장 테스트

기존 프로그램 대신 새 테스트 프로그램을 만들게 하고, 계획을 확인한 뒤 "진행"이라고 답했습니다.

![생성 계획](images/04_create_plan.png)

SAP GUI에서 활성 상태의 소스와 실행 결과를 확인했습니다.

![SAP GUI 소스](images/06_se38_source.png)

![실행 결과](images/07_run_result.png)

## MCP 서버 비교 (2026.04, ECC 서버에 직접 연결)

| 서버 | 읽기 | 쓰기 | 결과 |
|---|---|---|---|
| [mario-andreschak/mcp-abap-adt](https://github.com/mario-andreschak/mcp-abap-adt) | O | 기능 없음 | 프로그램 소스 조회 성공. 조회 도구 13개(Include, 클래스, FM, Where-Used 등) 제공 |
| [mario-andreschak/mcp-abap-abap-adt-api](https://github.com/mario-andreschak/mcp-abap-abap-adt-api) | O | 실패 | Lock은 잡히지만 저장할 때 `invalid lock handle` |
| [fr0ster/mcp-abap-adt](https://github.com/fr0ster/mcp-abap-adt) | O | 대상 없음 | 당시 버전에 Include(PROG/I) 수정 도구가 없음 |

쓰기가 안 되는 동안에는 역할을 나눠 썼습니다.

1. Claude Code가 소스를 읽고 분석해 수정 코드를 만듭니다.
2. 코드를 검토한 뒤 Eclipse ADT에 붙여 넣고 저장 · 활성화합니다.

대상은 `$TMP`와 `Z*` / `Y*` 객체로 한정하고, SAP 표준 객체는 수정하지 않습니다.

## ECC에서 쓰기가 실패한 원인

**4월 분석** — Lock과 저장이 서로 다른 세션에서 실행돼 핸들이 무효가 된다고 보고, MCP 서버가 세션 쿠키를 유지하지 않는 문제로 판단했습니다.

**12월 재조사** — 세션이 끊긴다는 것은 맞았지만, 원인은 MCP 서버가 아니라 SAP 릴리스일 가능성이 높습니다. `SAP_BASIS` 7.51 미만에서는 ADT의 HTTP 처리부가 세션 유지 헤더(`X-sap-adt-sessiontype: stateful`)를 무시해서, Lock 요청이 끝나는 순간 Lock도 풀립니다. ([arc-1 #293](https://github.com/arc-mcp/arc-1/issues/293), [abap-adt-mcp RFC 문서](https://github.com/williansaez/abap-adt-mcp/blob/main/docs/RFC.md))

같은 서버에서 Eclipse로는 저장이 되는 이유도 설명됩니다. Eclipse는 HTTP 대신 RFC(`SADT_REST_RFC_ENDPOINT`)로 연결하고, RFC는 연결이 열려 있는 동안 ABAP 세션 하나를 유지합니다.

| 서버 릴리스 | HTTP 쓰기 | 방법 |
|---|---|---|
| 7.51 이상 (S/4HANA 1610 이후) | 가능 | MCP 서버를 HTTP로 바로 연결 |
| 7.50 이하 (ECC EHP7 · EHP8) | 실패할 수 있음 | 같은 ADT 요청을 RFC로 전송 |

`SAP_BASIS` 758인 S/4HANA에서 HTTP 쓰기가 성공해 위 표와 맞는 결과가 나왔습니다. 다만 MCP 서버도 함께 바꿨으므로, 릴리스 차이만으로 해결됐다고 단정할 수는 없습니다.

## ECC에서 쓰기 가능한 후보 (2026.12, 문서 · 소스 코드 기준)

Eclipse를 거치지 않고 서버에 직접 연결하는 오픈소스만 비교했습니다. 실제 연결 테스트는 아직 하지 않았습니다.

| 서버 | 구버전 ECC 대응 | 필요한 것 |
|---|---|---|
| [abap-mcp-adt-powerup](https://github.com/babamba2/abap-mcp-adt-powerup) / [sc4sap](https://github.com/babamba2/superclaude-for-sap) | ECC 7.40에서 프로그램 · Include 쓰기 확인(제작자 기준), RFC 연결 지원 | RFC 사용 시 SAP .NET Connector |
| [abap-adt-mcp](https://github.com/williansaez/abap-adt-mcp) | RFC 연결 지원 | SAP NW RFC SDK |
| [ARC-1](https://github.com/arc-mcp/arc-1) | 7.51 미만이면 경고, 서버 측 Enhancement 필요 | 서버 관리자 작업 |
| [vibing-steampunk](https://github.com/oisee/vibing-steampunk) | 7.50 이상 대상, RFC는 읽기 위주 | 없음 (단일 실행 파일) |

1순위는 `abap-mcp-adt-powerup`입니다. ECC 7.40 호환표가 공개돼 있고, HTTP로 안 될 때 같은 도구에서 RFC로 바꿀 수 있습니다.

## 문제 해결

| 문제 | 해결 |
|---|---|
| fr0ster 서버가 실행 즉시 종료됨 | 진입점을 `dist/server/index.js`에서 `bin/mcp-abap-adt.js`로 변경 |
| 다른 폴더에서 MCP 서버가 보이지 않음 | local 스코프로 등록된 것을 `-s user`로 재등록 |
| Claude가 의도와 다른 MCP 서버를 사용함 | 프롬프트에 사용할 서버와 쓰지 않을 서버를 명시 |
| Notion API 400 오류 | 페이지 ID 대신 데이터베이스 ID 사용 |
| `.bat`에서 여러 줄 프롬프트가 잘림 | `prompt.txt`로 분리해 표준 입력으로 전달 |

## 같은 구조로 만든 자동화

Playwright MCP로 한국 · 동남아 채용 사이트의 SAP ABAP 공고를 모으고, Claude Code가 신입 기준으로 걸러 정리한 뒤 Notion 데이터베이스에 저장합니다. `.bat` 파일 하나로 수집부터 저장까지 실행합니다.

## 다음 단계

- S/4HANA: 기존 프로그램 복사본으로 수정 → 활성화 검증
- ECC: `SAP_BASIS` 릴리스를 확인하고 RFC 연결로 쓰기 검증

화면 조작이 필요한 작업은 [WebGUI 방식](../claude-chrome-sap-webgui)으로 나눴습니다.

접속 정보(`.env`, `config.json`, 토큰)는 저장소에 올리지 않습니다. 서버 주소, 시스템 ID, 계정, TR 번호는 이미지에서 가렸습니다.
