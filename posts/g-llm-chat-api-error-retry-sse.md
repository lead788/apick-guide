---
id: apick-20261130-g-llm-chat-api-error-retry-sse
title: LLM 채팅 API 오류 처리, 400·402·409·502 대응과 SSE 확인 #에이픽 #LLM채팅API #오류처리
labels: [LLM 채팅 API 오류, LLM API 오류 처리, SSE 스트림, 에이픽, LLM API 재시도, SSE 스트림 오류, 402 잔액 부족, 502 retryable, LLM 채팅 API 레퍼런스, api.cost]
status: ready
---
LLM 채팅 API 오류를 만났을 때 "다시 보내도 되는가, 포인트는 빠졌는가, 어느 필드를 먼저 봐야 하는가"가 가장 급한 질문입니다. 에이픽의 'LLM 채팅 API 레퍼런스'는 입력 항목과 응답 필드뿐 아니라 오류 코드와 SSE 형식까지 한 문서에 정리해 두었습니다. 이 글은 그중 오류 처리와 재시도, 과금 여부, 스트림(SSE) 실패 확인에 초점을 맞춥니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리한 설명서입니다. 직접 오류를 재현해 본 후기가 아니며, 문서에 없는 코드나 문구는 만들지 않았습니다. 원문은 [LLM 채팅 API 레퍼런스](https://apick.app/dev_guide/llm_chat)입니다. 파라미터 전체 목록이나 챗봇 설계는 다루지 않고, 실패 응답을 읽는 방법에만 집중합니다.

![LLM 채팅 API 오류 레퍼런스 첫 화면](images/g-llm-chat-api-error-retry-sse/01.png)

*LLM 채팅 API 레퍼런스 첫 화면에서 호출 주소와 요금 요약을 볼 수 있어요.*

## LLM 채팅 API 오류를 읽는 네 단계

문서는 응답을 아래 순서로 확인하라고 안내합니다. 결과 유무와 과금 여부는 서로 다른 문제라는 설명이 붙어 있습니다.

| 순서 | 볼 곳 | 알 수 있는 것 |
|---|---|---|
| 1 | HTTP 상태 | 전송·인증·입력 오류 |
| 2 | api.success | API 처리 여부 |
| 3 | data·result | 업무 결과와 오류 문구 |
| 4 | api.cost | 이번 요청의 과금 |

api.success가 true여도 업무 결과가 실패일 수 있다는 점이 핵심입니다. 같은 문서의 필드 설명은 api.success를 data.success·data.status와 함께 판단하라고 말합니다. 즉 오류 처리 함수는 HTTP 코드 하나로 끝내지 말고 네 곳을 차례로 보는 구조가 맞습니다.

![LLM 채팅 API 오류 확인 순서](images/g-llm-chat-api-error-retry-sse/02.png)

*HTTP 상태부터 api.cost까지 네 곳을 차례로 보는 순서예요.*

## 서비스 코드별 대처 표

문서의 '서비스 코드·조건' 표를 그대로 모으면 아래와 같습니다. 표의 가운데 열은 data.msg에 오는 문구입니다.

| HTTP | data.msg | 문서의 대처 |
|---|---|---|
| 400 | model required | model을 보내세요 |
| 400 | unsupported model (text-generation 카탈로그 외) | 모델 카탈로그의 id를 그대로 쓰세요 |
| 400 | content/message/messages required | content 또는 messages를 보내세요 |
| 400 | unsupported speed | fast·medium·slow(또는 한글 값)만 씁니다 |
| 400 | unknown compact.strategy | none·sliding_window·relevance만 씁니다 |
| 400 | 세션 대화의 messages[]에는 role:system을 넣지 않습니다 | 지시문은 system 항목으로 보내세요 |
| 400 | thinking_effort는 'low' / 'high' / 'max'만 허용 | thinking·thinking_effort·include_reasoning 값과 모델(DeepSeek 전용)을 확인하세요 |
| 404 | 세션을 찾을 수 없습니다 | 만료(마지막 사용 후 7일)·삭제됐거나 다른 계정의 세션입니다. 새 세션을 만드세요 |
| 409 | 이 세션은 다른 요청을 처리하는 중입니다 | 같은 세션의 앞 요청이 끝난 뒤 보내세요. 한 세션은 한 번에 한 요청만 처리합니다 |
| 402 | 잔액 부족 (최소 1포인트 필요) | 포인트를 충전한 뒤 다시 요청하세요 |
| 402 | 잔액 부족 (진행 중인 요청의 예상 청구를 뺀 사용 가능 …) | 동시에 보낸 요청은 각 요청의 예상 최대 금액을 함께 잔액에서 확인합니다. 앞 요청이 끝난 뒤 보내거나 충전하세요 |
| 402 | payment failed after call | 포인트 차감을 마치지 못했습니다. 잔액을 확인한 뒤 다시 요청하세요 |
| 500 | 서비스 설정 확인이 어렵습니다 | 잠시 후 다시 시도하고, 계속되면 문의하세요 |
| 503 | 현재 이용 요금 확인이 어렵습니다 | 잠시 후 다시 요청하세요. 요금 차감 없음 |
| 502 | 외부 처리 서비스 응답 오류 | data.retryable이 true면 1~2초 뒤 한 번만 다시 보내세요. 요금 차감 없음 |

400 중 model, speed, compact 값이 틀렸을 때는 응답의 data.hint가 고치는 방법을 알려 준다고 필드 표에 적혀 있습니다. data.retryable은 502 실패에서만 의미가 있으며, 값이 없으면 필드가 생략되거나 null일 수 있습니다.

## 과금은 어떻게 되나

문서는 "400·402·404·409·500·502·503 실패는 모두 api.cost가 0"이라고 못 박습니다. 그리고 같은 요청을 무한히 반복하지 말고, 400·402는 입력이나 잔액을 고친 뒤 보내라고 덧붙입니다. 인증·포인트 오류 쪽 표에도 과금 관련 문장이 있습니다.

| 상황 | HTTP | 과금 |
|---|---|---|
| 포인트 부족(사용 가능한 포인트이 부족합니다) | 200 | 과금 없음. result.error가 있으면 실패 |
| 무료 포인트로 사용할 수 없는 서비스입니다 | 200 | 최소 1회 결제 후 이용. result.error 전체 문구를 그대로 표시 |
| 인증 정보를 확인할 수 없습니다 | 424 | 일시적 확인 실패, 잠시 후 다시 시도 |
| 유효하지 않은 API키 / 허용되지 않은 IP주소 / 비활성화된 계정 | 401 | 키·허용 IP·계정 상태 확인 |

여기서 한 가지 정리가 필요합니다. 포인트 부족은 문서에 두 가지 모습으로 나옵니다. 하나는 HTTP 402와 "잔액 부족" 문구(서비스 코드 표)이고, 다른 하나는 HTTP 200에 result.error "사용 가능한 포인트이 부족합니다"(인증·포인트 오류 표)입니다. 문서는 어느 경로에서 어느 쪽이 오는지 구분해 주지 않습니다. 그러니 구현은 두 형태를 모두 "잔액 부족"으로 처리하는 것이 안전합니다. 그 외에 "무료 포인트로 사용할 수 없는 서비스입니다"가 있다는 점도 중요합니다. 같은 문서의 요금 영역에는 "최소 1회 결제 후 충전 포인트로 이용할 수 있습니다(무료 포인트 제외)"라고 적혀 있습니다.

## 재시도 정책을 문서 문장으로 만들기

문서의 서술을 상태별 재시도 표로 옮기면 다음과 같습니다. 아래 표는 문서 문장을 정리한 것이며 에이픽이 제공한 정책표가 아닙니다.

| 상태 | 같은 요청 재전송 | 먼저 할 일 |
|---|---|---|
| 400 | 하지 않음 | 입력 고치기(data.hint 참고) |
| 401 | 하지 않음 | 키, 허용 IP, 계정 상태 확인 |
| 402 / 200+result.error | 하지 않음 | 충전 또는 max_tokens 낮추기 |
| 404 | 하지 않음 | 새 세션 만들기 |
| 409 | 앞 요청이 끝난 뒤 | 같은 세션에 동시에 보내지 않기 |
| 424 | 잠시 후 | 일시적 확인 실패 |
| 500 | 잠시 후 | 계속되면 문의 |
| 502 | data.retryable이 true일 때 1~2초 뒤 한 번 | false·null이면 보내지 않음 |
| 503 | 잠시 후 | 요금 차감 없음 |

502의 "한 번만"이 핵심입니다. 문서는 무한 반복을 금지하는 취지로 여러 번 말합니다. 재시도 횟수 상한을 코드에 박아 두면 장애 중에도 호출이 폭주하지 않습니다.

![LLM 채팅 API 오류 상태별 재전송 기준](images/g-llm-chat-api-error-retry-sse/03.png)

*상태 코드마다 같은 요청을 다시 보내도 되는지 한눈에 비교했어요.*

## 402는 동시 요청에서도 납니다

두 번째 402 문구가 의미하는 바는 이렇습니다. 동시에 여러 요청을 보내면 각 요청의 예상 최대 금액을 합쳐 잔액에서 확인한다는 뜻입니다. 잔액이 남아 있어도 진행 중인 요청의 예상 청구를 빼면 모자랄 수 있습니다. DeepSeek 대화 가이드의 같은 항목은 "포인트를 충전하거나 max_tokens를 낮추세요"라고 대처법을 덧붙입니다. 예상 최대 금액이 max_tokens와 관련 있다고 읽히지만, 정확한 산식은 문서에 적혀 있지 않습니다. 정리하면 다음과 같습니다.

- 대량 병렬 호출 전에는 잔액에 여유를 둡니다.
- 응답 길이가 긴 요청은 max_tokens를 필요한 만큼만 지정합니다.
- 같은 세션(session_id)으로는 병렬 요청을 보내지 않습니다(409).

## SSE 스트림에서 실패를 알아차리는 법

stream=true로 보내면 아래 순서로 이벤트가 옵니다. 답변 전체가 첫 data 이벤트 하나에 담겨 오며, 글자 단위로 나눠 받는 용도가 아닙니다.

| 순서 | 이벤트 | 내용 |
|---|---|---|
| 1 | data: {...} | choices[0].delta.content에 답변 본문 전체 |
| 2 | event: done | model, usage, cost(차감 포인트), pl_id, compacted_messages(세션 대화면 session). 받으면 연결이 닫힘 |
| 실패 시 | event: error | msg에 실패 사유. done을 받지 못했다면 차감 여부를 포인트 사용 내역에서 확인한 뒤 다시 요청 |

예시 이벤트는 다음과 같습니다(문서의 형식).

```text
data: {"choices":[{"delta":{"content":"옛날 어느 바닷가 마을에..."}}]}

event: done
data: {"model":"meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo","usage":{"prompt_tokens":64,"completion_tokens":512,"total_tokens":576},"cost":5,"pl_id":12345,"compacted_messages":[...]}
```

오류 처리 관점에서 SSE의 주의점은 두 가지입니다. 첫째, done 이벤트가 오기 전에 연결이 끊기면 성공으로 간주하지 않습니다. 둘째, 그 경우 포인트가 차감됐는지 모를 수 있으므로 "포인트 사용 내역에서 확인한 뒤 다시 요청"하라는 문서 지침을 따릅니다. 문서는 이 두 경우 외의 중복 차감 여부는 설명하지 않으므로, 재전송 전에 내역을 보는 순서만 지키면 됩니다.

## 오류 응답 처리 틀 (기획 예시)

아래는 문서에 나온 필드 이름(api.success, api.cost, data.success, data.msg, data.hint, data.retryable, result.error)만 사용한 판정 틀입니다. 에이픽 제공 코드가 아니라 문서의 필드로 만든 예시입니다.

```python
def classify(resp_status, body):
    data = body.get("data", {}) or {}
    api = body.get("api", {}) or {}
    result = body.get("result", {}) or {}   # 문서가 말하는 result.error 위치는 실제 응답으로 확인
    if result.get("error") or data.get("error"):
        return "fail_with_message"          # 200이어도 실패, 문구를 그대로 기록
    if resp_status == 502 and data.get("retryable") is True:
        return "retry_once_after_1_2s"
    if resp_status in (400, 401, 402, 404):
        return "fix_input_or_account"
    if resp_status == 409:
        return "wait_previous_request"
    if api.get("success") and data.get("success") == 1:
        return "ok"
    return "log_and_stop"
```

설계 포인트는 판정 결과와 api.cost를 함께 로그에 남기는 것입니다. 문서는 api.pl_id가 포인트 차감 기록 ID이며 과금 내역을 문의할 때 쓴다고 합니다. 무과금 응답은 -1이나 null이거나 필드가 생략됩니다.

![LLM 채팅 API 오류 코드 파라미터 화면](images/g-llm-chat-api-error-retry-sse/04.png)

*스크롤한 아래쪽 화면에서 요청 파라미터와 예시가 이어져요.*

## 서비스 코드 표와 인증 표의 읽기 차이

- 서비스 코드 표의 가운데 열은 data.msg, 인증·포인트 오류 표의 문구 열은 result.error입니다. 같은 응답의 다른 위치를 가리키므로 두 곳을 모두 확인해야 합니다.
- 폼 입력 오류(FORM_DATA_INVALID, FORM_DATA_FIELD_CONFLICT, MULTIPART_LIMIT_OR_PARSE_ERROR)는 error.code로 옵니다. 같은 값을 단일 경로와 중첩 경로로 동시에 지정하지 말고, 인덱스는 0부터 연속으로 씁니다.
- 413은 MULTIPART_LIMIT_OR_PARSE_ERROR에서 400과 함께 적혀 있습니다. 파일 크기나 필드 개수를 확인하라고 합니다.
- 세션 관련 400·404·409는 session_id를 쓸 때만 해당합니다.

![LLM 채팅 API 오류 SSE 실패 확인표](images/g-llm-chat-api-error-retry-sse/05.png)

*SSE에서 실패를 놓치지 않기 위한 다섯 가지 점검 항목이에요.*

## 자주 묻는 질문

**Q. HTTP 200인데 답이 없습니다.**
A. 문서는 HTTP 200이어도 result.error가 있으면 실패라고 합니다. 포인트 부족이 대표적이며 과금되지 않습니다.

**Q. 502가 나면 몇 번 재시도하나요?**
A. data.retryable이 true일 때 1~2초 뒤 한 번만 다시 보내라고 합니다. 요금 차감은 없습니다.

**Q. 401과 424의 차이는?**
A. 401은 키·허용 IP·계정 상태 문제이고, 424는 인증 정보를 일시적으로 확인하지 못한 경우로 잠시 후 다시 시도하라고 합니다.

**Q. 실패한 요청에도 포인트가 빠지나요?**
A. 서비스 코드 표의 400·402·404·409·500·502·503 실패는 api.cost 0입니다. 다만 SSE에서 done을 받지 못한 경우는 사용 내역을 확인하라고 합니다.

**Q. 2026-11-30 기준 요금 정보는?**
A. 모델별 가격표를 참고하며 요청당 기본 5P가 최소액입니다. 실제 차감은 api.cost로 확인합니다.

## 마무리

LLM 채팅 API 오류 처리는 네 곳(HTTP, api.success, data·result, api.cost)을 순서대로 보고, 상태별로 재전송 여부를 정해 두는 것으로 시작합니다. 특히 포인트 부족의 두 가지 모습, 502의 한 번 재시도, SSE의 done 미수신 확인은 코드에 명시해 두세요. 전체 명세는 [에이픽 LLM 채팅 API 레퍼런스](https://apick.app/dev_guide/llm_chat)에서 확인할 수 있습니다.

#에이픽 #apick #LLM채팅API #LLM오류처리 #API재시도 #SSE #apicost #개발가이드
