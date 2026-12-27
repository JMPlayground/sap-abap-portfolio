# SAP ABAP Portfolio

SAP ECC에서 개발한 ABAP 프로그램과 SAPUI5 앱을 모아 둔 저장소입니다.

## Projects

### [MM] Purchasing Processing Info · [보기](projects/mm-purchasing-processing-info)

[![MM](projects/mm-purchasing-processing-info/images/02_main_alv.jpg)](projects/mm-purchasing-processing-info)

구매오더 기준으로 구매 · 입고 · 송장 데이터를 한 화면에서 조회하고, 입고 처리와 취소까지 하는 ABAP 리포트입니다. (개인 개발)

- ALV 3개(PO 상세 + 거래처 · 자재 요약)를 Splitter로 배치
- `BAPI_GOODSMVT_CREATE` / `CANCEL`로 입고 처리 · 취소
- Tabstrip 팝업에서 GR / IR 이력 조회 (1건은 상세 화면, 여러 건은 ALV)

### 법인카드 전자결재 · [보기](projects/abap-e-approval)

[![E-Approval](projects/abap-e-approval/images/01_workflow.png)](projects/abap-e-approval)

법인카드 사용 내역을 전자결재로 올리고, 부서장 결재선 승인을 거쳐 코스트센터 예산에 반영하는 경비 정산 시스템의 설계 · DDIC 구현입니다. (5인 팀 · 업무 흐름 정리, 시나리오 검증 설계, 발표 담당)

- 부서 계층 · 부서 레벨별 한도로 결재선(검토 R / 승인 A) 자동 생성
- 예산 가점유 · 집행 · 조정(릴리즈), 가용예산 조회 FM
- 16개 시나리오를 테이블 · 필드 단위로 검증

### 먹고리즘 · [보기](projects/ui5-mukgorithm)

[![Mukgorithm](projects/ui5-mukgorithm/images/02_random_screens.png)](projects/ui5-mukgorithm)

회사 근처 맛집 기록으로 점심 메뉴를 골라주는 SAPUI5 모바일 웹앱입니다. (5인 팀 · 랜덤 추천 화면과 데이터 설계 담당)

### Claude Code × SAP MCP 연동 · [보기](projects/claude-code-sap-mcp)

[![SAP MCP](projects/claude-code-sap-mcp/images/05_save_activate_result.png)](projects/claude-code-sap-mcp)

Claude Code에 MCP 서버를 붙여 ABAP 소스를 자연어로 조회 · 수정하는 개발 환경입니다. (개인 작업)

- S/4HANA에서 프로그램 생성 · 저장 · 활성화까지 확인, 단계별 연결 방법 정리
- 오픈소스 MCP 서버 3종을 직접 연결해 비교
- ECC 쓰기 시 `invalid lock handle` 오류의 원인을 SAP 릴리스별 세션 처리 차이까지 추적
- 구버전 ECC에서 쓰기가 가능한 RFC 연결 방식 조사

### Claude × SAP WebGUI 연동 · [보기](projects/claude-chrome-sap-webgui)

[![WebGUI](projects/claude-chrome-sap-webgui/images/10_claude_se11.jpg)](projects/claude-chrome-sap-webgui)

브라우저로 연 SAP GUI(WebGUI)를 Claude가 직접 조작하게 한 환경입니다. (개인 작업)

- DNS · HTTPS 로그온 티켓 · 인증서 문제를 차례로 찾아 접속
- SE38에서 코드 수정 · 저장 · 활성화 · 실행까지 확인
- 화면 사진과 함께 따라 할 수 있는 접속 절차
- MCP 방식과 용도 · 속도 · 확인 범위 비교

### ABAP SQL 50제 · [보기](mentoring/abap-sql-quiz)

[![Quiz](mentoring/abap-sql-quiz/images/01_quiz_card.png)](mentoring/abap-sql-quiz)

SAP CODE 멘토링에서 멘티 연습용으로 만든 Open SQL 문제 웹페이지입니다. 입력한 SELECT · DB 변경 문장을 실제로 실행해 결과로 채점합니다.

## 그 밖의 자료

[practice/ui5](practice/ui5) — UI5 수업 실습 4개 (기초 컨트롤, 라우팅, 생산 오더 관리 시험, OData 연동)

## 환경

SAP ECC · SAP GUI (SE11 / SE37 / SE38 / SE51 / SE41 / SE80) · SAP BAS · SAPUI5 1.154
