---
id: apick-20261130-g-llm-api-call-form-data-rules
title: LLM API 호출 방법, 경로 2개와 form-data 전송 규칙 정리 #에이픽 #LLM호출방법 #formdata
labels: [LLM API 호출 방법, LLM 서비스 API, form-data 전송, 에이픽, LLM API 사용법, LLM API form-data, rest/llm/chat, 대규모 언어 모델 API, LLM API 개발가이드, messages 배열 보내기]
status: ready
---
LLM API 호출 방법을 찾는 개발자가 가장 먼저 부딪히는 질문은 "주소는 하나인가, 배열은 어떻게 보내나, 요금은 어떻게 매겨지나"입니다. 에이픽 개발가이드의 'LLM(대규모 언어 모델) 서비스 API' 문서는 30개 언어 모델을 POST 요청 하나로 호출한다고 소개합니다. 이 글은 그 문서에서 호출 경로, form-data 전송 규칙, 응답 읽는 순서, 비용 계산을 뽑아 정리합니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리한 설명서입니다. 직접 호출해 본 후기가 아니며, 문서에 없는 값은 "적혀 있지 않다"고 밝혔습니다. 원문은 [LLM 서비스 API 개발가이드](https://apick.app/dev_guide/llm)입니다.

![LLM API 호출 방법 개발가이드 첫 화면](images/g-llm-api-call-form-data-rules/01.png)

*LLM 서비스 API 개발가이드 첫 화면에서 호출 주소와 경로 수를 볼 수 있어요.*

## LLM API 호출 방법 한눈에 보기

문서 맨 위 요약은 다음과 같습니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/llm/chat |
| 인증 | Bearer 키 (Authorization 헤더) |
| 요청 형식 | form-data (multipart/form-data) |
| 응답 | JSON 또는 SSE |
| 경로 수 | 2개 |
| 요금 | 대화 요청은 토큰 사용량 기준, 요청당 기본요금 5P가 최소액 |

문서는 대화 기록이 저장되지 않는다는 점을 맨 앞에서 강조합니다. 이어지는 대화는 앱이 기록을 보관하고 매 요청에 이전 메시지를 함께 보내야 합니다. 한 번 묻고 답 받는 경우에는 content 하나만 보내면 됩니다.

## 경로 2개는 역할이 갈립니다

| Method | URL | 요금 | 용도 |
|---|---|---|---|
| POST | /rest/llm/chat | 토큰 사용량 기준 | 한 번 묻고 답 받기, 여러 턴 대화, 챗봇·에이전트 모두 이 경로 |
| POST | /rest/llm/models | 무료 | 모델 목록, 모델별 1M 토큰당 단가, 최대 컨텍스트 조회. 인증키 없이도 호출 가능 |

처음 연동할 때는 models 경로로 쓸 수 있는 모델 ID와 단가를 먼저 보라고 문서가 권합니다. 응답의 data.models[].id 중 하나를 chat 요청의 model에 그대로 넣고, data.models[].price.input_point_per_1m·output_point_per_1m으로 예상 비용을 계산하는 순서입니다. 모델 목록 자체를 깊게 다룬 글은 따로 있으니 여기서는 호출 흐름만 짚습니다.

![LLM API 호출 방법 경로 2개 역할](images/g-llm-api-call-form-data-rules/02.png)

*대화 경로, 모델 목록 경로, 전송 형식을 카드 세 장으로 정리했어요.*

## 목적별로 보내는 값이 달라집니다

문서에는 "모두 /rest/llm/chat 하나를 쓰지만 목적에 따라 보내는 값이 다르다"는 표가 있습니다.

| 목적 | 가이드 | 주로 쓰는 값 |
|---|---|---|
| 한 번 묻고 답 받기 | 단발 호출 가이드 | content, system, temperature |
| 여러 턴에 걸친 대화 | 멀티챗 가이드 | messages[n][role]·messages[n][content], compact[strategy] |
| 말투·역할이 정해진 챗봇 | 챗봇 구축 가이드 | system, speed, max_tokens, stream |
| 업무 규칙을 지키는 AI 비서 | 에이전트 구축 가이드 | system(정책·형식·거절 규칙), 모범 문답, 낮은 temperature |
| 전체 입력·응답 명세 | 대화 API 레퍼런스 | 모든 입력, 응답 필드, SSE 형식, 오류 |
| 모델 고르기 | 모델 카탈로그 | family, tag, use_case, multimodal |

이 표는 "어떤 파라미터 조합으로 시작할지"를 고르는 지도처럼 쓸 수 있습니다. 같은 경로를 쓰기 때문에 단발 호출에서 챗봇으로 넘어갈 때 주소를 바꿀 필요가 없습니다.

![LLM API 호출 방법 목적별 파라미터 비교](images/g-llm-api-call-form-data-rules/03.png)

*단발 호출부터 AI 비서까지 목적에 따라 쓰는 값을 표로 모았어요.*

## form-data로 배열을 보내는 규칙

이 API의 요청 본문은 JSON이 아니라 form-data 항목입니다. 문서가 정리한 규칙을 풀어 쓰면 다음과 같습니다.

1. 배열과 객체는 항목 이름에 위치를 붙여 나눠 보냅니다. 세 번째 메시지는 messages[2][role], messages[2][content]입니다.
2. 인덱스는 0부터 빠짐없이 이어서 씁니다. 건너뛰면 FORM_DATA_INVALID(400)가 날 수 있습니다.
3. 객체 값은 compact[strategy], compact[window_pairs]처럼 대괄호로 경로를 씁니다.
4. content(단발 입력)와 messages는 둘 중 하나가 필수입니다. 동시에 보내면 messages가 우선입니다.
5. 같은 값을 단일 경로와 중첩 경로로 동시에 지정하면 FORM_DATA_FIELD_CONFLICT(400)입니다.
6. 한 메시지에서 content 문자열과 content[n][type] 배열 형식은 함께 보낼 수 없습니다. 이미지가 섞이면 text와 image_url 조각으로 보냅니다.
7. top_p, seed, stop, tools, response_format 같은 표에 없는 값은 보내도 결과에 그대로입니다. 즉 효과가 없습니다.

role은 system·user·assistant 세 가지입니다. 다만 system은 별도 항목으로 보내는 방법도 있습니다. 미지정이면 기본 한국어 어시스턴트 지시문이 적용되며, 문서 예시 응답의 compacted_messages 맨 앞에도 이 기본 지시문이 들어 있습니다.

## 가장 짧은 호출 예시

문서의 최소 요청을 환경변수 형태로 옮긴 예시입니다. 문서의 파라미터로 만든 예시이며 에이픽이 제공한 코드가 아닙니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/chat' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'model=meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo' \
  --form-string 'content=환불과 교환의 차이를 두 문장으로 설명해 줘.'
```

답변은 data.message.content에 있고, 이번 요청에서 차감된 포인트는 api.cost입니다. 이어 묻기는 messages 배열로 보냅니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/chat' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'model=meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo' \
  --form-string 'messages[0][role]=user' \
  --form-string 'messages[0][content]=내 이름은 홍길동이야.' \
  --form-string 'messages[1][role]=assistant' \
  --form-string 'messages[1][content]=반가워요, 홍길동님.' \
  --form-string 'messages[2][role]=user' \
  --form-string 'messages[2][content]=내 이름 기억해?'
```

문서는 다음 요청에 data.compacted_messages를 그대로 messages로 보내고 새 질문만 끝에 붙이라고 설명합니다. 키는 문서 안내대로 서버 환경변수에 두고 브라우저나 앱에 넣지 않습니다.

## 응답을 읽는 순서

문서는 "HTTP 성공과 업무 결과를 구분하라"고 거듭 말합니다. 확인 순서는 다음과 같습니다.

| 순서 | 볼 곳 | 의미 |
|---|---|---|
| 1 | HTTP 상태 | 전송·인증·입력 오류 |
| 2 | api.success | API 처리 여부 |
| 3 | data·result | 업무 결과와 오류 문구 |
| 4 | api.cost | 이번 요청의 과금 |

응답 예시의 값은 data.model, data.message.content, data.usage(prompt_tokens 61, completion_tokens 21, total_tokens 82), data.compacted_messages, api(success true, cost 5, ms 812, pl_id 12345)입니다. data.success가 1이면 정상, 0이면 실패 또는 무료 응답입니다. 실제 차감액이 화면 표시 단가와 다를 수 있으므로 정산은 api.cost를 기준으로 하라고 합니다.

![LLM API 호출 방법 요청 예제 화면](images/g-llm-api-call-form-data-rules/04.png)

*스크롤한 아래쪽 화면에서 요청 예제와 응답 예시가 이어져요.*

## 비용은 토큰 수 곱하기 단가, 최소는 5P

대화 요청은 실제로 쓴 입력·출력 토큰 수에 모델별 단가를 곱해 정산하고, 요청 합계를 포인트 단위로 올림합니다. 요청당 기본요금 5P가 최소액이며 1포인트는 1원(부가세 별도)입니다. 문서의 예시 응답은 입력 61 토큰, 출력 21 토큰이었는데 api.cost가 5였습니다. 이 규칙에 따르면 계산액이 5P보다 작아도 5P가 차감되는 구조로 읽힙니다.

잔액 조건도 있습니다. 대화 요청은 1포인트 이상 남아 있어야 접수되며 부족하면 402를 받습니다. 모델별 단가는 'AI LLM 요금정책'과 모델 카탈로그에서 확인하며, 문서의 요금 칸에는 "서비스별 요금 조건 확인"이라고만 적혀 있어 숫자는 이 문서에 없습니다.

| 비용 관리 항목 | 문서의 안내 |
|---|---|
| 호출 전 | models 경로로 단가 확인(무료) |
| 호출 중 | max_tokens로 응답 길이 상한 지정 가능 |
| 호출 후 | api.cost, data.usage로 확인 |
| 이어 묻기 | 대화가 길수록 입력 토큰이 늘어남(멀티챗 가이드) |

## 제한 사항과 문서에서 헷갈리는 부분

| 구분 | 내용 |
|---|---|
| 대화 기록 | 남지 않음. 앱이 보관하고 매 요청에 messages로 전송 |
| 모델 | 카탈로그에 있는 30개 모델만 사용 가능 |
| 최소 잔액 | 1포인트 이상 필요, 부족하면 402 |

문서를 읽다 보면 헷갈릴 만한 지점이 있어 그대로 적어 둡니다.

- models 경로의 요청 예제는 content=안녕하세요. 를 보내고 응답 예시도 대화 응답 모양입니다. 같은 문서의 사용 예시 1에서는 응답에 data.models[]가 있다고 설명하므로, 예제 화면은 정적 연동 예시라고 이해하는 편이 안전합니다. 실제 응답 모양은 직접 호출해 확인하세요.
- models 경로는 "인증키 없이도 호출"이라고 쓰여 있으나 예제에는 Authorization 헤더가 들어 있습니다.
- 요금 칸의 "서비스별 요금 조건 확인"과 본문의 "기본 5P"는 서로 보완하는 표현으로 읽힙니다. 금액은 api.cost로 확인합니다.
- 별도 LLM 채팅 레퍼런스에는 무료 포인트로 쓸 수 없고 최소 1회 결제 후 충전 포인트로 이용한다는 문구가 있습니다. 이 개발가이드에는 같은 문구가 없으니 이용 전 확인이 필요합니다.

## 호출 전에 점검할 사항

![LLM API 호출 방법 전송 규칙 점검표](images/g-llm-api-call-form-data-rules/05.png)

*인증키 보관부터 api.cost 확인까지 호출 전에 볼 다섯 가지예요.*

오류가 났을 때의 공통 규칙도 문서에 있습니다. 인증 오류는 401(유효하지 않은 API키, 허용되지 않은 IP, 비활성화된 계정)이고, 포인트 부족은 HTTP 200에 result.error가 담겨 올 수 있어 200이라도 실패입니다. 이 응답은 과금되지 않습니다. 인증 정보를 확인할 수 없을 때는 424이며 잠시 후 다시 시도하라고 합니다. 입력 오류는 FORM_DATA_INVALID, FORM_DATA_FIELD_CONFLICT, MULTIPART_LIMIT_OR_PARSE_ERROR(400·413)가 있고 필드 이름·타입·인덱스·boundary·크기를 확인하는 순서입니다.

## 활용 장면 (기획 예시)

- 사내 도구: 한 번 묻고 답 받는 요약·분류 기능부터 시작해, 필요해지면 같은 경로에 messages와 compact를 붙여 대화형으로 확장합니다.
- 예산 관리: models 경로로 단가를 읽어 요청 전에 예상 비용 상한을 계산하고, 요청 후에는 api.cost를 쌓아 기록합니다.
- 장애 대응: HTTP 상태만 보지 않고 data.success, result.error를 함께 판정하는 공통 함수를 만들어 둡니다.

위 장면은 문서 내용을 바탕으로 한 기획 예시이며, 실제 성과나 시간 절감을 말하는 것이 아닙니다.

## 자주 묻는 질문

**Q. 이전 대화를 에이픽이 기억해 주나요?**
A. 이 개발가이드는 대화 기록이 남지 않는다고 적습니다. 서버에 맡기는 방법은 같은 개발가이드 묶음의 대화 세션 관리 API에 따로 있습니다.

**Q. 모델 ID는 어디서 구하나요?**
A. /rest/llm/models 경로나 모델 카탈로그에서 확인합니다. 카탈로그에 없는 모델은 쓸 수 없습니다.

**Q. top_p나 stop을 보내면 어떻게 되나요?**
A. 표에 없는 값이라 보내도 결과에 그대로(반영되지 않음)라고 문서가 안내합니다.

**Q. 인증키를 앱 안에 넣어도 되나요?**
A. 문서는 서버 환경변수에 두고 브라우저·앱에 넣지 말라고 합니다.

**Q. 2026-11-30 기준 요금은 얼마인가요?**
A. 최소 요청당 5P이며, 입력·출력 토큰 단가는 모델마다 다르므로 요금정책과 모델 카탈로그에서 확인합니다.

## 마무리

LLM API 호출 방법은 하나의 POST 경로, form-data 배열 규칙, 응답의 api.cost 확인으로 요약됩니다. 단발 호출로 시작해 같은 경로에서 대화와 챗봇으로 넓혀 가는 구조이므로, 먼저 models로 모델과 단가를 정하고 최소 요청 하나를 보내 보세요. 원문은 [에이픽 LLM 서비스 API 개발가이드](https://apick.app/dev_guide/llm)에서 볼 수 있습니다.

#에이픽 #apick #LLMAPI #LLM호출방법 #formdata #대규모언어모델 #개발가이드 #restllmchat
