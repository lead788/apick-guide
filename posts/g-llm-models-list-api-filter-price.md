---
id: apick-20261130-g-llm-models-list-api-filter-price
title: LLM 모델 목록 API, 필터 4개와 1M 토큰당 단가 읽는 법 #에이픽 #LLM모델목록API #LLM모델선택
labels: [LLM 모델 목록 API, LLM 모델 카탈로그, LLM API 가격, 에이픽, LLM API 가격 조회, 모델 컨텍스트 길이, 멀티모달 모델 필터, LLM 모델 선택, llm models API, apick]
status: ready
---
LLM 모델 목록 API를 호출하면 에이픽 대화 API에서 쓸 수 있는 모델의 ID, 계열, 크기, 이미지 입력 지원 여부, 추천 용도, 입력·출력 단가, 최대 컨텍스트를 한 번에 받을 수 있습니다. 대화 API의 model 칸에 어떤 문자열을 넣어야 할지 모를 때 가장 먼저 부르는 조회용 API이고, 이 글은 그 개발가이드의 필터 4개와 응답 필드, 단가 읽는 법을 정리합니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리한 설명서입니다. 직접 호출해 본 후기가 아니고 문서에 적힌 값만 옮겼으며, 모델별 가격 숫자는 시점에 따라 바뀔 수 있으니 호출 직전에 조회한 값을 쓰라는 것이 문서의 안내입니다. 원문은 [에이픽 LLM 모델 카탈로그](https://apick.app/dev_guide/llm_models)에 있습니다.

![LLM 모델 목록 API 개발가이드 첫 화면](images/g-llm-models-list-api-filter-price/01.png)

*개발가이드 첫 화면에서 호출 주소와 모델 조회 설명을 볼 수 있어요.*

## LLM 모델 목록 API 한눈에 보기

문서 첫 설명은 "30개 모델의 ID, 계열·크기, 멀티모달 지원 여부, 추천 용도, 1M 토큰당 입력·출력 단가(포인트), 최대 컨텍스트를 한 번에 조회"한다는 것입니다. 무료이며 인증키 없이도 호출할 수 있다고 적혀 있습니다.

| 항목 | 값 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/llm/models |
| 인증 표기 | Bearer 키(문서 첫 설명에는 인증키 없이도 호출 가능이라고 적혀 있음) |
| 요청 형식 | multipart/form-data |
| 응답 | JSON |
| 경로 수 | 1개 |
| 요금 | 서비스별 요금 조건 확인. 예시 응답의 api.cost는 0 |

인증 표기와 "키 없이 호출 가능"이라는 설명이 함께 있어 헷갈릴 수 있습니다. 문서는 둘 중 어느 쪽이 우선인지 따로 설명하지 않으므로, 서버 코드에서는 다른 API와 같이 Bearer 헤더를 붙여 호출해 두는 쪽이 문서 표기와 어긋나지 않습니다. 인증키는 서버 환경변수에만 두라는 연동 팁은 이 문서에도 같습니다.

## 필터 4개: family, tag, use_case, multimodal

요청 파라미터는 4개이고 모두 선택입니다. 여러 조건을 함께 보내면 모두 만족하는 모델만 돌려주며, 맞는 모델이 없으면 빈 목록(count: 0)을 받습니다.

| 파라미터 | 값 | 설명(문서 기준) |
|---|---|---|
| family | deepseek, qwen, glm, google, nvidia, llama, mistral, gpt-oss, moonshot, seed, mimo, phi | 모델 계열 필터 |
| tag | reasoning, coder | 특수 태그. reasoning은 추론 특화, coder는 코딩 특화 |
| use_case | general, reasoning, coding, multimodal, economy | 추천 용도 필터 |
| multimodal | true, false | true는 이미지 입력을 함께 이해하는 모델만, false는 텍스트 전용만 |

문서의 "이럴 때 씁니다" 표는 필터와 상황을 이렇게 짝지어 놓았습니다.

| 상황 | 보내는 값 |
|---|---|
| 대화 API model에 넣을 ID 찾기 | 값 없이 호출하고 data.models[].id 사용 |
| 이미지를 읽는 모델만 고르기 | multimodal=true |
| 추론·코딩에 강한 모델 고르기 | tag=reasoning 또는 tag=coder |
| 대량 처리용 저렴한 모델 고르기 | use_case=economy |
| 긴 문서를 넣기 전에 한도 확인 | 응답의 max_context와 입력 길이 비교 |

![LLM 모델 목록 API 필터 4개 정리](images/g-llm-models-list-api-filter-price/02.png)

*조건을 함께 보내면 모두 만족하는 모델만 돌아와요.*

## 호출 예시: 모델 계열로 좁히기

문서의 최소 요청은 family=qwen 하나만 보내는 호출입니다. 키는 `YOUR_API_KEY`로 표기했습니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/models' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'family=qwen'
```

필터를 아무것도 보내지 않으면 30개 전체를 받습니다. 문서의 예시 1은 이때 form 필드가 하나도 없으므로 빈 multipart 본문을 만들어 보내는 방식(`--data-binary @-`와 boundary 지정)을 보여 줍니다. 앱 시작 시 한 번 받아 두고 모델 선택 화면에 쓰라는 설명이 붙어 있습니다.

필터별 확인 포인트도 문서에 있습니다.

- multimodal=true: 모든 항목의 data.models[].multimodal이 true입니다. 이후 대화 API에 messages[0][content][0][type]·image_url 형식으로 이미지를 보냅니다.
- tag=reasoning: data.models[].tag가 모두 reasoning입니다. 대화 요청에 speed=slow를 함께 보내면 추론이 깊어진다고 합니다.
- use_case=economy: data.models[].price.output_point_per_1m이 낮은 순으로 비교해 고릅니다. 긴 입력을 넣을 계획이면 max_context도 함께 봅니다.

## 응답 필드와 단가 읽는 법

응답은 `data`와 `api` 두 묶음입니다. 모델 목록은 `data.models` 배열에 들어 있고 항목마다 아래 값이 있습니다(문서의 예시 응답 기준).

| 필드 | 예시 값 | 뜻 |
|---|---|---|
| id | meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo | 대화 API의 model에 넣는 값 |
| family, size | llama, 8B | 계열과 크기 |
| multimodal | false | 이미지 입력 지원 여부 |
| tag | null | reasoning·coder 등 특수 태그 |
| use_cases | economy | 추천 용도 목록 |
| price.input_point_per_1m | 92.3 | 입력 100만 토큰당 포인트 |
| price.output_point_per_1m | 184.6 | 출력 100만 토큰당 포인트 |
| price.cached_input_point_per_1m | 92.3 | 캐시된 입력 100만 토큰당 포인트 |
| price.checked_at | 2026-10-20T00:00:00.000Z | 단가 확인 시각 |
| price.available | true | false이면 단가가 null이니 나중에 재조회하거나 다른 모델 선택 |
| max_context | 131072 | 최대 컨텍스트 |

최상위에는 `count`(받은 모델 수), `currency`(항상 POINT), `price_unit`, `billing_rule`, `token_mapping`이 있습니다. `price_unit`은 "1,000,000 토큰당 포인트(input/output 별도 단가, 1포인트 = 1원, 부가세별도)"라고 적혀 있고, `token_mapping`은 prompt_tokens가 input, completion_tokens가 output에 대응한다고 알려 줍니다. `billing_rule`은 "실제 입력·캐시·출력 토큰 사용량에 모델별 단가를 곱하고 요청 합계에서 한 번 올림하며, 사용량이 확정되지 않으면 정산을 보류한다"는 내용입니다.

![LLM 모델 목록 API 응답 예시 화면](images/g-llm-models-list-api-filter-price/03.png)

*스크롤한 아래쪽 화면에서 요청 예제와 응답 영역이 이어져요.*

### 단가 계산 산수 예시

아래는 문서 규칙과 예시 응답의 단가를 곱해 본 산수 예시이며 실제 청구 사례가 아닙니다. 입력 1,000토큰, 출력 500토큰이라고 가정하면 입력 비용은 1,000 × 92.3 ÷ 1,000,000 = 0.0923포인트, 출력 비용은 500 × 184.6 ÷ 1,000,000 = 0.0923포인트로 합계 0.1846포인트이고, 문서 규칙대로 합계를 올림하면 1포인트입니다. 이 문서에는 대화 API의 "요청당 기본 5P"와 토큰 단가가 어떻게 합산되는지가 적혀 있지 않습니다. 실제 차감액은 대화 응답의 `api.cost`로 확인하라는 것이 문서의 안내입니다.

![LLM 모델 목록 API 단가와 컨텍스트 핵심 수치](images/g-llm-models-list-api-filter-price/04.png)

*응답 예시와 설명에 나온 핵심 숫자를 모았어요.*

## 용도별 추천 모델 표

문서의 '모델 선택 가이드'를 그대로 옮기면 아래와 같습니다(2026-11-30 공개 화면 기준).

| 용도 | 추천 모델 | 이유(문서) |
|---|---|---|
| 일반 챗봇·간단한 질의응답·대량 처리 | meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo | 단가가 가장 낮은 편이라 짧은 답변을 많이 만들 때 적합 |
| 업무 규칙을 지키는 상담·에이전트 | meta-llama/Llama-3.3-70B-Instruct-Turbo | 지시를 잘 따르고 응답이 빠름 |
| 빠르고 경제적인 범용 대화·이미지 이해 | deepseek-flash | 1M 토큰 컨텍스트, 이미지 입력 지원, speed=fast면 생각 단계 없이 바로 답 |
| 고난도 추론·코딩·긴 문서 분석 | deepseek-pro | 1M 토큰 컨텍스트, speed=slow로 깊게 생각한 답 |
| 복잡한 추론·정책 해석 | deepseek-ai/DeepSeek-V4-Pro (tag: reasoning) | speed=slow와 함께 보내면 단계적 추론이 깊어짐 |
| 코드 작성·리팩터링 | Qwen/Qwen3-Coder-480B-A35B-Instruct-Turbo (tag: coder) | 코딩 특화 |
| 이미지 이해 | google/gemma-4-31B-it, Qwen/Qwen3-VL-30B-A3B-Instruct | multimodal: true 모델만 이미지를 읽음 |

![LLM 모델 목록 API 모델 선택 체크리스트](images/g-llm-models-list-api-filter-price/05.png)

*후보를 좁힌 뒤 비교하는 순서를 체크리스트로 만들었어요.*

이 표의 모델 ID는 문서에 적힌 그대로이며, 모델의 실제 품질이나 속도 비교는 문서에 수치로 나와 있지 않습니다. 고른 id를 `/rest/llm/chat`의 model에 넣으면 되고, 사용 방식별 안내는 단발 호출·멀티챗·챗봇 구축·에이전트 구축 가이드로 이어진다고 안내됩니다.

## 오류와 주의사항

| 상황 | HTTP | 조치(문서 기준) |
|---|---|---|
| 입력값 오류(data.error) | 400 | 값을 고친 뒤 다시 요청 |
| 일시 처리 실패 | 408·424 | 잠시 후 한 번만 재시도, 같은 입력의 짧은 간격 자동 반복 금지 |
| 유효하지 않은 API키 | 401 | Bearer 헤더 확인 |
| 허용되지 않은 IP | 401 | 마이페이지 허용 IP 설정 확인 |
| 포인트 부족 | 200 | result.error가 있으면 실패, 과금 없음 |

업무 실패 응답은 `data.error`와 `data.success=0`으로 오고 `api.cost`는 0입니다. 오류 문구는 그대로 기록하고 사용자에게 보여 주라고 되어 있습니다. 단가는 환율에 따라 바뀔 수 있다는 점도 응답 처리 항목에 명시되어 있습니다.

## 활용 장면(기획 예시)

아래는 문서의 필터를 조합한 기획 예시이며 실제 사례가 아닙니다.

- 모델 선택 화면: 앱 시작 때 전체 목록을 한 번 받아 두고 family 별로 보여 줍니다.
- 이미지 문의 접수: multimodal=true로 좁힌 목록에서 고른 모델만 영수증 사진 문의에 연결합니다.
- 대량 분류 작업: use_case=economy 목록을 output 단가가 낮은 순으로 정렬해 후보를 정합니다.
- 긴 문서 요약: 입력 길이를 세어 max_context보다 짧은 모델만 후보로 남깁니다.

## 자주 묻는 질문

**Q. 모델 목록 호출에도 포인트가 드나요?**
A. 예시 응답의 api.cost는 0이고, 소개 문장에 무료라고 적혀 있습니다. 요금 항목은 "서비스별 요금 조건 확인"으로만 되어 있습니다.

**Q. 모델이 30개가 아닐 수도 있나요?**
A. 소개 문장은 30개 모델이라고 하며, 정확한 수는 응답의 data.count로 확인하면 됩니다.

**Q. price.available이 false면요?**
A. 단가가 null이므로 잠시 후 다시 조회하거나 다른 모델을 고르라고 문서가 안내합니다.

**Q. 단가는 얼마인가요?**
A. 문서에는 예시 모델 한 개의 값(입력 92.3, 출력 184.6)만 응답 예시로 있습니다. 전체 모델의 현재 단가는 호출 직전에 조회한 값을 쓰세요.

## 마무리

LLM 모델 목록 API는 필터 4개로 후보를 좁히고, 단가와 max_context를 비교한 뒤 고른 id를 대화 API로 넘기는 출발점입니다. 공식 설명은 [에이픽 개발가이드](https://apick.app/dev_guide/llm_models)에서 확인하세요. 비용 판단은 문서 값과 실제 응답의 api.cost를 함께 보고 하시기 바랍니다.

#에이픽 #apick #LLM모델목록API #LLM모델카탈로그 #LLM가격조회 #멀티모달모델 #모델컨텍스트 #개발가이드
