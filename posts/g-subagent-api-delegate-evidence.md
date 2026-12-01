---
id: apick-20261130-g-subagent-api-delegate-evidence
title: 에이픽 서브에이전트 사용법, 파일 업로드부터 근거 검수까지 10개 경로 #에이픽 #서브에이전트API #근거검수
labels: [에이픽 서브에이전트, 서브에이전트 API, 원문 근거 검수, 에이픽, apick-subagent, 코딩 에이전트 작업 위임, 문서 비교 요약 위임, Claude Code 서브에이전트, Codex 서브에이전트, apick]
status: ready
---
여러 문서를 읽고 비교하는 일을 코딩 에이전트의 대화창 안에서 전부 처리하면 컨텍스트가 빠르게 차고, 결과를 어디까지 믿어야 할지도 애매해집니다. 에이픽 서브에이전트는 조사·추출·요약·비교 같은 읽기 작업을 별도 작업으로 위임하고, 결과를 원문 인용과 해시로 검수하는 서비스입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 개발가이드를 정리한 설명서로, 설치와 연결 명령, 10개 REST 경로의 역할, 작업 접수부터 검수까지의 순서, 한도와 보관 기간, 정산 규칙, 오류 코드를 문서에 적힌 범위에서만 설명합니다.

![에이픽 서브에이전트 개발가이드, 설치 명령과 상태 경로](images/g-subagent-api-delegate-evidence/01.png)

*개발가이드 위쪽에서 조사·추출·요약·비교 위임 소개와 설치 명령, 상태 경로 GET 주소를 확인한 화면입니다.*

## 에이픽 서브에이전트는 무엇을 위임받나

개발가이드의 첫 문장은 "조사·추출·요약·비교를 위임하고, 원문 인용과 해시로 검수합니다"입니다. 작업 종류(`kind`)는 네 가지입니다.

| kind | 뜻 | 문서의 보충 설명 |
|---|---|---|
| `inventory` | 목록 | 문서에는 "목록"으로만 적혀 있음 |
| `extract` | 추출 | 문서에는 "추출"로만 적혀 있음 |
| `summarize` | 요약 | 목표와 관련된 원문 인용을 자료(파일)별로 묶음 |
| `compare` | 비교 | 동일 문구와 자료별 고유 문구를 구분 |

문서가 선을 긋는 부분도 분명합니다. 자동 근거 검증은 "인용·행·해시 일치 검사"이고, 의미 판단과 최종 결론은 주 에이전트가 검수한다고 적혀 있습니다. 즉 서브에이전트가 돌려준 결과를 그대로 결론으로 삼는 구조가 아니라, 인용이 원문과 맞는지는 기계가 확인하고 의미가 맞는지는 사람이나 주 에이전트가 판단하는 구조입니다.

## 설치와 연결: npm 패키지와 연결 코드

문서에 적힌 설치 절차는 네 줄의 명령입니다. Node.js 22.17 이상이 필요하고, Codex·Claude Code 설정의 기존 항목은 보존한다고 합니다.

```bash
npm install -g apick-subagent
apick-subagent install
# 마이페이지 › API 정보에서 연결 코드를 발급해 붙여 넣은 뒤 클라이언트 재시작
apick-subagent login
apick-subagent doctor
```

배포 파일로 직접 설치하는 방법(`npm install -g https://apick.app/downloads/apick-subagent-1.0.5.tgz`)도 문서에 있습니다. 인증키는 연결 코드를 `login`에 붙여 넣는 방식으로 연결하므로 키를 대화나 명령행 인자에 직접 적을 필요가 없습니다. 프로젝트 폴더를 열고 "이 자료의 비교를 apick-subagent에 위임하고 핵심 근거를 검수해 줘"처럼 요청하면 되는데, 문서는 "설치만으로 모든 요청의 위임이 강제되지는 않으며 작업에 맞는 위임 여부는 주 에이전트가 판단한다"고 분명히 적고 있습니다.

![에이픽 서브에이전트 작업 진행 순서, 업로드 접수 근거 검수](images/g-subagent-api-delegate-evidence/02.png)

*파일 업로드에서 검수 기록까지 이어지는 서브에이전트 작업 순서를 정리한 도해입니다.*

## 서브에이전트 REST 경로 10개

모든 요청에는 `Authorization: Bearer API_KEY`가 필요합니다. 개요 표의 경로를 정리했습니다.

| 번호 | 메서드·경로 | 역할 |
|---|---|---|
| 1 | GET `/rest/subagent/v1/status` | 접수 상태·잔액·지원 작업 |
| 2 | POST `/rest/subagent/v1/jobs` | 작업 접수(`kind`, `goal`, `file_ids`, `focus`, `acceptance`, `retention`) |
| 3 | POST `/rest/subagent/v1/files` | 상대경로 `path`, `bytes`, `sha256`, `retention`으로 업로드 시작 |
| 4 | POST `/rest/subagent/v1/files/{file_id}/parts` | `part_no`(0부터)와 base64 `data`를 반환된 `part_bytes` 크기로 순서대로 업로드 |
| 5 | POST `/rest/subagent/v1/files/{file_id}/complete` | 전체 크기·해시·텍스트 검증 후 파일 준비 |
| 6 | GET `/rest/subagent/v1/jobs/{job_id}` | 상태·결과·결과 해시, `cursor`로 다음 결과 조회 |
| 7 | POST `/rest/subagent/v1/jobs/{job_id}/evidence` | `evidence_ids`로 원문 인용·줄 번호·해시 조회 |
| 8 | POST `/rest/subagent/v1/jobs/{job_id}/review` | `result_hash`와 `decision`(`accepted` 또는 `rejected`) 기록 |
| 9 | POST `/rest/subagent/v1/jobs/{job_id}/cancel` | 작업 취소. 이미 쓴 비용이 확정되지 않았으면 확정된 뒤 정산 |
| 10 | GET `/rest/subagent/v1/usage` | 호출·토큰·캐시·과금·최근 작업 |

이 밖에 개요 표에는 `DELETE /files/{file_id}`(원문·관련 결과·캐시를 즉시 삭제하고 처리 중 작업을 취소)와 `DELETE /jobs/{job_id}`(결과·근거·캐시 삭제)도 있어, 개요 표는 12행이고 상세 항목 번호는 10개로 나뉩니다.

## 한 건의 작업이 흐르는 순서

문서의 설명을 순서대로 이으면 한 작업은 다음과 같이 진행됩니다. 아래는 문서의 경로 설명을 이어 붙인 흐름이며, 각 경로 화면의 요청 파라미터 칸이 "없음"으로 표시되어 있어 이 글은 개요 표에 적힌 항목명만 다룹니다.

| 단계 | 경로 | 핵심 |
|---|---|---|
| 1. 상태 확인 | `status` | 접수 가능 여부와 지원 작업 확인. 첫 확인용 목록 작업은 1P라고 문서에 안내 |
| 2. 파일 업로드 | `files` → `parts` → `complete` | 파일을 `part_bytes` 크기로 나눠 순서대로 올리고 마지막에 검증 |
| 3. 작업 접수 | `jobs` | `Idempotency-Key` 헤더를 함께 보냄 |
| 4. 결과 조회 | `jobs/{job_id}` | 결과가 길면 `cursor`로 다음 부분을 조회 |
| 5. 근거 대조 | `evidence` | 결과가 가리키는 인용·줄 번호·해시를 원문과 대조 |
| 6. 검수 기록 | `review` | 확인한 `result_hash`에 승인 또는 반려를 남김 |
| 7. 사용량 확인 | `usage` | 호출·토큰·캐시·과금 확인 |

접수 요청의 형태는 문서에 두 가지로 적혀 있습니다. 개요의 예시는 JSON 본문을 쓰고, 경로별 예제는 폼 필드를 씁니다.

```bash
# 개요의 예시: JSON 본문
curl -X POST https://apick.app/rest/subagent/v1/jobs \
  -H "Authorization: Bearer $APICK_API_KEY" \
  -H "Idempotency-Key: project-review-20261004-001" \
  -H "Content-Type: application/json" \
  -d '{"kind":"compare","goal":"문서 두 개의 차이와 충돌을 비교하세요","file_ids":["업로드 완료한 파일 ID"],"focus":[],"acceptance":["모든 주장에 원문 근거"],"retention":"seven_days"}'

# 경로별 예제: 폼 필드
curl --fail-with-body --request POST 'https://apick.app/rest/subagent/v1/jobs' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'kind=compare' \
  --form-string 'goal=문서 두 개의 차이와 충돌을 비교하세요' \
  --form-string 'file_ids[0]=업로드 완료한 파일 ID' \
  --form-string 'acceptance[0]=모든 주장에 원문 근거' \
  --form-string 'retention=seven_days'
```

![에이픽 서브에이전트 REST 경로 표와 MCP 도구 목록](images/g-subagent-api-delegate-evidence/03.png)

*스크롤 화면에서 REST 경로 표와 MCP 도구, 정산 안내 문구를 확인한 화면입니다.*

## 멱등 키와 재시도

접수에는 `Idempotency-Key`를 보내라는 것이 문서의 안내입니다. 같은 키와 같은 내용은 기존 작업을 돌려주고, 같은 키에 다른 내용을 보내면 409 오류(`IDEMPOTENCY_CONFLICT`)입니다. 응답이 유실되었을 때는 같은 키와 같은 내용을 유지하라고 하며, 연결을 끊는 것은 작업 취소가 아니라고 명시합니다. 따라서 네트워크가 끊겼을 때 새 키로 다시 접수하면 같은 작업이 두 번 만들어지고 비용도 두 번 예약될 수 있습니다. 같은 논리 작업에는 같은 키를 쓰는 습관이 필요합니다. `UNAVAILABLE`이 올 때도 새 키 재접수는 피하고 기존 작업 ID로 상태를 먼저 확인하라고 안내합니다.

## 한도·보관·삭제

| 항목 | 문서의 내용 |
|---|---|
| 한 작업의 범위 | 파일 150개, 합계 5MB 이하. 넘으면 `SCOPE_TOO_LARGE`이며 범위를 나눠 따로 접수, 청구하지 않음 |
| 기본 보관 | 자료는 7일 후 만료 |
| 보관 안 함 | `retention`을 `none`으로 보내면 검수 완료 후 삭제, 임시 보관은 최대 1시간 |
| 즉시 삭제 | `DELETE`로 가능 |
| 작업 크기 상품 한도 | 파일 수·토큰·누적 사용액의 상품 한도는 없다고 적혀 있음 |

마지막 줄은 5MB·150개 한도와 함께 읽어야 합니다. 문서는 "상품 한도는 없다"와 "한 작업은 파일 150개·합계 5MB 이하"를 모두 싣고 있으므로, 상품 단위의 누적 제한과 한 작업의 범위 제한은 서로 다른 개념으로 구분해 이해하는 것이 맞아 보이지만 두 문장의 관계는 문서가 따로 풀어 쓰지 않았습니다. 큰 자료는 범위를 나눠 여러 작업으로 접수하세요.

업로드한 파일은 외부 서비스로 전송됩니다. 비밀번호·인증키·개인정보·내부 운영 자료처럼 밖으로 나가면 안 되는 파일은 올리지 말고, 보관 기간과 삭제 방법을 먼저 확인하세요. 이는 문서 내용을 바탕으로 한 일반적인 권고입니다.

## 정산 규칙: 최소 1P, AI 작업 기본 5P

설치비·도입비·구독료는 없고 성공한 작업의 실제 사용량에 따라 정산합니다. 문서의 규칙을 표로 정리했습니다.

| 항목 | 내용 |
|---|---|
| 성공한 작업의 최소액 | 1P |
| AI를 사용한 작업의 최소액 | 작업당 기본요금 5P |
| 승인된 동일 결과 캐시 재사용 | 1P |
| 접수 시 | 예상 최대 비용을 예약하고 차액을 해제 |
| 실패·취소·자동 검증 실패 | 청구하지 않음 |
| 비용 미확정이 24시간 지속 | 예약을 해제 |

예를 들어 AI를 쓰는 요약 작업을 열 건 성공시키면 최소 50P(5P × 10건)가 청구 하한이며, 실제 청구는 사용량에 따라 더 커질 수 있습니다. 이 계산은 문서의 최소액으로 만든 예시이며 실제 청구액은 `usage` 경로나 마이페이지에서 확인하세요.

## MCP 연동과 도구 7가지

원격 MCP 주소는 `https://apick.app/mcp/subagent`이고 Bearer 인증을 지원하는 Streamable HTTP 클라이언트에서 연결합니다. 문서는 "원격 MCP는 이미 업로드한 자료로 작업하며, 내 컴퓨터의 파일을 올리는 일은 설치 패키지가 한다"고 구분합니다.

| 도구 | 기능 |
|---|---|
| `apick_status` | 상태·잔액 확인 |
| `apick_dispatch` | 멱등 작업 접수 |
| `apick_collect` | 짧은 결과와 다음 페이지 확인 |
| `apick_evidence` | 근거 조회 |
| `apick_review` | 결과 해시에 검수 기록 |
| `apick_cancel` | 작업 취소 |
| `apick_usage` | 내 사용 통계 |

## 오류 코드 7가지

| 코드 | 문서의 대응 |
|---|---|
| `AUTH_REQUIRED` | 키·계정·허용 IP 확인 |
| `INSUFFICIENT_POINTS` | 포인트 충전 후 다시 접수 |
| `IDEMPOTENCY_CONFLICT` | 기존 요청 내용 확인. 응답 유실에는 같은 키·같은 내용 유지 |
| `INTEGRITY_FAILED` | 자료·근거 검증 실패. 청구하지 않으며 상태 확인 후 내용 검토 |
| `SCOPE_TOO_LARGE` | 한 작업은 파일 150개·합계 5MB 이하. 범위를 나눠 접수, 청구하지 않음 |
| `UNAVAILABLE` | 기존 작업 ID로 상태 확인 먼저. 새 키 재접수는 피함 |
| `EXPIRED` | 자료 보관 기간 종료. 필요한 자료를 다시 업로드 |

![에이픽 서브에이전트 한도 150개 5MB와 정산 최소 1P 5P](images/g-subagent-api-delegate-evidence/04.png)

*한 작업의 파일 수와 용량 한도, 보관 기간, 최소 정산액을 숫자로 요약한 도해입니다.*

## 문서 안에서 어긋나 보이는 부분

해석하지 않고 병기합니다. 개요에는 접수 예시가 JSON 본문(`Content-Type: application/json`)인데 경로별 화면은 모두 `multipart/form-data`로 표시됩니다. 경로별 화면의 "요청 파라미터"는 모두 "없음, 인증 헤더만 보내면 된다"이고 응답 예시도 모든 경로가 같은 입력 오류 JSON(`success: false`)입니다. 따라서 이 화면의 예시는 실제 성공 응답 형태를 알려 주지 않으며, 필드의 정확한 이름은 `apick_status`로 연결을 확인한 뒤 실제 응답으로 확인하는 것이 안전합니다.

![에이픽 서브에이전트 접수 전 점검 목록](images/g-subagent-api-delegate-evidence/05.png)

*서브에이전트에 작업을 접수하기 전에 확인할 다섯 가지 항목입니다.*

## 자주 묻는 질문

**설치하면 모든 요청이 자동으로 위임되나요?**
아닙니다. 설치만으로 모든 요청의 위임이 강제되지는 않으며 위임 여부는 주 에이전트가 판단한다고 문서가 밝힙니다.

**결과가 맞는지는 누가 확인하나요?**
인용·행·해시가 원문과 일치하는지는 자동으로 검증합니다. 의미 판단과 최종 결론은 주 에이전트가 검수한다고 적혀 있습니다.

**접수한 작업을 연결 종료로 취소할 수 있나요?**
연결 종료는 작업 취소가 아닙니다. 취소는 `cancel` 경로로 합니다.

**자료는 얼마나 보관되나요?**
기본 7일 후 만료되고, `retention`을 `none`으로 보내면 검수 완료 후 삭제됩니다.

## 정리와 공식 문서 링크

에이픽 서브에이전트는 목록·추출·요약·비교 작업을 위임하고 인용·줄 번호·해시로 근거를 검수하는 10개 REST 경로와 7개 MCP 도구로 구성됩니다. 같은 작업에는 같은 `Idempotency-Key`를 쓰고, 한 작업은 150개·5MB 이하로 나누며, 결과는 근거를 대조한 뒤 승인 기록을 남기는 순서가 기본입니다. 최신 명세는 [서브에이전트 개발가이드](https://apick.app/dev_guide/subagent)에서, 인증키 발급은 [시작하기 가이드](https://apick.app/dev_guide/start)에서 확인하세요. 서비스 소개는 [에이픽 바로가기](https://apick.app)에 있으며, 정산 규칙과 한도는 2026-11-30 공개 문서 기준입니다.

#에이픽 #apick #에이픽서브에이전트 #서브에이전트API #apicksubagent #원문근거검수 #작업위임 #MCP연동
