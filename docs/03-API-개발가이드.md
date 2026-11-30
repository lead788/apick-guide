# 에이픽 API 개발가이드: REST API 인증·요청·응답·오류 코드 정리

에이픽(apick.app) REST API를 호출할 때 모든 상품에 공통으로 적용되는 **인증 방식, 요청·응답 형식, 오류 코드, 재시도와 멱등성, 포인트 요금 단위**를 정리하고, 공개 개발가이드에 실린 상품 290개 페이지(공통 안내 포함)를 12개 문서(03-1~03-12)로 나누어 빠짐없이 옮겼습니다. 상품별 요청 파라미터·응답 필드·샘플 JSON은 03-1부터 03-12까지의 문서에서 찾을 수 있습니다.

- 기준: 2026-11-30 공개 화면(https://apick.app/dev_guide/ 와 하위 페이지). 가격·한도·필드는 바뀔 수 있으므로 호출 전 공식 페이지를 다시 확인하세요.
- 이 문서는 공개 개발가이드를 읽기 쉽게 재구성한 정리본입니다. 서비스 약관과 최신 사양은 공식 페이지가 우선합니다.

관련 문서: [README](../README.md) · [01-시작하기](01-시작하기.md) · [02-주요-기능](02-주요-기능.md) · [04-연동-가이드](04-연동-가이드.md) · [05-요금과-결제](05-요금과-결제.md) · [06-자주-묻는-질문](06-자주-묻는-질문.md) · [키워드](../../keywords.md)

![에이픽 회원가입·API 키 발급 안내 (2)](../images/signup-02.png)

## 한눈에 보는 공통 규칙

| 항목 | 내용 |
|---|---|
| 기본 주소 | `https://apick.app/rest/` (상품마다 경로가 다름. 예: `/rest/biz_detail`) |
| 인증 | `Authorization: Bearer 인증키` 권장. 기존 `CL_AUTH_KEY` 헤더도 계속 지원. 둘 다 보내면 `Authorization` 값을 사용 |
| 요청 본문 | 본문이 있는 요청은 `multipart/form-data`. 객체·배열은 `items[0][name]`처럼 항목별로 분리 |
| 응답 | JSON 또는 파일(PDF·이미지·음성 등). AI 대화 일부는 SSE 스트리밍 지원 |
| 성공 판정 순서 | HTTP 상태 → `api.success` → `data`(또는 `result`) → `api.cost` |
| 과금 | 선불 포인트(P)로 건당 차감. 실제 차감액은 응답의 `api.cost`로 확인 |
| 실패한 호출 | 입력 오류·조회 실패·시간 초과는 대부분 `api.cost`가 0(과금 없음). 상품별 예외는 각 상품 페이지 확인 |
| 테스트 | 호출 주소 끝에 `/test`를 붙이면 고정 응답을 돌려주며 포인트가 차감되지 않음(간편인증 자료 조회는 실제 승인 필요, 아래 참고) |

## 이런 경우에 쓰고, 이런 경우에는 맞지 않습니다

| 상황 | 판단 |
|---|---|
| 사업자·계좌·신분증·배송·검색처럼 정리된 결과를 JSON으로 바로 받고 싶다 | 개별 상품 REST 호출이 단순합니다. |
| 월 고정 요금 없이 쓴 만큼만 계산하고 싶다 | 선불 포인트·건당 단가 구조와 맞습니다. 단, 최소 충전 금액이 있습니다([05-요금과-결제](05-요금과-결제.md)). |
| 같은 상품을 하루에 수십만 건 이상 호출한다 | 건당 과금이라 호출 수에 비례해 비용이 늘어납니다. 호출 수·단가를 먼저 계산하고 캐시 설계를 하세요. |
| 사용자 간편인증 승인이 필요한 자료(소득·연금·면허 등)를 받는다 | 접수와 결과 조회가 분리되고, 테스트 모드가 없으며 실제 승인·실제 과금이 발생합니다. 개발 단계에서는 본인 또는 동의한 사용자의 정보로 소액 검증하세요. |
| 브라우저·모바일 앱에서 직접 호출하고 싶다 | 맞지 않습니다. 인증키가 노출됩니다. 반드시 자체 서버를 거치세요. |
| 웹훅·콜백으로 결과를 받고 싶다 | 간편인증 자료 조회형은 웹훅을 제공하지 않고 폴링만 지원합니다(공개 가이드 FAQ 기준). |

## 1. 인증

| 헤더 | 필수 | 설명 |
|---|---|---|
| `Authorization` | 권장 | `Bearer 인증키` 형식 |
| `CL_AUTH_KEY` | 선택 | 기존 인증 헤더. `Authorization` 대신 사용 가능 |

- 인증키는 가입 후 마이페이지에서 확인합니다. 서버 환경변수(예: `APICK_API_KEY`)에 두고 브라우저·모바일 앱·공개 저장소에는 넣지 않습니다.
- 마이페이지의 허용 IP가 비어 있으면 제한 없이 호출할 수 있습니다. 제한하려면 에이픽에 도착하는 공인 IPv4를 단일 주소 또는 CIDR(`/32` 등)로 등록하며, 저장 즉시 반영됩니다(공개 SDK 문서·MCP 가이드 기준).
- 재발급하면 기존 키는 즉시 무효가 됩니다. 운영 중인 서버는 재발급 직후 키를 교체해야 합니다(간편인증 조회 공통 가이드 기준).
- 사용자 간편인증은 API 인증과 별개입니다. API 인증은 서버의 인증키이고, 간편인증은 조회 대상 본인이 휴대폰에서 직접 승인하는 절차입니다.

![에이픽 API 도입 점검표 (3)](../images/checklist-03.png)

## 2. 요청 형식

- 본문이 있는 요청은 `multipart/form-data`입니다. `Content-Type`의 boundary는 사용하는 HTTP 라이브러리가 설정하게 두세요.
- 객체와 배열은 값을 개별 필드로 나눕니다. 배열 인덱스는 0부터 연속이어야 합니다.

```text
messages[0][role]=user
messages[0][content]=안녕하세요
file_ids[0]=ID_A
file_ids[1]=ID_B
```

- 본문이 없는 GET과 MCP의 JSON-RPC 요청은 그대로 사용합니다. 기존 JSON·폼 요청은 호환용으로 계속 처리됩니다.
- 본문이 필요 없는 POST(예: `/rest/info`)는 빈 multipart 본문을 보내야 하는 라이브러리가 있습니다. 공개 가이드의 cURL 예제는 `--header 'Content-Type: multipart/form-data; boundary=apick-empty'`와 함께 종료 boundary만 보냅니다.
- 상품별로 필수·선택 값, 허용 형식, 최대 길이·파일 크기가 다릅니다. 파일을 받는 상품은 파일 파트로 보내며 허용 형식·크기는 각 상품 페이지의 요청 파라미터 표를 확인하세요.

## 3. 응답 형식과 성공 판정

JSON 응답은 크게 `data`(업무 결과)와 `api`(호출 공통 정보)로 구성됩니다.

```json
{
  "data": { "success": 1 },
  "api": { "success": true, "cost": 60, "ms": 206, "pl_id": 9734570 }
}
```

| 필드 | 설명 |
|---|---|
| `api.success` | 에이픽 서버가 요청을 정상 처리했는지. `true`여도 업무 결과가 실패일 수 있음 |
| `api.cost` | 이번 호출에서 실제로 차감된 포인트. 실패·무료 조회·같은 요청의 멱등 재전송은 0 |
| `api.ms` | 서버 처리 시간(밀리초). 응답에 포함된 경우에만 제공 |
| `api.pl_id` | 포인트 차감 기록 ID. 차감이 발생한 호출에만 값이 있음. 과금 문의 시 사용 |
| `api.delayed`, `api.notice` | 조회 기관 응답 지연·점검 안내. 에이픽 시스템 문제가 아니며 처리하지 못한 호출은 과금되지 않음 |
| `data.success` | 업무 처리 결과 코드. 1은 정상, 0은 실패 또는 무료 응답. 서비스에 따라 2·3 같은 추가 값을 씀 |
| `data.error` | 업무 실패 사유 문구(실패한 경우) |

권장 판정 순서:

1. HTTP 상태: 전송·인증·입력 오류
2. `api.success`: API 처리 여부
3. `data`(또는 `result`): 업무 결과와 오류 문구
4. `api.cost`: 이번 요청의 과금

주의할 점:

- 포인트 부족은 HTTP 200이어도 `result.error`가 있으면 실패입니다.
- 오류 응답에서도 `api.success`가 `true`일 수 있습니다. 업무 성공 판정에는 `data.error` 유무와 상품별 상태값을 쓰세요.
- 응답에 개인정보가 들어 있을 수 있으므로 서버 로그에 전체 응답을 남기지 마세요.

### 파일을 돌려주는 상품

PDF·이미지·음성 같은 파일을 돌려주는 상품은 본문에 파일을 담고, 처리 결과와 요금을 응답 헤더로 알립니다. 실패하면 JSON 오류가 올 수 있으므로 HTTP 상태와 `Content-Type`을 먼저 확인하세요.

| 헤더 | 설명 |
|---|---|
| `success` | API 서버 정상 응답 여부 |
| `cost` | 호출 요금 |
| `ms` | 응답 시간 |
| `X-Apick-Delay-Notice` | 조회 기관 지연 시 `1` |
| `X-Apick-Notice` | 지연 안내 문구(URL 인코딩). `X-Apick-Delay-Notice`가 `1`일 때만 옴 |

### 간편인증 자료 조회형 상품의 상태 판정

사용자 승인이 필요한 조회 상품은 `/rest/req_<항목>`(인증 요청)과 `/rest/get_<항목>`(결과 조회) 두 개로 나뉩니다. 이 유형은 HTTP 상태나 `api.success`가 아니라 `data.status`와 `data.resultAvailable`로 판정합니다.

| `data.status` | 의미 |
|---|---|
| `AUTH_REQUESTED`·`AUTH_WAITING` | 승인 대기 중(실패가 아님) |
| `AUTH_COMPLETED`·`COLLECTING` | 승인 완료, 정보 조회 중(실패가 아님) |
| `SUCCESS`·`PARTIAL_SUCCESS` | 완료(부분 성공 포함). `resultAvailable=true`이면 `result` 사용 |
| `FAILED`·`AUTH_EXPIRED`·`AUTH_REJECTED` | 종료 상태. 사용자에게 다시 시도할지 물어보는 흐름으로 처리 |

자세한 진행 절차와 요금 계산은 [03-1 문서의 조회 API 공통 가이드](03-1-시작하기-공통규칙-테스트-MCP.md#data)에 있습니다.

## 4. 공통 오류

### 인증·포인트 오류(`result.error` 문구)

| 문구 | HTTP | 의미·조치 |
|---|---|---|
| 유효하지 않은 API키 입니다. | 401 | `Authorization: Bearer` 헤더의 인증키를 확인 |
| 허용되지 않은 IP주소 입니다. | 401 | 마이페이지의 허용 IP 설정과 요청 서버 IP를 확인 |
| 비활성화된 계정입니다. | 401 | 계정 이용 상태를 고객지원으로 문의 |
| 사용 가능한 포인트이 부족합니다. | 200 | HTTP 200이어도 `result.error`가 있으면 실패. 충전 후 재요청. 과금되지 않음 |
| 인증 정보를 확인할 수 없습니다. | 424 | 일시적 확인 실패. 잠시 후 재시도 |

### 폼 입력 오류(`error.code`)

| 코드 | HTTP | 의미·조치 |
|---|---|---|
| `FORM_DATA_INVALID` | 400 | 필드 이름·값의 타입·배열 인덱스 확인. 인덱스는 0부터 연속 |
| `FORM_DATA_FIELD_CONFLICT` | 400 | 같은 값과 중첩 경로를 동시에 지정하지 않기 |
| `MULTIPART_LIMIT_OR_PARSE_ERROR` | 400·413 | boundary·파일 크기·필드 개수 확인. 서비스별 제한이 우선 |

### 업무 오류와 기타 상태

| 상황 | 응답 | 조치 |
|---|---|---|
| 입력값 오류·대상 없음·일시 실패 | `data.error` + `data.success=0`, HTTP 400·404·408·424 | `api.cost`는 0. 입력 오류는 값을 고쳐 재요청, 408·424는 잠시 후 한 번만 재시도하고 같은 입력의 빠른 반복은 피함 |
| 처리 시간 초과 | HTTP 408, `data.success=3`인 상품이 있음 | 과금 없음. 잠시 후 같은 요청 재전송 |
| 포인트 부족(결과 청구 시점, 간편인증형) | HTTP 402 + `data.error` | 과금 없음. 충전 후 같은 `transactionId`로 결과 재조회 |
| 종료된 상품 | HTTP 410, `PRODUCT_RETIRED`(공개 SDK 문서 기준) | 과금 없음. 대체 상품 확인 |
| 인증 대기 중 재요청 | 기존 `transactionId` 반환, `success=0`, `charged=false` | 과금 없음. 새로 접수하지 말고 기존 요청 상태 확인 |

상품 고유의 오류 문구·코드는 각 상품 페이지(03-1~03-12)의 "오류 코드" 항목에 있습니다.

![에이픽 API 포인트 요금 안내 (3)](../images/pricing-03.png)

## 5. 재시도·타임아웃·멱등성

| 주제 | 공개 가이드 기준 내용 |
|---|---|
| 자동 재시도 | 중복 과금을 막으려고 공식 Node.js SDK(`apick-api`)는 실패한 요청을 자동 재시도하지 않습니다. 직접 만들 때도 횟수 상한을 두세요. |
| 클라이언트 시간 제한 | 상품마다 최대 처리 시간이 다릅니다(예: 사업자 정보 조회는 최대 30초라 30초 이상, 구글 검색은 길면 30초 가까이, SNS 조회는 20~60초대라 100초 이상 권장). 상품 페이지의 처리 시간 안내를 따르세요. |
| 일시 오류 | 408·424는 잠시 뒤 한 번 재시도. 같은 입력의 짧은 간격 반복은 피함 |
| `Retry-After` | 구글 검색 등 일부 상품은 일시 거절 시 `Retry-After`(초) 헤더를 함께 보냄. 그 시간 뒤에 재요청 |
| 폴링 간격 | 간편인증 조회·작업형 상품은 5 → 10 → 20 → 30초로 늘리고 이후 30초 유지를 권장(서버 제한이 아닌 권장값). 결과를 받으면 즉시 폴링 중단 |
| 호출 제한 | 간편인증 조회 공통 가이드는 분당 호출 제한이 없다고 안내하지만, 과도한 호출은 서버 전체에 영향을 주므로 간격을 지키라고 권고합니다. |
| 중복 요청 병합 | 간편인증 조회는 같은 계정·같은 상품의 진행 중 요청이나 최근 30초 내 요청이 있으면 인증을 다시 보내지 않고 기존 `transactionId`를 돌려줌(과금 없음) |
| 멱등성 키 | `idempotency_key`를 받는 상품: 1원 인증, 전자세금계산서·현금영수증 발급류, 영상 생성 작업(Seedance·Veo·Kling·Gemini), 음성 합성(TTS) 작업, 등기 열람·발급 작업, 부동산종합보고서, 등기 변동 알림 등. 형식·길이는 상품마다 다릅니다(예: 1원 인증은 영문·숫자와 `- _ . :` 1~80자). 같은 작업을 재전송할 때는 같은 키, 새 작업에는 새 키를 씁니다. |

멱등성 키가 없는 상품에서 응답이 유실되면 같은 요청을 무조건 다시 보내지 말고, 상품이 제공하는 상태 조회·`api.pl_id`·마이페이지 사용 내역으로 먼저 확인하세요.

## 6. 요금 단위

- 단위는 포인트(P)이며 충전한 포인트에서 호출 시 차감됩니다. 단가는 상품마다 다릅니다(예: 사업자 정보 조회 60P, 구글 키워드 검색 7P, 택배 배송조회 10P. 2026-11-30 공개 화면 값).
- 대부분은 정상 응답에만 차감합니다. 접수형 상품은 접수 시점에 먼저 차감하고 실패 시 환급하거나, 접수 단계와 결과 단계로 나누어 과금합니다(간편인증 조회: 인증 요청 20P + 결과 상품별 단가 등).
- AI 대화는 모델별 입력·출력 단위 요금에 요청당 기본 요금이 더해지는 구조이며, 모델 카탈로그와 가격표는 03-6 문서의 `llm_models` 항목을 보세요.
- 일부 상품은 최초 1회 이상 결제한 계정만 사용할 수 있습니다. 가입 포인트로는 OCR 3회, TTS 1회(300자 이하)를 체험할 수 있다고 공개 가이드가 안내합니다. 목록은 [03-1 문서의 시작하기](03-1-시작하기-공통규칙-테스트-MCP.md#start)에 있습니다.
- 충전·환불·유효기간은 [05-요금과-결제](05-요금과-결제.md)를 보세요.

## 7. 상품 유형별 호출 패턴

| 유형 | 흐름 | 예 |
|---|---|---|
| 단건 조회 | 요청 1회 → JSON 응답 | 사업자 정보 조회, 구글 검색, 택배 배송조회 |
| 파일 입력 | 파일 파트 업로드 → JSON 또는 파일 응답 | OCR, 신분증 마스킹, PDF 변환 |
| 작업형(비동기) | 작업 접수 → `job_id` → 상태 조회 → 결과 다운로드 | TTS, 영상 생성, 대량 이미지, 등기 열람·발급 |
| 간편인증 자료 조회 | `req_*` 접수 → 사용자 승인 → `get_*` 폴링 | 국민연금·국세·운전면허·소득 자료 등 |
| AI 대화 | 요청 → JSON 또는 SSE 스트림 | LLM 채팅 |

작업형 결과 중 일부(예: TTS의 MP3·자막)는 한 번만 내려받을 수 있습니다. 내려받기 전에 저장 준비를 하세요.

![에이픽 회원가입·API 키 발급 안내 (3)](../images/signup-03.png)

## 8. 테스트 API(`/test`)

호출 주소 끝에 `/test`를 붙이면(GET·POST 모두) 고정된 정상 응답과 오류 응답을 돌려받습니다. 과금·포인트 차감·이용 기록이 생기지 않으며, 응답에 `api.test: true`가 표시됩니다. `test_case` 값으로 정상(`success`)과 오류 응답을 고를 수 있습니다. 실제 요금·결과를 확인하려면 `/test` 없는 원래 주소를 호출해야 합니다. 간편인증 자료 조회는 샌드박스가 없고 실제 승인과 과금이 발생합니다. 자세한 내용은 [03-1 문서의 테스트 API](03-1-시작하기-공통규칙-테스트-MCP.md#test_api)를 보세요.

```bash
# 예: OCR 상품의 테스트 응답 (인증키는 환경변수에서 읽음)
printf '%s\r\n' '--apick-empty--' | curl --fail-with-body --request POST 'https://apick.app/rest/ocr/test' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header 'Content-Type: multipart/form-data; boundary=apick-empty' \
  --data-binary @-
```

## 9. 명세 내보내기와 AI 도구용 문서

각 상품 개발가이드 페이지 상단에는 명세 내보내기 메뉴가 있어 OpenAPI 3.0.3, Postman 컬렉션, Markdown 형식으로 내려받을 수 있습니다(페이지 주소에 `?format=openapi`, `?format=postman`, `?format=markdown`을 붙이는 방식). AI 도구용으로 문서 전문을 복사하는 버튼도 제공됩니다. 직접 REST를 연동할 때는 이 명세를 가져다 쓰면 편합니다.

## 10. 상품 색인

아래 표는 개발가이드 페이지 290개를 분류별 문서(03-1~03-12)로 나눈 색인입니다. 상품 이름을 누르면 해당 문서의 항목으로 이동합니다. 요금 열은 개발가이드 상단 요약의 표기를 그대로 옮긴 값입니다.

### [03-1-시작하기-공통규칙-테스트-MCP](03-1-시작하기-공통규칙-테스트-MCP.md) — 시작하기·공통 규칙·테스트 API·MCP·서브에이전트 (6개)

| 상품 | 엔드포인트 | 요금(공개 화면 표기) |
|---|---|---|
| [시작하기](03-1-시작하기-공통규칙-테스트-MCP.md#start) | `POST /rest/info` | - |
| [라이선스 정보 조회 API](03-1-시작하기-공통규칙-테스트-MCP.md#info) | `POST /rest/info` | 서비스별 요금 조건 확인 |
| [테스트 API — 모든 상품을 포인트 차감 없이 호출](03-1-시작하기-공통규칙-테스트-MCP.md#test_api) | `POST /rest/ocr/test` | 서비스별 요금 조건 확인 |
| [조회 API 공통 가이드](03-1-시작하기-공통규칙-테스트-MCP.md#data) | - | - |
| [MCP 연동 (AI 에이전트)](03-1-시작하기-공통규칙-테스트-MCP.md#mcp) | - | - |
| [서브에이전트 REST API(apick-subagent 연동)](03-1-시작하기-공통규칙-테스트-MCP.md#subagent) | `GET /rest/subagent/v1/status`<br>`POST /rest/subagent/v1/jobs`<br>`POST /rest/subagent/v1/files` 외 7개 | 서비스별 요금 조건 확인 |

### [03-2-진위확인-OCR-유효성검사](03-2-진위확인-OCR-유효성검사.md) — 진위 확인·OCR·물체 인식·유효성 검사 (32개)

| 상품 | 엔드포인트 | 요금(공개 화면 표기) |
|---|---|---|
| [전자세금계산서 발급사실 확인 API](03-2-진위확인-OCR-유효성검사.md#tax_invoice_third_party_check) | `POST /rest/tax_invoice_third_party_check` | 기본 단가 40P · 건당 |
| [주민등록증 진위 확인 API](03-2-진위확인-OCR-유효성검사.md#identi_card1) | `POST /rest/identi_card/1` | 기본 단가 40P · 건당 |
| [운전면허증 진위 확인 API](03-2-진위확인-OCR-유효성검사.md#identi_card2) | `POST /rest/identi_card/2` | 기본 단가 40P · 건당 |
| [여권 진위 확인 API](03-2-진위확인-OCR-유효성검사.md#identi_card3) | `POST /rest/identi_card/3` | 기본 단가 40P · 건당 |
| [주민등록등본 진위 확인 API](03-2-진위확인-OCR-유효성검사.md#identi_card4) | `POST /rest/identi_card/4` | 기본 단가 40P · 건당 |
| [외국인등록증 진위 확인 API](03-2-진위확인-OCR-유효성검사.md#identi_card5) | `POST /rest/identi_card/5` | 기본 단가 40P · 건당 |
| [주민등록증 진위 확인 API (이미지·PDF)](03-2-진위확인-OCR-유효성검사.md#identi_card_image1) | `POST /rest/identi_card_image/1` | 기본 단가 60P · 건당 |
| [운전면허증 진위 확인 API (이미지·PDF)](03-2-진위확인-OCR-유효성검사.md#identi_card_image2) | `POST /rest/identi_card_image/2` | 기본 단가 60P · 건당 |
| [여권 진위 확인 API (이미지·PDF)](03-2-진위확인-OCR-유효성검사.md#identi_card_image3) | `POST /rest/identi_card_image/3` | 기본 단가 60P · 건당 |
| [주민등록등본 진위 확인 API (이미지·PDF)](03-2-진위확인-OCR-유효성검사.md#identi_card_image4) | `POST /rest/identi_card_image/4` | 기본 단가 60P · 건당 |
| [외국인등록증 진위 확인 API (이미지·PDF)](03-2-진위확인-OCR-유효성검사.md#identi_card_image5) | `POST /rest/identi_card_image/5` | 기본 단가 60P · 건당 |
| [성명/주민등록번호 실명확인 API](03-2-진위확인-OCR-유효성검사.md#name_rrn_auth) | `POST /rest/name_rrn_auth` | 기본 단가 60P · 건당 |
| [개인정보 마스킹(주민등록번호) API](03-2-진위확인-OCR-유효성검사.md#hide_rrn) | `POST /rest/hide_rrn` | 기본 단가 20P · 건당 |
| [외국인등록증 개인정보 마스킹 API](03-2-진위확인-OCR-유효성검사.md#identity_document_residence_card) | `POST /rest/identity_document_residence_card` | 기본 단가 30P · 건당 |
| [여권 개인정보 마스킹 API](03-2-진위확인-OCR-유효성검사.md#identity_document_passport) | `POST /rest/identity_document_passport` | 기본 단가 30P · 건당 |
| [주민등록증 개인정보 마스킹 API](03-2-진위확인-OCR-유효성검사.md#identity_document_id_card) | `POST /rest/identity_document_id_card` | 기본 단가 30P · 건당 |
| [운전면허증 개인정보 마스킹 API](03-2-진위확인-OCR-유효성검사.md#identity_document_driver_license) | `POST /rest/identity_document_driver_license` | 기본 단가 30P · 건당 |
| [이미지 텍스트 추출(OCR) API](03-2-진위확인-OCR-유효성검사.md#ocr) | `POST /rest/ocr` | 기본 단가 12P · 건당 |
| [사업자 서류 판독(OCR) API](03-2-진위확인-OCR-유효성검사.md#business_doc_ocr) | `POST /rest/business_doc_ocr` | 기본 단가 20P · 건당 |
| [결제카드 판독(OCR) API](03-2-진위확인-OCR-유효성검사.md#payment_card_ocr) | `POST /rest/payment_card_ocr` | 기본 단가 15P · 건당 |
| [주민등록증 텍스트 추출(OCR) API](03-2-진위확인-OCR-유효성검사.md#ocr_identi1) | `POST /rest/ocr_identi1` | 기본 단가 12P · 건당 |
| [운전면허증 텍스트 추출(OCR) API](03-2-진위확인-OCR-유효성검사.md#ocr_identi2) | `POST /rest/ocr_identi2` | 기본 단가 12P · 건당 |
| [여권 텍스트 추출(OCR) API](03-2-진위확인-OCR-유효성검사.md#ocr_identi3) | `POST /rest/ocr_identi3` | 기본 단가 12P · 건당 |
| [주민등록등본 텍스트 추출(OCR) API](03-2-진위확인-OCR-유효성검사.md#ocr_identi4) | `POST /rest/ocr_identi4` | 기본 단가 12P · 건당 |
| [외국인등록증 텍스트 추출(OCR) API](03-2-진위확인-OCR-유효성검사.md#ocr_identi5) | `POST /rest/ocr_identi5` | 기본 단가 12P · 건당 |
| [이미지 얼굴 인식 API](03-2-진위확인-OCR-유효성검사.md#face_detection) | `POST /rest/face_detection` | 기본 단가 3P · 건당 |
| [eKYC 본인확인 API](03-2-진위확인-OCR-유효성검사.md#kyc_verify) | `POST /rest/kyc_session`<br>`POST /rest/kyc_verify` | 기본 단가 200P · 건당(판정이 진행된 요청만) |
| [얼굴 유사도 비교 API](03-2-진위확인-OCR-유효성검사.md#face_similarity) | `POST /rest/face_similarity` | 기본 단가 10P · 건당 |
| [이메일 유효성 검사 API](03-2-진위확인-OCR-유효성검사.md#check_email_valid) | `POST /rest/check_email_valid` | 기본 단가 10P · 건당 |
| [전화번호 유효성 검사 API](03-2-진위확인-OCR-유효성검사.md#check_phone_valid) | `POST /rest/check_phone_valid` | 기본 단가 40P · 건당 |
| [스팸/광고/범죄 전화번호 조회 API](03-2-진위확인-OCR-유효성검사.md#check_spam_number) | `POST /rest/check_spam_number` | 기본 단가 20P · 건당 |
| [이메일 위험도 일괄 검사 API](03-2-진위확인-OCR-유효성검사.md#email_risk_batch) | `POST /rest/email_risk_batch` | 기본 단가 20P · 건당 |

### [03-3-금융-사업자-기업-입찰-커머스](03-3-금융-사업자-기업-입찰-커머스.md) — 금융·사업자·기업공시·입찰·커머스 (21개)

| 상품 | 엔드포인트 | 요금(공개 화면 표기) |
|---|---|---|
| [1원 인증 API](03-3-금융-사업자-기업-입찰-커머스.md#transfer_1won) | `POST /rest/transfer_1won` | 기본 단가 60P · 건당 |
| [암호화폐 통합 시세·김치프리미엄 API](03-3-금융-사업자-기업-입찰-커머스.md#crypto_market) | `POST /rest/crypto_market` | 기본 단가 30P · 건당 |
| [환율 조회(월평균·연평균·일별) API](03-3-금융-사업자-기업-입찰-커머스.md#exchange_rate) | `POST /rest/exchange_rate` | 기본 단가 5P · 건당 |
| [대출금리 조회 API](03-3-금융-사업자-기업-입찰-커머스.md#loan_interest_rate) | `POST /rest/loan_interest_rate` | 기본 단가 5P · 건당 |
| [국제금리 조회 API](03-3-금융-사업자-기업-입찰-커머스.md#intl_interest_rate) | `POST /rest/intl_interest_rate` | 기본 단가 5P · 건당 |
| [계좌 예금주 실명 조회 API](03-3-금융-사업자-기업-입찰-커머스.md#account_realname) | `POST /rest/account_realname` | 기본 단가 60P · 건당 |
| [은행코드 조회 API](03-3-금융-사업자-기업-입찰-커머스.md#bank_code) | `POST /rest/bank_code` | 서비스별 요금 조건 확인 |
| [사업자 정보 조회 API](03-3-금융-사업자-기업-입찰-커머스.md#biz_detail) | `POST /rest/biz_detail` | 기본 단가 60P · 건당 |
| [사업자 통합 검색 API](03-3-금융-사업자-기업-입찰-커머스.md#biz_search) | `POST /rest/biz_search` | 기본 단가 20P · 건당 |
| [벤처기업 정보조회 API](03-3-금융-사업자-기업-입찰-커머스.md#venture_biz_info) | `POST /rest/venture_biz_info` | 기본 단가 40P · 건당 |
| [통신판매업 신고 조회 API](03-3-금융-사업자-기업-입찰-커머스.md#ecommerce_registration) | `POST /rest/ecommerce_registration` | 기본 단가 10P · 건당 |
| [공시 이벤트 분석 API](03-3-금융-사업자-기업-입찰-커머스.md#dart_disclosure) | `POST /rest/dart_disclosure` | 기본 단가 50P · 건당 |
| [기업 스냅샷 API](03-3-금융-사업자-기업-입찰-커머스.md#dart_company) | `POST /rest/dart_company` | 기본 단가 30P · 건당 |
| [재무 건전성 분석 API](03-3-금융-사업자-기업-입찰-커머스.md#dart_financials) | `POST /rest/dart_financials` | 기본 단가 50P · 건당 |
| [기업 재무정보 API](03-3-금융-사업자-기업-입찰-커머스.md#corp_finance) | `POST /rest/corp_finance` | 기본 단가 50P · 건당 |
| [입찰 기회 분석 API](03-3-금융-사업자-기업-입찰-커머스.md#bid_notice) | `POST /rest/bid_notice` | 기본 단가 50P · 건당 |
| [낙찰 경쟁 분석 API](03-3-금융-사업자-기업-입찰-커머스.md#bid_award) | `POST /rest/bid_award` | 기본 단가 50P · 건당 |
| [부정당제재 업체 조회 API](03-3-금융-사업자-기업-입찰-커머스.md#debarred_company) | `POST /rest/debarred_company` | 기본 단가 5P · 건당 |
| [앱 리뷰 조회 API](03-3-금융-사업자-기업-입찰-커머스.md#app_reviews) | `POST /rest/app_reviews` | 기본 단가 30P · 건당 |
| [아마존 상품 정보 조회 API](03-3-금융-사업자-기업-입찰-커머스.md#amazon_product) | `POST /rest/amazon_product` | 기본 단가 20P · 건당 |
| [쿠팡 상품 조회 API](03-3-금융-사업자-기업-입찰-커머스.md#coupang_product) | `POST /rest/coupang_product` | 기본 단가 30P · 건당 |

### [03-4-부동산-정보조회-공간정보](03-4-부동산-정보조회-공간정보.md) — 부동산·정보 조회·공간정보 (34개)

| 상품 | 엔드포인트 | 요금(공개 화면 표기) |
|---|---|---|
| [매매 시장 분석 API](03-4-부동산-정보조회-공간정보.md#rtms_trade) | `POST /rest/rtms_trade` | 기본 단가 50P · 건당 |
| [전월세 시장 분석 API](03-4-부동산-정보조회-공간정보.md#rtms_rent) | `POST /rest/rtms_rent` | 기본 단가 50P · 건당 |
| [토지 종합 분석 API](03-4-부동산-정보조회-공간정보.md#land_info) | `POST /rest/land_info` | 기본 단가 50P · 건당 |
| [건축물대장 조회 API](03-4-부동산-정보조회-공간정보.md#bldrgst) | `POST /rest/bldrgst` | 기본 단가 30P · 건당 |
| [등기·증명서 발급확인 API](03-4-부동산-정보조회-공간정보.md#registry_doc_verify) | `POST /rest/registry_doc_verify` | 기본 단가 60P · 건당 |
| [국세 증명서 원본 확인 API](03-4-부동산-정보조회-공간정보.md#tax_cert_verify) | `POST /rest/tax_cert_verify` | 기본 단가 40P · 건당 |
| [상가·오피스텔 기준시가 API](03-4-부동산-정보조회-공간정보.md#std_price_commercial) | `POST /rest/std_price_commercial` | 기본 단가 50P · 건당 |
| [법원 경매 사건 조회 API](03-4-부동산-정보조회-공간정보.md#court_auction) | `POST /rest/court_auction` | 기본 단가 60P · 건당 |
| [부동산 등기 검색 API](03-4-부동산-정보조회-공간정보.md#registry_realestate_search) | `POST /rest/registry_realestate_search` | 기본 단가 40P · 건당 |
| [법인 등기 검색 API](03-4-부동산-정보조회-공간정보.md#registry_corporate_search) | `POST /rest/registry_corporate_search` | 기본 단가 40P · 건당 |
| [부동산 등기 열람·발급 API](03-4-부동산-정보조회-공간정보.md#registry_realestate_jobs) | `POST /rest/registry_realestate_jobs`<br>`POST /rest/registry_jobs/:job_id/download` | 열람 1,300P · 발급 1,700P · 재다운로드 30P |
| [법인 등기 열람·발급 API](03-4-부동산-정보조회-공간정보.md#registry_corporate_jobs) | `POST /rest/registry_corporate_jobs`<br>`POST /rest/registry_jobs/:job_id/download` | 열람 1,300P · 발급 1,700P · 재다운로드 30P |
| [등기 변동 모니터링 API](03-4-부동산-정보조회-공간정보.md#iros_monitor) | `POST /rest/iros_monitor`<br>`POST /rest/iros_monitor/status`<br>`POST /rest/iros_monitor/changed` 외 2개 | 등록 50P, 매일 확인 60P, 상태·변동 조회 무료 |
| [부동산종합보고서 API](03-4-부동산-정보조회-공간정보.md#kras_report) | `POST /rest/kras_report_jobs`<br>`POST /rest/kras_report_jobs/status`<br>`POST /rest/kras_report_jobs/pdf` | 건당 100P, 실패·만료 시 전액 환불 |
| [부동산 실거래가 조회 API](03-4-부동산-정보조회-공간정보.md#land_rt_price) | `POST /rest/land_rt_price` | 기본 단가 50P · 건당 |
| [개인통관고유부호 인증 요청 API](03-4-부동산-정보조회-공간정보.md#req_pccc) | `POST /rest/req_pccc` | 기본 단가 30P · 건당 |
| [개인통관고유부호 조회 API](03-4-부동산-정보조회-공간정보.md#get_pccc) | `POST /rest/get_pccc` | 기본 단가 30P · 건당 |
| [공휴일 조회 API](03-4-부동산-정보조회-공간정보.md#holiday_info) | `POST /rest/holiday_info` | 기본 단가 3P · 건당 |
| [도로명주소 조회 API](03-4-부동산-정보조회-공간정보.md#search_juso) | `POST /rest/search_juso` | 기본 단가 2P · 건당 |
| [주소 표준화·코드 변환 API](03-4-부동산-정보조회-공간정보.md#geo_standardize) | `POST /rest/geo_standardize` | 기본 단가 30P · 건당 |
| [대량 주소 좌표 변환 API](03-4-부동산-정보조회-공간정보.md#geo_batch_geocode) | `POST /rest/geo_batch_geocode` | 기본 단가 40P · 건당 |
| [좌표→주소·행정구역 API](03-4-부동산-정보조회-공간정보.md#geo_reverse) | `POST /rest/geo_reverse` | 기본 단가 20P · 건당 |
| [주소 검색·정규화 API](03-4-부동산-정보조회-공간정보.md#geo_address_search) | `POST /rest/geo_address_search` | 기본 단가 20P · 건당 |
| [장소 검색·거리 정렬 API](03-4-부동산-정보조회-공간정보.md#geo_place_search) | `POST /rest/geo_place_search` | 기본 단가 20P · 건당 |
| [행정구역 코드 조회 API](03-4-부동산-정보조회-공간정보.md#geo_admin_code) | `POST /rest/geo_admin_code` | 기본 단가 20P · 건당 |
| [주소 동일성 판정 API](03-4-부동산-정보조회-공간정보.md#geo_compare_address) | `POST /rest/geo_compare_address` | 기본 단가 10P · 건당 |
| [좌표 거리·면적 측량 API](03-4-부동산-정보조회-공간정보.md#geo_measure) | `POST /rest/geo_measure` | 기본 단가 10P · 건당 |
| [GeoJSON 면적·포함 분석 API](03-4-부동산-정보조회-공간정보.md#geo_geojson_analyze) | `POST /rest/geo_geojson_analyze` | 기본 단가 10P · 건당 |
| [주소 품질 진단 API](03-4-부동산-정보조회-공간정보.md#geo_address_quality) | `POST /rest/geo_address_quality` | 기본 단가 30P · 건당 |
| [주소 자동완성 API](03-4-부동산-정보조회-공간정보.md#geo_address_autocomplete) | `POST /rest/geo_address_autocomplete` | 기본 단가 10P · 건당 |
| [행정구역 경계·면적 분석 API](03-4-부동산-정보조회-공간정보.md#geo_district_boundary) | `POST /rest/geo_district_boundary` | 기본 단가 20P · 건당 |
| [주변 생활시설 분석 API](03-4-부동산-정보조회-공간정보.md#geo_neighborhood) | `POST /rest/geo_neighborhood` | 기본 단가 40P · 건당 |
| [입지 종합 점수 API](03-4-부동산-정보조회-공간정보.md#geo_site_score) | `POST /rest/geo_site_score` | 기본 단가 50P · 건당 |
| [주소록 중복·권역 정비 API](03-4-부동산-정보조회-공간정보.md#geo_address_cleanup) | `POST /rest/geo_address_cleanup` | 기본 단가 40P · 건당 |

### [03-5-자동차-배송-도메인-사이트-구글-SNS](03-5-자동차-배송-도메인-사이트-구글-SNS.md) — 자동차·배송·도메인/IP·사이트 정보·구글 검색·SNS (44개)

| 상품 | 엔드포인트 | 요금(공개 화면 표기) |
|---|---|---|
| [차량 침수차 여부 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#get_car_flooding) | `POST /rest/get_car_flooding` | 기본 단가 20P · 건당 |
| [차종별 차량정보 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#vehicle_model_info) | `POST /rest/vehicle_model_info` | 기본 단가 20P · 건당 |
| [차량목록 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#vehicle_catalog) | `POST /rest/vehicle_catalog` | 서비스별 요금 조건 확인 |
| [배출가스 인증정보 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#vehicle_emission) | `POST /rest/vehicle_emission` | 기본 단가 20P · 건당 |
| [차량 부품정보 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#vehicle_parts) | `POST /rest/vehicle_parts` | 기본 단가 40P · 건당 |
| [차량 부품 품번 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#vehicle_part) | `POST /rest/vehicle_part` | 기본 단가 40P · 건당 |
| [차량 폐차사고처리 여부 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#get_car_scrap) | `POST /rest/get_car_scrap` | 기본 단가 20P · 건당 |
| [자동차 리콜 여부 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#vehicle_recall) | `POST /rest/vehicle_recall` | 기본 단가 60P · 건당 |
| [하이패스 미납 여부 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#hipass_unpaid) | `POST /rest/hipass_unpaid` | 기본 단가 60P · 건당 |
| [자동차세 계산 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#vehicle_tax_calc) | `POST /rest/vehicle_tax_calc` | 기본 단가 20P · 건당 |
| [택배 배송조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#parcel_tracking) | `POST /rest/parcel_tracking`<br>`POST /rest/parcel_tracking_auto`<br>`POST /rest/parcel_tracking_carriers` | 기본 단가 10P · 건당 |
| [도메인으로 IP 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#nslookup) | `POST /rest/nslookup` | 기본 단가 1P · 건당 |
| [IP로 도메인 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#reverse_ip) | `POST /rest/reverse_ip` | 기본 단가 100P · 건당 |
| [도메인/IP 위치 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#location) | `POST /rest/location` | 기본 단가 30P · 건당 |
| [IP 변경 이력 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#ip_history) | `POST /rest/ip_history` | 기본 단가 100P · 건당 |
| [WHOIS 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#whois) | `POST /rest/whois` | 기본 단가 100P · 건당 |
| [URL HTML 추출 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#url_html) | `POST /rest/url_html` | 기본 단가 5P · 건당 |
| [URL 화면캡처 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#url_screenshot) | `POST /rest/url_screenshot` | 기본 단가 5P · 건당 |
| [URL을 Markdown·JSON으로 변환 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#url_to_markdown) | `POST /rest/url_to_markdown` | 기본 단가 15P · 건당 |
| [웹페이지 캡처+텍스트 좌표 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#web_capture_extract) | `POST /rest/web_capture_extract` | 기본 단가 20P · 건당 |
| [URL 유사도 비교 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#url_similarity) | `POST /rest/url_similarity` | 기본 단가 5P · 건당 |
| [구글 키워드 검색 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#google_search) | `POST /rest/google_search` | 기본 단가 7P · 건당 |
| [구글 이미지 검색(키워드로 검색) API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#google_image_search) | `POST /rest/google_image_search` | 기본 단가 40P · 건당 |
| [구글 뉴스 검색 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#google_news_search) | `POST /rest/google_news_search` | 기본 단가 7P · 건당 |
| [구글 쇼핑 검색 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#google_shopping_search) | `POST /rest/google_shopping_search` | 기본 단가 7P · 건당 |
| [구글 지도 장소 검색 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#google_maps_search) | `POST /rest/google_maps_search` | 기본 단가 15P · 건당 |
| [구글 검색 순위 확인 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#google_rank_check) | `POST /rest/google_rank_check` | 기본 단가 70P · 건당 |
| [구글 렌즈 검색(이미지로 검색) API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#google_lens_search) | `POST /rest/google_lens_search` | 기본 단가 60P · 건당 |
| [유튜브 계정 정보 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#crawl_youtube) | `POST /rest/crawl_youtube` | 기본 단가 40P · 건당 |
| [유튜브 검색 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#youtube_search) | `POST /rest/youtube_search` | 기본 단가 20P · 건당 |
| [유튜브 재생목록 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#youtube_playlist) | `POST /rest/youtube_playlist` | 기본 단가 20P · 건당 |
| [유튜브 채널 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#youtube_channel) | `POST /rest/youtube_channel` | 기본 단가 20P · 건당 |
| [유튜브 해시태그 영상 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#youtube_hashtag) | `POST /rest/youtube_hashtag` | 기본 단가 20P · 건당 |
| [유튜브 댓글 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#youtube_comments) | `POST /rest/youtube_comments` | 기본 단가 30P · 건당 |
| [유튜브 영상 정보 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#youtube_metadata) | `POST /rest/youtube_metadata` | 기본 단가 20P · 건당 |
| [유튜브 썸네일 다운로드 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#youtube_thumbnail) | `POST /rest/youtube_thumbnail` | 기본 단가 20P · 건당 |
| [유튜브 자막 목록 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#youtube_subtitle_list) | `POST /rest/youtube_subtitle_list` | 기본 단가 20P · 건당 |
| [유튜브 자막 다운로드 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#youtube_subtitle) | `POST /rest/youtube_subtitle` | 기본 단가 30P · 건당 |
| [인스타그램 프로필 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#instagram_profile) | `POST /rest/instagram_profile` | 기본 단가 20P · 건당 |
| [인스타그램 게시물·릴스 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#instagram_post) | `POST /rest/instagram_post` | 기본 단가 10P · 건당 |
| [X 프로필 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#x_profile) | `POST /rest/x_profile` | 기본 단가 20P · 건당 |
| [X 게시물 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#x_post) | `POST /rest/x_post` | 기본 단가 10P · 건당 |
| [링크드인 회사 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#linkedin_company) | `POST /rest/linkedin_company` | 기본 단가 30P · 건당 |
| [링크드인 채용공고 조회 API](03-5-자동차-배송-도메인-사이트-구글-SNS.md#linkedin_job) | `POST /rest/linkedin_job` | 기본 단가 30P · 건당 |

### [03-6-AI-LLM-이미지-영상-TTS](03-6-AI-LLM-이미지-영상-TTS.md) — AI·LLM·이미지·영상·TTS (18개)

| 상품 | 엔드포인트 | 요금(공개 화면 표기) |
|---|---|---|
| [LLM(대규모 언어 모델) 서비스 API](03-6-AI-LLM-이미지-영상-TTS.md#llm) | `POST /rest/llm/chat`<br>`POST /rest/llm/models` | 서비스별 요금 조건 확인 |
| [LLM 모델 카탈로그·가격·컨텍스트](03-6-AI-LLM-이미지-영상-TTS.md#llm_models) | `POST /rest/llm/models` | 서비스별 요금 조건 확인 |
| [LLM 채팅 API 레퍼런스](03-6-AI-LLM-이미지-영상-TTS.md#llm_chat) | `POST /rest/llm/chat` | 모델별 가격표 참고 · 요청당 기본 5P |
| [LLM 단발 호출 가이드](03-6-AI-LLM-이미지-영상-TTS.md#llm_single) | `POST /rest/llm/chat` | 모델별 가격표 참고 · 요청당 기본 5P |
| [LLM 멀티챗 가이드](03-6-AI-LLM-이미지-영상-TTS.md#llm_multichat) | `POST /rest/llm/chat` | 모델별 가격표 참고 · 요청당 기본 5P |
| [LLM 챗봇 구축 가이드](03-6-AI-LLM-이미지-영상-TTS.md#llm_build_chatbot) | `POST /rest/llm/chat` | 모델별 가격표 참고 · 요청당 기본 5P |
| [AI 에이전트(비서) 구축 가이드](03-6-AI-LLM-이미지-영상-TTS.md#llm_build_agent) | `POST /rest/llm/chat` | 모델별 가격표 참고 · 요청당 기본 5P |
| [DeepSeek Flash·Pro 대화 API](03-6-AI-LLM-이미지-영상-TTS.md#llm_deepseek) | `POST /rest/llm/chat` | 모델별 가격표 참고 · 요청당 기본 5P |
| [LLM 대화 세션 관리 API](03-6-AI-LLM-이미지-영상-TTS.md#llm_sessions) | `POST /rest/llm/sessions/create`<br>`POST /rest/llm/sessions/list`<br>`POST /rest/llm/sessions/get` 외 2개 | 서비스별 요금 조건 확인 |
| [텍스트 요약 AI API](03-6-AI-LLM-이미지-영상-TTS.md#text_summary) | `POST /rest/llm/text_summary` | 기본 단가 100P · 건당 |
| [텍스트 다듬기 AI API](03-6-AI-LLM-이미지-영상-TTS.md#text_polish) | `POST /rest/llm/text_polish` | 기본 단가 100P · 건당 |
| [한글 표기 정규화 AI API](03-6-AI-LLM-이미지-영상-TTS.md#text_pronunciation) | `POST /rest/llm/text_pronunciation` | 100자까지 20P · 이후 100자당 10P |
| [에이픽 이미지 AI API](03-6-AI-LLM-이미지-영상-TTS.md#ai_image_generation) | `POST /rest/image-generation/generate`<br>`POST /rest/image-generation/edit`<br>`POST /rest/image-generation/jobs/generate` 외 4개 | 기본 단가 40P · 성공 이미지 수 |
| [Seedance 영상 생성 AI API](03-6-AI-LLM-이미지-영상-TTS.md#seedancejobs) | `POST /rest/seedance/jobs`<br>`GET /rest/seedance/jobs/:job_id`<br>`GET /rest/seedance/jobs/:job_id/result` | 초당 480p 560P·720p 1,250P·1080p 2,810P |
| [Veo 영상 생성 AI API](03-6-AI-LLM-이미지-영상-TTS.md#veojobs) | `POST /rest/veo/jobs`<br>`GET /rest/veo/jobs/:job_id`<br>`GET /rest/veo/jobs/:job_id/result` | 초당 standard 900P·fast 360P |
| [Gemini Omni 영상 생성 AI API](03-6-AI-LLM-이미지-영상-TTS.md#geminijobs) | `POST /rest/gemini/jobs`<br>`GET /rest/gemini/jobs/:job_id`<br>`GET /rest/gemini/jobs/:job_id/result` | 초당 570P (예: 5초 2,850P) |
| [Kling 영상 생성 AI API](03-6-AI-LLM-이미지-영상-TTS.md#klingjobs) | `POST /rest/kling/jobs`<br>`GET /rest/kling/jobs/:job_id`<br>`GET /rest/kling/jobs/:job_id/result` | 초당 std 410P·pro 550P |
| [한국어 AI 내레이션 TTS API](03-6-AI-LLM-이미지-영상-TTS.md#tts) | `POST /rest/tts/jobs`<br>`POST /rest/tts/gemini/jobs`<br>`POST /rest/tts/openai/jobs` 외 8개 | 사용량 기준(작업당 기본요금 5P) + 정규화 스킬 요금 |

### [03-7-파일변환-추출-워터마크-문서](03-7-파일변환-추출-워터마크-문서.md) — 파일 변환·파일 추출·워터마크·문서 자동작성 (47개)

| 상품 | 엔드포인트 | 요금(공개 화면 표기) |
|---|---|---|
| [오디오 텍스트 변환(STT) API](03-7-파일변환-추출-워터마크-문서.md#stt) | `POST /rest/stt` | 기본 단가 50P · 30초당 |
| [음성 변조 API](03-7-파일변환-추출-워터마크-문서.md#voice_change) | `POST /rest/voice_change` | 기본 단가 10P · 60초당 |
| [얼굴 모자이크 처리 API](03-7-파일변환-추출-워터마크-문서.md#face_blur) | `POST /rest/face_blur` | 기본 단가 20P · 건당 |
| [PDF 파일 DOCX 변환 API](03-7-파일변환-추출-워터마크-문서.md#pdf_to_docx) | `POST /rest/pdf_to_docx` | 기본 단가 30P · 건당 |
| [PDF 파일 이미지 변환 API](03-7-파일변환-추출-워터마크-문서.md#pdf_to_image) | `POST /rest/pdf_to_image` | 기본 단가 2P · 페이지당 |
| [PDF 파일 합치기 API](03-7-파일변환-추출-워터마크-문서.md#pdf_merge) | `POST /rest/pdf_merge` | 기본 단가 2P · 페이지당 |
| [HTML PDF 변환 API](03-7-파일변환-추출-워터마크-문서.md#html_to_pdf) | `POST /rest/html_to_pdf` | 기본 단가 30P · 건당 |
| [DOCX 파일을 PDF 파일로 변환 API](03-7-파일변환-추출-워터마크-문서.md#docx_to_pdf) | `POST /rest/docx_to_pdf` | 기본 단가 80P · 건당 |
| [JSON 데이터 EXCEL 파일 변환 API](03-7-파일변환-추출-워터마크-문서.md#json_to_excel) | `POST /rest/json_to_excel` | 기본 단가 1P · 셀당 |
| [base64 이미지 변환 API](03-7-파일변환-추출-워터마크-문서.md#base64_to_image) | `POST /rest/base64_to_image` | 기본 단가 2P · 건당 |
| [선정적인 컨텐츠(NSFW) 탐지 API](03-7-파일변환-추출-워터마크-문서.md#nsfw_detection) | `POST /rest/nsfw_detection` | 기본 단가 10P · 건당 |
| [이미지 유사도 비교 API](03-7-파일변환-추출-워터마크-문서.md#image_similarity) | `POST /rest/image_similarity` | 기본 단가 10P · 비교대상 이미지 건당 |
| [동영상 MP3 추출 API](03-7-파일변환-추출-워터마크-문서.md#video_to_mp3) | `POST /rest/video_to_mp3` | 기본 단가 30P · 30초당 |
| [동영상 미리보기 이미지 추출 API](03-7-파일변환-추출-워터마크-문서.md#extract_video_thumbnail) | `POST /rest/extract_video_thumbnail` | 기본 단가 10P · 60초당 |
| [워드클라우드 생성 API](03-7-파일변환-추출-워터마크-문서.md#word_cloud) | `POST /rest/word_cloud` | 기본 단가 10P · 건당 |
| [비가시성 워터마크 삽입 API](03-7-파일변환-추출-워터마크-문서.md#set_watermark) | `POST /rest/set_watermark` | 기본 단가 10P · 건당 |
| [비가시성 워터마크 조회 API](03-7-파일변환-추출-워터마크-문서.md#get_watermark) | `POST /rest/get_watermark` | 기본 단가 10P · 건당 |
| [PDF 워터마크 삽입 API](03-7-파일변환-추출-워터마크-문서.md#draw_watermark_pdf) | `POST /rest/draw_watermark_pdf` | 기본 단가 10P · 건당 |
| [Image 워터마크 삽입 API](03-7-파일변환-추출-워터마크-문서.md#draw_watermark_image) | `POST /rest/draw_watermark_image` | 기본 단가 10P · 건당 |
| [서식 자동작성 API](03-7-파일변환-추출-워터마크-문서.md#form_document) | `POST /rest/form_document`<br>`POST /rest/form_document_batch`<br>`POST /rest/form/hr_written_explanation` 외 4개 | PDF·DOCX·HWPX·RTF 100P / 값·미리보기 포맷 30P |
| [서식 AI 채우기 API](03-7-파일변환-추출-워터마크-문서.md#form_ai_fill) | `POST /rest/form_ai_fill` | 요청당 20P |
| [문서 만들기 API](03-7-파일변환-추출-워터마크-문서.md#document_create) | `POST /rest/document_create` | 무료 |
| [내 문서 목록 API](03-7-파일변환-추출-워터마크-문서.md#document_list) | `POST /rest/document_list` | 무료 |
| [내 문서 열기 API](03-7-파일변환-추출-워터마크-문서.md#document_get) | `POST /rest/document_get` | 무료 |
| [문서 수정 API](03-7-파일변환-추출-워터마크-문서.md#document_update) | `POST /rest/document_update` | 무료 |
| [문서 삭제 API](03-7-파일변환-추출-워터마크-문서.md#document_delete) | `POST /rest/document_delete` | 무료 |
| [AI 문서 작성 API](03-7-파일변환-추출-워터마크-문서.md#document_ai_write) | `POST /rest/document_ai_write` | 20P |
| [문서 다운로드 견적 API](03-7-파일변환-추출-워터마크-문서.md#document_quote) | `POST /rest/document_quote` | 무료 |
| [문서 DOCX 다운로드 API](03-7-파일변환-추출-워터마크-문서.md#document_download) | `POST /rest/document_download` | 최초 100P · 같은 내용 재다운로드 무료 |
| [문서 AI 이용 기준 API](03-7-파일변환-추출-워터마크-문서.md#document_quota) | `POST /rest/document_quota` | 무료 |
| [서식·판본 불러오기 API](03-7-파일변환-추출-워터마크-문서.md#document_template) | `POST /rest/document_template` | 무료 |
| [핵심 문서 작성 기준 API](03-7-파일변환-추출-워터마크-문서.md#document_templates) | `POST /rest/document_templates` | 무료 |
| [문서 작성 보조 API](03-7-파일변환-추출-워터마크-문서.md#document_assist) | `POST /rest/document_assist` | 20P |
| [문서 검토 API](03-7-파일변환-추출-워터마크-문서.md#document_review) | `POST /rest/document_review` | 20P |
| [문서 첨부 목록 API](03-7-파일변환-추출-워터마크-문서.md#document_attachment_list) | `POST /rest/document_attachment_list` | 무료 |
| [문서 첨부 추가 API](03-7-파일변환-추출-워터마크-문서.md#document_attachment_add) | `POST /rest/document_attachment_add` | 무료 |
| [문서 첨부 삭제 API](03-7-파일변환-추출-워터마크-문서.md#document_attachment_remove) | `POST /rest/document_attachment_remove` | 무료 |
| [문서·첨부 ZIP 다운로드 API](03-7-파일변환-추출-워터마크-문서.md#document_download_bundle) | `POST /rest/document_download_bundle` | 최초 100P · 같은 내용 재다운로드 무료 |
| [문서 PDF 다운로드 API](03-7-파일변환-추출-워터마크-문서.md#document_download_pdf) | `POST /rest/document_download_pdf` | 최초 100P · 같은 내용 재다운로드 무료 |
| [문서 작성 단계 견적 API](03-7-파일변환-추출-워터마크-문서.md#document_workflow_quote) | `POST /rest/document_workflow_quote` | 무료 |
| [대화 문서 작성 시작 API](03-7-파일변환-추출-워터마크-문서.md#document_workflow_start) | `POST /rest/document_workflow_start` | 견적 승인 후 작성 20P · 첨부 대조 파일당 20P |
| [문서 작성 상태 API](03-7-파일변환-추출-워터마크-문서.md#document_workflow_get) | `POST /rest/document_workflow_get` | 무료 |
| [문서 작성 추가 답변 API](03-7-파일변환-추출-워터마크-문서.md#document_workflow_answer) | `POST /rest/document_workflow_answer` | 견적 승인 후 작성 20P |
| [문서 초안 저장 API](03-7-파일변환-추출-워터마크-문서.md#document_workflow_apply) | `POST /rest/document_workflow_apply` | 무료 |
| [문서 작성 취소 API](03-7-파일변환-추출-워터마크-문서.md#document_workflow_cancel) | `POST /rest/document_workflow_cancel` | 무료 |
| [문서 자료·규칙 검증 API](03-7-파일변환-추출-워터마크-문서.md#document_verify) | `POST /rest/document_verify` | 무료 |
| [문서 완성본 확정 API](03-7-파일변환-추출-워터마크-문서.md#document_finalize) | `POST /rest/document_finalize` | 무료 |

### [03-8-간편인증-자료조회-1](03-8-간편인증-자료조회-1.md) — 간편인증 통합조회(1/5) (22개)

| 상품 | 엔드포인트 | 요금(공개 화면 표기) |
|---|---|---|
| [재직·보험료 확인 API](03-8-간편인증-자료조회-1.md#data_employment) | `POST /rest/req_employment`<br>`POST /rest/get_employment` | 기본 단가 · 인증 20P / 결과 120P |
| [금융소득(이자·배당) 조회 API](03-8-간편인증-자료조회-1.md#data_personal_income) | `POST /rest/req_personal_income`<br>`POST /rest/get_personal_income` | 기본 단가 · 인증 20P / 결과 60P |
| [현금영수증 소득공제 내역 API](03-8-간편인증-자료조회-1.md#data_cash_receipt_deduction) | `POST /rest/req_cash_receipt_deduction`<br>`POST /rest/get_cash_receipt_deduction` | 기본 단가 · 인증 20P / 결과 60P |
| [현금영수증 발급 API](03-8-간편인증-자료조회-1.md#data_cash_receipt_issue) | `POST /rest/req_cash_receipt_issue`<br>`POST /rest/get_cash_receipt_issue` | 기본 단가 · 인증 20P / 결과 60P |
| [현금영수증 취소 API](03-8-간편인증-자료조회-1.md#data_cash_receipt_cancel) | `POST /rest/req_cash_receipt_cancel`<br>`POST /rest/get_cash_receipt_cancel` | 기본 단가 · 인증 20P / 결과 60P |
| [현금영수증 정정 API](03-8-간편인증-자료조회-1.md#data_cash_receipt_amend) | `POST /rest/req_cash_receipt_amend`<br>`POST /rest/get_cash_receipt_amend` | 기본 단가 · 인증 20P / 결과 60P |
| [현금영수증 발급내역 조회 API](03-8-간편인증-자료조회-1.md#data_cash_receipt_list) | `POST /rest/req_cash_receipt_list`<br>`POST /rest/get_cash_receipt_list` | 기본 단가 · 인증 20P / 결과 60P |
| [일용·간이·용역 소득내역 API](03-8-간편인증-자료조회-1.md#data_income_by_payer) | `POST /rest/req_income_by_payer`<br>`POST /rest/get_income_by_payer` | 기본 단가 · 인증 20P / 결과 60P |
| [소득자료 확인 API](03-8-간편인증-자료조회-1.md#data_income_data_check) | `POST /rest/req_income_data_check`<br>`POST /rest/get_income_data_check` | 기본 단가 · 인증 20P / 결과 60P |
| [국민연금 가입내역조회 API](03-8-간편인증-자료조회-1.md#data_nps_join_history) | `POST /rest/req_nps_join_history`<br>`POST /rest/get_nps_join_history` | 기본 단가 · 인증 20P / 결과 60P |
| [국민연금 소득공제용 납부확인서 API](03-8-간편인증-자료조회-1.md#data_nps_deduction_cert) | `POST /rest/req_nps_deduction_cert`<br>`POST /rest/get_nps_deduction_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [국민연금 경력 이력 조회 API](03-8-간편인증-자료조회-1.md#data_nps_career_history) | `POST /rest/req_nps_career_history`<br>`POST /rest/get_nps_career_history` | 기본 단가 · 인증 20P / 결과 60P |
| [국민연금 가입자 가입증명 발급 API](03-8-간편인증-자료조회-1.md#data_nps_join_cert) | `POST /rest/req_nps_join_cert`<br>`POST /rest/get_nps_join_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [국민연금 연금산정용 가입내역 확인서 발급 API](03-8-간편인증-자료조회-1.md#data_nps_career_cert) | `POST /rest/req_nps_career_cert`<br>`POST /rest/get_nps_career_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [국민연금 일시금 지급내역 발급 API](03-8-간편인증-자료조회-1.md#data_nps_lump_sum_cert) | `POST /rest/req_nps_lump_sum_cert`<br>`POST /rest/get_nps_lump_sum_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [국민연금 개인회생 신청용 확인서 발급 API](03-8-간편인증-자료조회-1.md#data_nps_rehabilitation_cert) | `POST /rest/req_nps_rehabilitation_cert`<br>`POST /rest/get_nps_rehabilitation_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [국민연금 연금소득 원천징수영수증 발급 API](03-8-간편인증-자료조회-1.md#data_nps_pension_tax_cert) | `POST /rest/req_nps_pension_tax_cert`<br>`POST /rest/get_nps_pension_tax_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [국민연금 수급증명서 재발급 API](03-8-간편인증-자료조회-1.md#data_nps_pension_payment_cert) | `POST /rest/req_nps_pension_payment_cert`<br>`POST /rest/get_nps_pension_payment_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [국민연금 가입자증명서 발급 API](03-8-간편인증-자료조회-1.md#data_nps_member_cert) | `POST /rest/req_nps_member_cert`<br>`POST /rest/get_nps_member_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [국민연금보험료 납부확인서 발급 API](03-8-간편인증-자료조회-1.md#data_nps_paid_cert) | `POST /rest/req_nps_paid_cert`<br>`POST /rest/get_nps_paid_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [국민연금보험료 미납증명 발급 API](03-8-간편인증-자료조회-1.md#data_nps_contribution_unpaid_cert) | `POST /rest/req_nps_contribution_unpaid_cert`<br>`POST /rest/get_nps_contribution_unpaid_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [국세 신고내역조회 API](03-8-간편인증-자료조회-1.md#data_tax_return_history) | `POST /rest/req_tax_return_history`<br>`POST /rest/get_tax_return_history` | 기본 단가 · 인증 20P / 결과 60P |

### [03-9-간편인증-자료조회-2](03-9-간편인증-자료조회-2.md) — 간편인증 통합조회(2/5) (27개)

| 상품 | 엔드포인트 | 요금(공개 화면 표기) |
|---|---|---|
| [국세 납부·환급·체납조회 API](03-9-간편인증-자료조회-2.md#data_tax_payment_history) | `POST /rest/req_tax_payment_history`<br>`POST /rest/get_tax_payment_history` | 기본 단가 · 인증 20P / 결과 240P |
| [지방세 납부·환급조회 API](03-9-간편인증-자료조회-2.md#data_local_tax_payment) | `POST /rest/req_local_tax_payment`<br>`POST /rest/get_local_tax_payment` | 기본 단가 · 인증 20P / 결과 240P |
| [운전면허 조회 API](03-9-간편인증-자료조회-2.md#data_driving_license) | `POST /rest/req_driving_license`<br>`POST /rest/get_driving_license` | 기본 단가 · 인증 20P / 결과 60P |
| [국가 건강검진 결과 조회 API](03-9-간편인증-자료조회-2.md#data_health_checkup) | `POST /rest/req_health_checkup`<br>`POST /rest/get_health_checkup` | 기본 단가 · 인증 20P / 결과 60P |
| [기납 과태료·범칙금 조회 API](03-9-간편인증-자료조회-2.md#data_police_penalty) | `POST /rest/req_police_penalty`<br>`POST /rest/get_police_penalty` | 기본 단가 · 인증 20P / 결과 60P |
| [주택담보대출 조회 API](03-9-간편인증-자료조회-2.md#data_mortgage_loan) | `POST /rest/req_mortgage_loan`<br>`POST /rest/get_mortgage_loan` | 기본 단가 · 인증 20P / 결과 60P |
| [주택자금대출 보증료 미환급금 조회 API](03-9-간편인증-자료조회-2.md#data_housing_refund_balance) | `POST /rest/req_housing_refund_balance`<br>`POST /rest/get_housing_refund_balance` | 기본 단가 · 인증 20P / 결과 60P |
| [주택연금 보증잔액 조회 API](03-9-간편인증-자료조회-2.md#data_housing_pension_balance) | `POST /rest/req_housing_pension_balance`<br>`POST /rest/get_housing_pension_balance` | 기본 단가 · 인증 20P / 결과 60P |
| [주택금융 대출진행단계 조회 API](03-9-간편인증-자료조회-2.md#data_housing_loan_stage) | `POST /rest/req_housing_loan_stage`<br>`POST /rest/get_housing_loan_stage` | 기본 단가 · 인증 20P / 결과 60P |
| [모기지론 신청결과 조회 API](03-9-간편인증-자료조회-2.md#data_mortgage_application) | `POST /rest/req_mortgage_application`<br>`POST /rest/get_mortgage_application` | 기본 단가 · 인증 20P / 결과 60P |
| [주정차 과태료 납부 대상 확인 API](03-9-간편인증-자료조회-2.md#data_parking_fine_target) | `POST /rest/req_parking_fine_target`<br>`POST /rest/get_parking_fine_target` | 기본 단가 · 인증 20P / 결과 60P |
| [자격 확인서 진위확인 API](03-9-간편인증-자료조회-2.md#data_confirm_verify) | `POST /rest/req_confirm_verify`<br>`POST /rest/get_confirm_verify` | 기본 단가 · 인증 20P / 결과 60P |
| [전기요금 납부내역 조회 API](03-9-간편인증-자료조회-2.md#data_power_bill) | `POST /rest/req_power_bill`<br>`POST /rest/get_power_bill` | 기본 단가 · 인증 20P / 결과 60P |
| [고용·산재보험 사업장 부과내역 조회 API](03-9-간편인증-자료조회-2.md#data_employment_insurance_burden) | `POST /rest/req_employment_insurance_burden`<br>`POST /rest/get_employment_insurance_burden` | 기본 단가 · 인증 20P / 결과 60P |
| [광주 상수도요금 전자고지 신청 결과 조회 API](03-9-간편인증-자료조회-2.md#data_gwangju_water_bill) | `POST /rest/req_gwangju_water_bill`<br>`POST /rest/get_gwangju_water_bill` | 기본 단가 · 인증 20P / 결과 60P |
| [국가기술자격증 진위확인 API](03-9-간편인증-자료조회-2.md#data_tech_cert_verify) | `POST /rest/req_tech_cert_verify`<br>`POST /rest/get_tech_cert_verify` | 기본 단가 · 인증 20P / 결과 60P |
| [사업장 4대 사회보험료 조회 API](03-9-간편인증-자료조회-2.md#data_social_insurance_workplace) | `POST /rest/req_social_insurance_workplace`<br>`POST /rest/get_social_insurance_workplace` | 기본 단가 · 인증 20P / 결과 60P |
| [건강·연금보험료 납부 현황 조회 API](03-9-간편인증-자료조회-2.md#data_nhis_premium_status) | `POST /rest/req_nhis_premium_status`<br>`POST /rest/get_nhis_premium_status` | 기본 단가 · 인증 20P / 결과 60P |
| [7년 무사고 조회 API](03-9-간편인증-자료조회-2.md#data_accident_free_7y) | `POST /rest/req_accident_free_7y`<br>`POST /rest/get_accident_free_7y` | 기본 단가 · 인증 20P / 결과 60P |
| [가맹점 매출내역 누계 조회 API](03-9-간편인증-자료조회-2.md#data_franchise_sales_total) | `POST /rest/req_franchise_sales_total`<br>`POST /rest/get_franchise_sales_total` | 기본 단가 · 인증 20P / 결과 60P |
| [사업자 매입내역 누계 조회 API](03-9-간편인증-자료조회-2.md#data_biz_purchase_total) | `POST /rest/req_biz_purchase_total`<br>`POST /rest/get_biz_purchase_total` | 기본 단가 · 인증 20P / 결과 60P |
| [소비자 사용내역 누계 조회 API](03-9-간편인증-자료조회-2.md#data_consumer_usage_total) | `POST /rest/req_consumer_usage_total`<br>`POST /rest/get_consumer_usage_total` | 기본 단가 · 인증 20P / 결과 60P |
| [중소기업사업주 기준보수이력 조회 API](03-9-간편인증-자료조회-2.md#data_standard_pay_history) | `POST /rest/req_standard_pay_history`<br>`POST /rest/get_standard_pay_history` | 기본 단가 · 인증 20P / 결과 60P |
| [여권 발급 상태 조회 API](03-9-간편인증-자료조회-2.md#data_passport_status) | `POST /rest/req_passport_status`<br>`POST /rest/get_passport_status` | 기본 단가 · 인증 20P / 결과 60P |
| [여권 발급 이력 조회 API](03-9-간편인증-자료조회-2.md#data_passport_history) | `POST /rest/req_passport_history`<br>`POST /rest/get_passport_history` | 기본 단가 · 인증 20P / 결과 60P |
| [병적증명서 발급 API](03-9-간편인증-자료조회-2.md#data_military_service_cert) | `POST /rest/req_military_service_cert`<br>`POST /rest/get_military_service_cert` | 기본 단가 · 인증 20P / 결과 80P |
| [자동차등록원부 조회 API](03-9-간편인증-자료조회-2.md#data_vehicle_register_doc) | `POST /rest/req_vehicle_register_doc`<br>`POST /rest/get_vehicle_register_doc` | 기본 단가 · 접수 20P / 결과 60P |

### [03-10-간편인증-자료조회-3](03-10-간편인증-자료조회-3.md) — 간편인증 통합조회(3/5) (18개)

| 상품 | 엔드포인트 | 요금(공개 화면 표기) |
|---|---|---|
| [운전경력증명서 발급 API](03-10-간편인증-자료조회-3.md#data_driver_career_cert) | `POST /rest/req_driver_career_cert`<br>`POST /rest/get_driver_career_cert` | 기본 단가 · 인증 20P / 결과 80P |
| [지방세 납세증명서 발급 API](03-10-간편인증-자료조회-3.md#data_local_tax_clearance_cert) | `POST /rest/req_local_tax_clearance_cert`<br>`POST /rest/get_local_tax_clearance_cert` | 기본 단가 · 인증 20P / 결과 80P |
| [건축물대장 등본 발급 API](03-10-간편인증-자료조회-3.md#data_building_register) | `POST /rest/req_building_register`<br>`POST /rest/get_building_register` | 기본 단가 · 접수 20P / 결과 80P |
| [건축물대장 초본 발급 API](03-10-간편인증-자료조회-3.md#data_building_register_cho) | `POST /rest/req_building_register_cho`<br>`POST /rest/get_building_register_cho` | 기본 단가 · 접수 20P / 결과 80P |
| [토지(임야)대장 등본 발급 API](03-10-간편인증-자료조회-3.md#data_land_register) | `POST /rest/req_land_register`<br>`POST /rest/get_land_register` | 기본 단가 · 접수 20P / 결과 80P |
| [국세 신고서 원본 PDF API](03-10-간편인증-자료조회-3.md#data_tax_return_pdf) | `POST /rest/req_tax_return_pdf`<br>`POST /rest/get_tax_return_pdf` | 기본 단가 · 인증 20P / 결과 80P |
| [소득금액증명 발급 API](03-10-간편인증-자료조회-3.md#data_income_amount_cert) | `POST /rest/req_income_amount_cert`<br>`POST /rest/get_income_amount_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [연금보험료등 소득세액 공제확인서 발급 API](03-10-간편인증-자료조회-3.md#data_pension_credit_cert) | `POST /rest/req_pension_credit_cert`<br>`POST /rest/get_pension_credit_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [사업자등록증명 발급 API](03-10-간편인증-자료조회-3.md#data_business_registration_cert) | `POST /rest/req_business_registration_cert`<br>`POST /rest/get_business_registration_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [부가가치세 과세표준증명 발급 API](03-10-간편인증-자료조회-3.md#data_vat_tax_base_cert) | `POST /rest/req_vat_tax_base_cert`<br>`POST /rest/get_vat_tax_base_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [표준재무제표증명 발급 API](03-10-간편인증-자료조회-3.md#data_financial_statement_cert) | `POST /rest/req_financial_statement_cert`<br>`POST /rest/get_financial_statement_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [납부내역증명(납세사실증명) 발급 API](03-10-간편인증-자료조회-3.md#data_fact_cert) | `POST /rest/req_fact_cert`<br>`POST /rest/get_fact_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [납세증명서 발급 API](03-10-간편인증-자료조회-3.md#data_tax_clearance_cert) | `POST /rest/req_tax_clearance_cert`<br>`POST /rest/get_tax_clearance_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [폐업사실증명 발급 API](03-10-간편인증-자료조회-3.md#data_closure_cert) | `POST /rest/req_closure_cert`<br>`POST /rest/get_closure_cert` | 기본 단가 · 인증 20P / 결과 60P |
| [주민등록표등본 발급 API](03-10-간편인증-자료조회-3.md#data_resident_registration) | `POST /rest/req_resident_registration`<br>`POST /rest/get_resident_registration` | 기본 단가 · 인증 20P / 결과 80P |
| [주민등록표초본 발급 API](03-10-간편인증-자료조회-3.md#data_resident_registration_cho) | `POST /rest/req_resident_registration_cho`<br>`POST /rest/get_resident_registration_cho` | 기본 단가 · 인증 20P / 결과 80P |
| [사업자 매출조회 API](03-10-간편인증-자료조회-3.md#data_business_sales) | `POST /rest/req_business_sales`<br>`POST /rest/get_business_sales` | 기본 단가 · 인증 20P / 결과 60P |
| [사업자 매입조회 API](03-10-간편인증-자료조회-3.md#data_business_purchase) | `POST /rest/req_business_purchase`<br>`POST /rest/get_business_purchase` | 기본 단가 · 인증 20P / 결과 60P |

### [03-11-간편인증-자료조회-4](03-11-간편인증-자료조회-4.md) — 간편인증 통합조회(4/5) (7개)

| 상품 | 엔드포인트 | 요금(공개 화면 표기) |
|---|---|---|
| [전자세금계산서 매출내역 조회 API](03-11-간편인증-자료조회-4.md#data_etax_sales_list) | `POST /rest/req_etax_issue`<br>`POST /rest/get_etax_issue`<br>`POST /rest/req_etax_amend` 외 2개 | 기본 단가 · 인증 20P / 결과 60P |
| [전자세금계산서 매입내역 조회 API](03-11-간편인증-자료조회-4.md#data_etax_purchase_list) | `POST /rest/req_etax_issue`<br>`POST /rest/get_etax_issue`<br>`POST /rest/req_etax_amend` 외 3개 | 기본 단가 · 인증 20P / 결과 60P |
| [전자세금계산서 매출 합계표 조회 API](03-11-간편인증-자료조회-4.md#data_etax_sales_summary) | `POST /rest/req_etax_issue`<br>`POST /rest/get_etax_issue`<br>`POST /rest/req_etax_amend` 외 3개 | 기본 단가 · 인증 20P / 결과 60P |
| [전자세금계산서 매입 합계표 조회 API](03-11-간편인증-자료조회-4.md#data_etax_purchase_summary) | `POST /rest/req_etax_issue`<br>`POST /rest/get_etax_issue`<br>`POST /rest/req_etax_amend` 외 3개 | 기본 단가 · 인증 20P / 결과 60P |
| [전자세금계산서 매입·매출 통계 조회 API](03-11-간편인증-자료조회-4.md#data_etax_stats) | `POST /rest/req_etax_issue`<br>`POST /rest/get_etax_issue`<br>`POST /rest/req_etax_amend` 외 3개 | 기본 단가 · 인증 20P / 결과 60P |
| [전자세금계산서 거래처 목록 조회 API](03-11-간편인증-자료조회-4.md#data_etax_client_list) | `POST /rest/req_etax_issue`<br>`POST /rest/get_etax_issue`<br>`POST /rest/req_etax_amend` 외 3개 | 기본 단가 · 인증 20P / 결과 60P |
| [전자세금계산서 내품목 목록 조회 API](03-11-간편인증-자료조회-4.md#data_etax_item_list) | `POST /rest/req_etax_issue`<br>`POST /rest/get_etax_issue`<br>`POST /rest/req_etax_amend` 외 3개 | 기본 단가 · 인증 20P / 결과 60P |

### [03-12-간편인증-자료조회-5](03-12-간편인증-자료조회-5.md) — 간편인증 통합조회(5/5) (14개)

| 상품 | 엔드포인트 | 요금(공개 화면 표기) |
|---|---|---|
| [전자세금계산서 발급 API](03-12-간편인증-자료조회-5.md#data_etax_issue) | `POST /rest/req_etax_issue`<br>`POST /rest/get_etax_issue`<br>`POST /rest/req_etax_amend` 외 1개 | 기본 단가 · 인증 20P / 결과 60P |
| [수정세금계산서 발급 API](03-12-간편인증-자료조회-5.md#data_etax_amend) | `POST /rest/req_etax_issue`<br>`POST /rest/get_etax_issue`<br>`POST /rest/req_etax_amend` 외 2개 | 기본 단가 · 인증 20P / 결과 60P |
| [전자세금계산서 전송 상태 조회 API](03-12-간편인증-자료조회-5.md#data_etax_status) | `POST /rest/req_etax_issue`<br>`POST /rest/get_etax_issue`<br>`POST /rest/req_etax_amend` 외 3개 | 기본 단가 · 인증 20P / 결과 60P |
| [차량 통합이력조회 API](03-12-간편인증-자료조회-5.md#data_vehicle_history) | `POST /rest/req_vehicle_history`<br>`POST /rest/get_vehicle_history` | 기본 단가 · 인증 20P / 결과 468P |
| [소득 통합 결과조회 API](03-12-간편인증-자료조회-5.md#data_income_bundle) | `POST /rest/get_income_bundle` | 기본 단가 168P · 건당 |
| [국세 신고·납부 통합 결과조회 API](03-12-간편인증-자료조회-5.md#data_tax_bundle) | `POST /rest/get_tax_bundle` | 기본 단가 210P · 건당 |
| [주택금융 통합 결과조회 API](03-12-간편인증-자료조회-5.md#data_housing_bundle) | `POST /rest/get_housing_bundle` | 기본 단가 210P · 건당 |
| [운전·차량 행정 통합 결과조회 API](03-12-간편인증-자료조회-5.md#data_license_bundle) | `POST /rest/get_license_bundle` | 기본 단가 126P · 건당 |
| [소득 증빙서류 통합 발급 API](03-12-간편인증-자료조회-5.md#data_income_cert_bundle) | `POST /rest/get_income_cert_bundle` | 기본 단가 84P · 건당 |
| [사업자 증빙서류 통합 발급 API](03-12-간편인증-자료조회-5.md#data_business_cert_bundle) | `POST /rest/get_business_cert_bundle` | 기본 단가 126P · 건당 |
| [국민연금 통합 결과조회 API](03-12-간편인증-자료조회-5.md#data_nps_bundle) | `POST /rest/get_nps_bundle` | 기본 단가 126P · 건당 |
| [개인 국세 통합 결과조회 API](03-12-간편인증-자료조회-5.md#data_hometax_bundle) | `POST /rest/get_hometax_bundle` | 기본 단가 720P · 건당 |
| [사업자 국세 통합 결과조회 API](03-12-간편인증-자료조회-5.md#data_hometax_biz_bundle) | `POST /rest/get_hometax_biz_bundle` | 기본 단가 900P · 건당 |
| [민원서류 통합 결과조회 API](03-12-간편인증-자료조회-5.md#data_gov24_bundle) | `POST /rest/get_gov24_bundle` | 기본 단가 1,120P · 건당 |


#에이픽 #APICK #API개발가이드 #REST_API #개발가이드 #API인증 #오류코드 #멱등성 #API연동 #한국API
