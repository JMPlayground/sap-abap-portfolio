# DDIC 정의

[← README](README.md)

## 네이밍 규칙

| 오브젝트 | 규칙 | 예시 |
|---|---|---|
| 테이블 | `ZTDT1` + 이름 | `ZTDT1DEP` |
| 데이터 엘리먼트 | `ZEDT1` + 필드명 | `ZEDT1DEPID` |
| 도메인 | `ZDDT1` + 필드명 | `ZDDT1DOCST` |
| Function Group / FM | `ZFGDT1` / `ZFMDT1` | `ZFMDT1BUDGET` |

- Delivery Class A, Data Class는 마스터 `APPL0` / 트랜잭션 `APPL1`
- 표준 데이터 엘리먼트가 있으면 그대로 사용 (`GJAHR`, `WAERS`, `SAKNR`, `BEGDA`, `ENDDA`, `BUKRS`, `BELNR_D`, `BAPI_MSG`)
- 금액은 `CURR 13,2` + 참조 필드 `WAERS` (TCURC)

## 상태값 도메인 (Fixed Value)

| 도메인 | 값 |
|---|---|
| `ZDDT1DOCST` 결재 상태 | D 임시저장 · W 상신 대기 · S 상신 · A 승인 완료 · J 반려 · P 전기 완료 |
| `ZDDT1MATCHST` 매칭 상태 | N 미처리 · L 결재 연결 · C 완료 |
| `ZDDT1APPRROLE` 결재 역할 | R 검토 · A 승인 |
| `ZDDT1APPRRST` 결재 결과 | W 대기 · A 승인 · J 반려 |
| `ZDDT1DOCTY` 문서 유형 | 1 정산 · 2 소명 |
| `ZDDT1DEPLV` 부서 레벨 | 1 대표 · 2 본부 · 3 팀 |
| `ZDDT1IFST` I/F 처리 상태 | W 대기 · S 성공 · E 오류 |
| `ZDDT1SENDST` FI 전송 상태 | W 대기 · S 성공 · E 실패 |
| `ZDDT1EMPST` 재직 상태 | 1 재직 · 2 휴직 · 3 퇴직 |
| `ZDDT1CARDST` 카드 사용 여부 | A 사용 · L 분실 · T 해지 |
| `ZDDT1TAXTY` 가맹점 과세유형 | 1 일반 · 2 간이 · 3 면세 |

## 마스터

**ZTDT1DEP** 부서

| 필드 | 키 | 타입 | 설명 |
|---|---|---|---|
| MANDT | PK | CLNT 3 | 클라이언트 |
| DEPID | PK | CHAR 10 | 부서 ID |
| DEPNM | | CHAR 40 | 부서명 |
| KOSTL | | CHAR 10 | 코스트센터 |
| HEADEMPID | FK | CHAR 10 | 부서장 사번 → ZTDT1EMP |
| UPDEP | FK | CHAR 10 | 상위 부서 → ZTDT1DEP (최상위는 공백) |
| DEPLV | | CHAR 1 | 부서 레벨 |

**ZTDT1POSITION** 직급

| 필드 | 키 | 타입 | 설명 |
|---|---|---|---|
| MANDT | PK | CLNT 3 | 클라이언트 |
| POSCD | PK | CHAR 2 | 직급 코드 |
| POSNM | | CHAR 20 | 직급명 |

**ZTDT1EMP** 직원

| 필드 | 키 | 타입 | 설명 |
|---|---|---|---|
| MANDT | PK | CLNT 3 | 클라이언트 |
| EMPID | PK | CHAR 10 | 사번 |
| DEPID | FK | CHAR 10 | 부서 → ZTDT1DEP |
| POSCD | FK | CHAR 2 | 직급 → ZTDT1POSITION |
| EMPNM | | CHAR 40 | 직원명 |
| EMAIL | | CHAR 241 | 이메일 (`AD_SMTPADR`) |
| ENTDT | | DATS 8 | 입사일 |
| EMPST | | CHAR 1 | 재직 상태 |

**ZTDT1CARD** 법인카드

| 필드 | 키 | 타입 | 설명 |
|---|---|---|---|
| MANDT | PK | CLNT 3 | 클라이언트 |
| CARDNO | PK | CHAR 16 | 카드번호 |
| EMPID | FK | CHAR 10 | 사용자 사번 → ZTDT1EMP |
| CARDST | | CHAR 1 | 사용 여부 |

**ZTDT1ACCT** 계정과목 (결재 종류)

| 필드 | 키 | 타입 | 설명 |
|---|---|---|---|
| MANDT | PK | CLNT 3 | 클라이언트 |
| ACCTCD | PK | CHAR 4 | 계정 코드 |
| ACCTNM | | CHAR 40 | 계정명 (중식 · 석식 · 회식 등) |
| SAKNR | | CHAR 10 | G/L 계정번호 |
| VATYN | | CHAR 1 | 부가세 공제 여부 |

**ZTDT1AUTH** 결재 권한

| 필드 | 키 | 타입 | 설명 |
|---|---|---|---|
| MANDT | PK | CLNT 3 | 클라이언트 |
| DEPLV | PK | CHAR 1 | 부서 레벨 |
| APPRLIMIT | | CURR 13,2 | 승인 한도 금액 |
| WAERS | | CUKY 5 | 통화 |

**ZTDT1DELEG** 결재 위임

| 필드 | 키 | 타입 | 설명 |
|---|---|---|---|
| MANDT | PK | CLNT 3 | 클라이언트 |
| FROMEMP | PK, FK | CHAR 10 | 위임자 사번 → ZTDT1EMP |
| BEGDA | PK | DATS 8 | 위임 시작일 |
| TOEMP | FK | CHAR 10 | 수임자 사번 → ZTDT1EMP |
| ENDDA | | DATS 8 | 위임 종료일 |
| REASON | | CHAR 100 | 위임 사유 |

## 트랜잭션

**ZTDT1KOSTL** 코스트센터 예산 · **ZTDT1KOSTLACCT** 코스트센터별 계정 예산

| 필드 | 키 | 타입 | 설명 |
|---|---|---|---|
| MANDT | PK | CLNT 3 | 클라이언트 |
| KOSTL | PK | CHAR 10 | 코스트센터 |
| GJAHR | PK | NUMC 4 | 회계연도 |
| ACCTCD | PK, FK | CHAR 4 | 계정 코드 → ZTDT1ACCT (KOSTLACCT만) |
| ALCAMT | | CURR 13,2 | 배정액 |
| CMTAMT | | CURR 13,2 | 가점유액 |
| EXEAMT | | CURR 13,2 | 집행액 |
| ADJAMT | | CURR 13,2 | 조정액 |
| WAERS | | CUKY 5 | 통화 |

KOSTL은 코스트센터 연간 총액, 실제 가점유 · 집행 차감은 KOSTLACCT에서 합니다.

**ZTDT1DOCH** 결재 헤더

| 필드 | 키 | 타입 | 설명 |
|---|---|---|---|
| MANDT | PK | CLNT 3 | 클라이언트 |
| DOCNO | PK | NUMC 10 | 문서번호 |
| ACCTCD | FK | CHAR 4 | 결재 종류 → ZTDT1ACCT |
| DRAFTEMPID | FK | CHAR 10 | 기안자 → ZTDT1EMP |
| DEPID | FK | CHAR 10 | 귀속 부서 → ZTDT1DEP |
| ORGDOC | FK | NUMC 10 | 원문서번호 → ZTDT1DOCH (소명 문서일 때) |
| DOCTY | | CHAR 1 | 문서 유형 |
| OVERYN | | CHAR 1 | 예산 초과 여부 |
| OVERBDG | | CURR 13,2 | 초과 금액 |
| TITLE | | CHAR 100 | 제목 |
| TOTAL | | CURR 13,2 | 총금액 |
| WAERS | | CUKY 5 | 통화 |
| DOCST | | CHAR 1 | 결재 상태 |
| DRAFTDT / DRAFTTM | | DATS 8 / TIMS 6 | 기안일시 |
| GJAHR | | NUMC 4 | 회계연도 |
| BKTXT | | CHAR 25 | 헤더 적요 |
| NOTE | | CHAR 255 | 비고 |

**ZTDT1DOCI** 결재 아이템

| 필드 | 키 | 타입 | 설명 |
|---|---|---|---|
| MANDT | PK | CLNT 3 | 클라이언트 |
| DOCNO | PK, FK | NUMC 10 | 문서번호 → ZTDT1DOCH |
| ITEMNO | PK | NUMC 3 | 항목번호 |
| USENO | FK | NUMC 10 | 카드 사용 순번 → ZTDT1CARDUSE |
| PSCNT | | NUMC 3 | 인원 수 |
| SGTXT | | CHAR 50 | 적요 |

**ZTDT1APPRLINE** 결재선

| 필드 | 키 | 타입 | 설명 |
|---|---|---|---|
| MANDT | PK | CLNT 3 | 클라이언트 |
| DOCNO | PK, FK | NUMC 10 | 문서번호 → ZTDT1DOCH |
| APPRSEQ | PK | NUMC 2 | 결재 순번 |
| APPREMP | FK | CHAR 10 | 결재자 사번 → ZTDT1EMP |
| ACTEMP | FK | CHAR 10 | 실제 처리자 사번 (위임 결재 시 수임자) |
| APPRROLE | | CHAR 1 | 결재 역할 |
| APPRRST | | CHAR 1 | 결재 결과 |
| APPRDT / APPRTM | | DATS 8 / TIMS 6 | 결재일시 |
| APPRCMT | | CHAR 255 | 결재 의견 (반려 사유) |

**ZTDT1CARDUSE** 카드 사용 내역

| 필드 | 키 | 타입 | 설명 |
|---|---|---|---|
| MANDT | PK | CLNT 3 | 클라이언트 |
| USENO | PK | NUMC 10 | 카드 사용 순번 |
| IFNO | FK | NUMC 10 | I/F 순번 → ZTDT1IFCARD |
| CARDNO | FK | CHAR 16 | 카드번호 → ZTDT1CARD |
| AUTHNO | | CHAR 10 | 카드 승인번호 |
| AUTHDT / AUTHTM | | DATS 8 / TIMS 6 | 승인일시 |
| STORENM | | CHAR 60 | 가맹점명 |
| STOREBIZNO | | CHAR 10 | 가맹점 사업자번호 |
| MCC | | CHAR 4 | 가맹점 업종 코드 |
| TAXTY | | CHAR 1 | 가맹점 과세유형 |
| NETAMT / VAT / TOTAL | | CURR 13,2 | 공급가액 · 부가세 (보정 후) · 합계 |
| WAERS | | CUKY 5 | 통화 |
| CANCYN | | CHAR 1 | 취소 여부 |
| MATCHST | | CHAR 1 | 매칭 상태 |

## 인터페이스

**ZTDT1IFCARD** 카드 승인 원본 — 받은 값을 그대로 저장, FK 없음

| 필드 | 키 | 타입 | 설명 |
|---|---|---|---|
| MANDT | PK | CLNT 3 | 클라이언트 |
| IFNO | PK | NUMC 10 | I/F 순번 |
| RECVDT / RECVTM | | DATS 8 / TIMS 6 | 수신일시 |
| IFST | | CHAR 1 | I/F 처리 상태 |
| ERRMSG | | CHAR 220 | 오류 메시지 |
| CARDNO ~ CANCYN | | | 카드사 원본 (카드번호, 승인번호 · 일시, 가맹점, 금액, 통화, 취소 여부) |

**ZTDT1IFFI** FI 전송

| 필드 | 키 | 타입 | 설명 |
|---|---|---|---|
| MANDT | PK | CLNT 3 | 클라이언트 |
| DOCNO | PK, FK | NUMC 10 | 문서번호 → ZTDT1DOCH |
| SENDST | | CHAR 1 | 전송 상태 |
| SENDDT / SENDTM | | DATS 8 / TIMS 6 | 전송일시 |
| BUKRS / GJAHR / BELNR | | | FI 전표 키 (회사코드 · 회계연도 · 전표번호) |
| ERRMSG | | CHAR 220 | 오류 메시지 |
