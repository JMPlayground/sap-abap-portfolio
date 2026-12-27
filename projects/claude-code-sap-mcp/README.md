# Claude Code × SAP MCP 연동

Claude Code에 MCP 서버를 붙여, 교육용 SAP ECC 서버의 ABAP 소스를 자연어로 조회 · 분석하는 개발 환경입니다. 쓰기(저장 · 활성화)가 막힌 원인을 추적하고, 해결할 수 있는 연결 방식까지 조사했습니다.

| | |
|---|---|
| 기간 / 인원 | 2026.04.27 ~ 04.29 구축, 2026.12 쓰기 문제 재조사 / 1명 |
| 환경 | SAP ECC (온프레미스) · Windows · Claude Code · Node.js |
| 연결 방식 | ADT REST API (`/sap/bc/adt`) |
| 현재 상태 | 읽기 · 분석 동작, 쓰기는 새 연결 방식 테스트 전 |

## 구성

```mermaid
flowchart LR
  A[Claude Code] -->|MCP| B[SAP MCP 서버]
  B -->|ADT REST API| C[SAP ECC]
  A -->|MCP| D[Playwright]
  A -->|MCP| E[Notion]
```

## MCP 서버 비교 (2026.04, 직접 연결)

| 서버 | 읽기 | 쓰기 | 결과 |
|---|---|---|---|
| [mario-andreschak/mcp-abap-adt](https://github.com/mario-andreschak/mcp-abap-adt) | O | 기능 없음 | 프로그램 소스 조회 성공. 조회 도구 13개(Include, 클래스, FM, Where-Used 등) 제공 |
| [mario-andreschak/mcp-abap-abap-adt-api](https://github.com/mario-andreschak/mcp-abap-abap-adt-api) | O | 실패 | Lock은 잡히지만 저장할 때 `invalid lock handle` |
| [fr0ster/mcp-abap-adt](https://github.com/fr0ster/mcp-abap-adt) | O | 대상 없음 | 당시 버전에 Include(PROG/I) 수정 도구가 없음 |

쓰기가 안 되는 동안에는 역할을 나눠 썼습니다.

1. Claude Code가 소스를 읽고 분석해 수정 코드를 만듭니다.
2. 코드를 검토한 뒤 Eclipse ADT에 붙여 넣고 저장 · 활성화합니다.

대상은 `$TMP`와 `Z*` / `Y*` 객체로 한정하고, SAP 표준 객체는 수정하지 않습니다.

## 쓰기 실패 원인

**4월 분석** — Lock과 저장이 서로 다른 세션에서 실행돼 핸들이 무효가 된다고 보고, MCP 서버가 세션 쿠키를 유지하지 않는 문제로 판단했습니다.

**12월 재조사** — 세션이 끊긴다는 것은 맞았지만, 원인은 MCP 서버가 아니라 SAP 릴리스일 가능성이 높습니다. `SAP_BASIS` 7.51 미만에서는 ADT의 HTTP 처리부가 세션 유지 헤더(`X-sap-adt-sessiontype: stateful`)를 무시해서, Lock 요청이 끝나는 순간 Lock도 풀립니다. ([arc-1 #293](https://github.com/arc-mcp/arc-1/issues/293), [abap-adt-mcp RFC 문서](https://github.com/williansaez/abap-adt-mcp/blob/main/docs/RFC.md))

같은 서버에서 Eclipse로는 저장이 되는 이유도 설명됩니다. Eclipse는 HTTP 대신 RFC(`SADT_REST_RFC_ENDPOINT`)로 연결하고, RFC는 연결이 열려 있는 동안 ABAP 세션 하나를 유지합니다.

| 서버 릴리스 | HTTP 쓰기 | 방법 |
|---|---|---|
| 7.51 이상 (S/4HANA 1610 이후) | 가능 | MCP 서버를 HTTP로 바로 연결 |
| 7.50 이하 (ECC EHP7 · EHP8) | 실패할 수 있음 | 같은 ADT 요청을 RFC로 전송 |

## 쓰기 가능한 후보 (2026.12, 문서 · 소스 코드 기준)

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

- 서버의 `SAP_BASIS` 릴리스 확인
- `$TMP` 테스트 프로그램으로 생성 → 수정 → 활성화 검증
- HTTP 쓰기가 실패하면 RFC 연결로 전환해 다시 검증

화면 조작이 필요한 작업은 [WebGUI 방식](../claude-chrome-sap-webgui)으로 나눴습니다.

접속 정보(`.env`, 토큰)는 저장소에 올리지 않습니다.
