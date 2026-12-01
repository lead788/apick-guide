---
id: apick-20261130-g-deepseek-thinking-mode-api
title: DeepSeek Flash·Pro API, 생각 모드 4단계와 호출 파라미터 #에이픽 #DeepSeekAPI #생각모드
labels: [DeepSeek Flash·Pro API, DeepSeek API 사용법, 생각 모드 API, 에이픽, deepseek-flash, deepseek-pro, thinking_effort, include_reasoning, reasoning_tokens, DeepSeek 대화 API]
status: ready
---
DeepSeek Flash·Pro API를 쓰려는 개발자는 두 모델 중 무엇을 고를지, 생각 모드를 어떻게 켜고 끄는지, 생각에 쓴 토큰이 요금에 어떻게 들어가는지를 먼저 확인해야 합니다. 에이픽 개발가이드의 'DeepSeek Flash·Pro 대화 API'는 대화 API의 model에 deepseek-flash 또는 deepseek-pro를 넣으면 되고, 생각 깊이 조절과 서버 보관 대화 세션을 함께 쓸 수 있다고 설명합니다. 이 글은 그 문서에서 모델 선택, 생각 모드 설정, 응답의 reasoning 필드, 비용을 정리합니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리한 설명서입니다. 직접 호출해 본 후기가 아니며 모델 성능을 평가하는 글도 아닙니다. 원문은 [DeepSeek Flash·Pro 대화 API 개발가이드](https://apick.app/dev_guide/llm_deepseek)입니다.

![DeepSeek Flash·Pro API 개발가이드 첫 화면](images/g-deepseek-thinking-mode-api/01.png)

*DeepSeek 대화 API 개발가이드 첫 화면에서 호출 주소와 요금 요약을 볼 수 있어요.*

## 호출 개요: 주소는 대화 API와 같습니다

| 항목 | 내용 |
|---|---|
| 주소 | POST https://apick.app/rest/llm/chat |
| 인증 | Bearer 키 |
| 요청 형식 | form-data |
| 응답 | JSON 또는 SSE |
| 경로 수 | 1개 |
| 요금 | 모델별 가격표 참고, 요청당 기본 5P |

별도 DeepSeek 전용 주소는 없습니다. 같은 대화 API의 model 값으로 deepseek-flash나 deepseek-pro를 지정합니다. 문서는 이 화면에 DeepSeek 모델에서 자주 쓰는 항목만 적었고, 전체 항목은 대화 API 레퍼런스를 보라고 안내합니다. 이 문서의 파라미터 표는 26개 중 필수 1개(model)입니다.

## DeepSeek Flash·Pro API 모델 고르는 기준

| model | 잘 맞는 일 | 특징 |
|---|---|---|
| deepseek-flash | 상담·요약·분류·번역, 대량 처리, 이미지가 섞인 질문 | 빠르고 단가가 낮음. 이미지 입력을 받음. 최대 1M 토큰 컨텍스트 |
| deepseek-pro | 어려운 추론·수학·코드 작성과 리뷰, 긴 계약서·보고서 분석 | 더 깊고 정확한 답. 텍스트 전용. 최대 1M 토큰 컨텍스트 |

두 모델의 1M 토큰당 입력·출력 단가는 모델 카탈로그에서 family=deepseek로 조회한다고 합니다. 이 문서에는 단가 숫자가 없습니다. 문서의 도입 문구는 서비스마다 필요한 응답 속도와 품질이 다르니 같은 형식으로 호출하되 모델을 골라 지연과 품질을 맞추라고 말합니다.

## 생각 모드(think) 설정표

핵심 표입니다. 설정에 따라 모델이 생각 단계를 거칠지, 얼마나 깊게 거칠지가 정해집니다.

| 설정 | 동작 | 쓰는 곳 |
|---|---|---|
| thinking=false · speed=fast | 생각 단계 없이 바로 답함. 가장 빠르고 출력 토큰이 적음 | 챗봇 응답, 분류·추출, 대량 처리 |
| thinking_effort=low · speed=medium | 짧게 생각한 뒤 답함 | 일반 질의응답, 간단한 계산·판단 |
| thinking_effort=high · thinking=true · speed=slow · 생략 | 충분히 생각한 뒤 답함 | 수학·코딩·정책 해석처럼 정확도가 중요한 일 |
| thinking_effort=max | 가장 깊게 생각함. 시간과 출력 토큰이 가장 많음 | 어려운 증명·복잡한 설계 검토 |

![DeepSeek Flash·Pro API 생각 모드 설정표](images/g-deepseek-thinking-mode-api/02.png)

*생각 없이 답하기부터 가장 깊게 생각하기까지 네 가지 설정이에요.*

설정 사이의 우선순위는 다음과 같이 정리됩니다.

1. thinking이나 thinking_effort를 보내면 speed보다 우선합니다.
2. thinking_effort를 보내면 생각 모드가 켜집니다.
3. thinking=false와 thinking_effort를 함께 보내면 400입니다.
4. thinking_effort는 low·high·max만 허용됩니다. 다른 값은 400입니다.
5. thinking은 true·false로 보내며, deepseek-flash·deepseek-pro 전용입니다. 대화 API 레퍼런스에는 다른 모델에 보내면 400이라고 적혀 있습니다.

speed는 fast·medium·slow(한글 빠름·중간·느림도 허용)이고, 추론 특화 모델에서 효과가 크다고 합니다. 표에서 "생략"이 high 행에 들어 있는 것은 speed를 생략했을 때도 같은 깊이로 읽힙니다. 문서가 직접 "기본값은 high"라고 쓴 문장은 없으니, 기본 동작을 꼭 알아야 한다면 직접 호출해 확인하세요.

## 생각 과정을 받아 보고 비용을 읽는 법

기본 응답은 최종 답변만 data.message.content로 돌려줍니다. include_reasoning=true를 보내면 생각 과정이 data.message.reasoning_content에 함께 옵니다(기본 false). 비용과 관련된 규칙은 세 가지입니다.

| 항목 | 문서 내용 |
|---|---|
| 생각에 쓴 토큰 | data.usage.completion_tokens에 포함되어 출력 단가로 계산 |
| 생각 몫만 따로 보기 | data.usage.reasoning_tokens |
| 권장 | 깊게 생각할수록 출력이 길어지니 max_tokens를 넉넉히 둠 |

문서의 예시 3은 max_tokens=32768을 쓰고, 예시 2도 넉넉한 max_tokens를 두라고 합니다. 반대로 비용을 줄이고 싶을 때는 생각을 끄거나(thinking=false) 깊이를 낮추는(low) 쪽이 문서에서 읽히는 방법입니다. 같은 문서의 오류 표에는 402일 때 "max_tokens를 낮추세요"라는 대처도 있으므로, 상한을 너무 높게 잡으면 동시 요청에서 잔액 확인에 걸릴 수 있습니다.

## 호출 예시 네 가지

아래 예시는 문서 사용 예시의 파라미터로 만든 것이며 에이픽 제공 코드가 아닙니다. 키는 YOUR_API_KEY로 적었습니다.

예시 1. 빠른 분류(생각 없이).

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/chat' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'model=deepseek-flash' \
  --form-string 'speed=fast' \
  --form-string 'content=이 문의를 배송·환불·기타 중 하나로 분류해 줘: 상자가 찢어져서 왔어요.'
```

예시 2. 어려운 문제를 깊게.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/chat' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'model=deepseek-pro' \
  --form-string 'speed=slow' \
  --form-string 'content=연 4.5% 복리로 1,000만 원을 7년 맡기면 얼마가 되는지 계산 과정과 함께 알려 줘.'
```

예시 3. 최대 깊이와 생각 과정 받기.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/chat' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'model=deepseek-pro' \
  --form-string 'thinking_effort=max' \
  --form-string 'include_reasoning=true' \
  --form-string 'max_tokens=32768' \
  --form-string 'content=1부터 100까지 자연수 중 3이나 5의 배수의 합을 구하고 검산해 줘.'
```

이때 최종 답변은 data.message.content, 생각 과정은 data.message.reasoning_content, 생각 토큰은 data.usage.reasoning_tokens에서 읽습니다. 문서 원본 예시에는 speed=fast도 함께 들어 있는데, 위의 우선순위 규칙에 따라 thinking_effort가 speed보다 우선하므로 위 예에서는 생략했습니다.

예시 4. 정해진 규칙으로 상담하기.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/chat' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'model=deepseek-flash' \
  --form-string 'speed=fast' \
  --form-string 'system=당신은 쇼핑몰 상담원입니다. 환불은 7일 이내, 사용한 상품은 불가, 배송비는 고객 부담입니다.' \
  --form-string 'content=어제 받은 신발이 작아요. 환불되나요?'
```

답이 system의 규칙(7일 이내, 사용품 불가)을 따르는지 data.message.content로 확인하라고 문서가 안내합니다. 규칙을 따르는지는 호출한 쪽이 점검해야 하며, 문서는 따르는 정도를 약속하지 않습니다.

![DeepSeek Flash·Pro API 요청 예제 화면](images/g-deepseek-thinking-mode-api/03.png)

*스크롤한 아래쪽 화면에서 요청 예제와 파라미터 영역이 이어져요.*

## 요금: 토큰 단가 기준, 시간대와 무관

입력·출력 토큰 수에 모델별 1M 토큰당 단가를 곱해 정산하고, 요청 합계를 포인트 단위로 올림합니다. 문서는 시간대나 반복 입력과 관계없이 같은 단가라고 밝힙니다. 요청당 기본요금 5P가 최소액입니다. 대화 세션의 생성·조회·보관은 무료입니다. 문서 응답 예시(deepseek-flash)는 prompt_tokens 1240, completion_tokens 58, total_tokens 1298이고 api.cost는 5, api.ms는 1830이었습니다. 계산액이 5P에 못 미쳐도 5P가 차감되는 구조로 읽힙니다.

잔액·이용 조건에서 확인할 점도 있습니다. 요금 영역에는 "최소 1회 결제 후 충전 포인트로 이용할 수 있습니다(무료 포인트 제외)"라고 적혀 있고, 인증·포인트 오류 표에는 "무료 포인트로 사용할 수 없는 서비스입니다"(HTTP 200) 행이 있습니다. 가입 시 무료 포인트로 시험해 보려는 경우 이 조건을 먼저 확인해야 합니다.

## 대화 세션과 함께 쓰기

session_id를 보내면 이번 턴의 새 메시지만 보내도 앞선 대화가 이어집니다. 응답의 data.session에는 session_id·saved·message_count·expires_at가 담긴다고 필드 표에 적혀 있습니다. 세션 보관 한도와 경로는 대화 세션 관리 API 문서에서 다루며, 이 문서에서는 DeepSeek 모델과 함께 쓸 수 있다는 점만 확인됩니다. 세션을 쓰지 않으면 앱이 기록을 보관하고 매 요청에 messages로 보내는 방식이 그대로입니다.

## 오류와 대처

| HTTP | data.msg | 대처 |
|---|---|---|
| 400 | unsupported model (text-generation 카탈로그 외) | deepseek-flash·deepseek-pro 철자를 확인 |
| 400 | unsupported speed | fast·medium·slow(또는 한글 값)만 사용 |
| 400 | thinking_effort는 'low' / 'high' / 'max'만 허용 | thinking은 true·false, thinking_effort는 low·high·max. thinking=false와 함께 보낼 수 없음 |
| 402 | 잔액 부족 | 충전하거나 max_tokens를 낮춤. 동시 요청은 예상 최대 금액을 함께 확인 |
| 404 | 세션을 찾을 수 없습니다 | 만료·삭제된 세션이므로 새 세션 생성 |
| 409 | 이 세션은 다른 요청을 처리하는 중입니다 | 앞 요청이 끝난 뒤 전송 |
| 503 | 현재 이용 요금 확인이 어렵습니다 | 잠시 후 다시 요청 |
| 502 | 외부 처리 서비스 응답 오류 | data.retryable이 true면 잠시 뒤 한 번만 재전송 |

실패한 요청은 api.cost가 0이며 차감이 없다고 합니다. 인증 오류(401)와 폼 입력 오류(400·413)는 다른 LLM 문서와 같은 표를 씁니다.

## 문서에서 어긋나 보이는 부분

- 모델 ID 표기: 이 문서는 deepseek-flash·deepseek-pro라고 쓰지만, LLM 채팅 API 레퍼런스의 예시 5는 deepseek-ai/DeepSeek-V4-Pro를 씁니다. 같은 모델의 다른 표기인지는 적혀 있지 않으므로 models 경로나 카탈로그의 id를 그대로 쓰세요.
- 응답 예시의 usage에는 reasoning_tokens가 없습니다. 생각 모드를 켠 응답에서 따로 보인다고 본문 설명이 말합니다.
- 요금의 "최소 1회 결제" 조건은 개발가이드마다 적힌 곳이 다릅니다.

## 활용 장면 (기획 예시)

- 고객 문의 분류: deepseek-flash에 speed=fast와 짧은 system(분류 기준)을 붙여 대량 처리합니다. 문서의 "이런 곳에서 많이 씁니다"에 고객 문의 자동 분류, 상품 설명 초안 작성, 문서 요약 파이프라인이 적혀 있습니다.
- 정책 해석 검토: deepseek-pro에 speed=slow와 넉넉한 max_tokens를 두고, 결론과 계산 과정을 함께 받습니다.
- 품질 점검: include_reasoning=true로 생각 과정을 받아 두고 사람이 검토합니다.

실제 정확도나 처리 시간 개선을 말하는 것이 아니라 문서의 설정을 장면에 맞춰 본 기획 예시입니다. 법률·세무·의료 판단은 전문가 영역이므로 모델 답변을 최종 근거로 쓰지 마세요.

![DeepSeek Flash·Pro API 핵심 숫자](images/g-deepseek-thinking-mode-api/04.png)

*컨텍스트 길이, 최소 요금, 세션 요금, 파라미터 수를 네 칸으로 정리했어요.*

## 호출 전 체크

![DeepSeek Flash·Pro API 호출 전 체크](images/g-deepseek-thinking-mode-api/05.png)

*생각 모드를 쓸 때 놓치기 쉬운 다섯 가지 규칙이에요.*

## 자주 묻는 질문

**Q. 생각 모드를 끄려면?**
A. thinking=false를 보냅니다. 문서의 표에서는 thinking=false와 speed=fast 조합이 생각 단계 없이 바로 답하는 설정입니다. 단 thinking=false와 thinking_effort는 함께 보낼 수 없습니다.

**Q. 이미지 질문은 어느 모델인가요?**
A. 문서상 deepseek-flash가 이미지 입력을 받고, deepseek-pro는 텍스트 전용입니다.

**Q. 생각 과정까지 비용에 들어가나요?**
A. 생각에 쓴 토큰은 completion_tokens에 포함되어 출력 단가로 계산됩니다. reasoning_content를 받지 않아도(include_reasoning=false) 생각 토큰이 계산에서 빠진다는 설명은 문서에 없습니다.

**Q. 단가는 어디서 보나요?**
A. 모델 카탈로그에서 family=deepseek로 조회합니다. 2026-11-30 기준 이 문서에는 단가 숫자가 적혀 있지 않습니다.

## 마무리

DeepSeek Flash·Pro API는 model 값과 생각 모드(thinking, thinking_effort, speed), 그리고 max_tokens 세 가지로 속도와 비용을 조절하는 구조입니다. 분류·대량 처리는 flash와 fast, 정확도가 중요한 계산·검토는 pro와 slow 이상으로 시작하고, api.cost와 reasoning_tokens를 보며 조정하세요. 원문은 [에이픽 DeepSeek 대화 API 개발가이드](https://apick.app/dev_guide/llm_deepseek)에서 확인할 수 있습니다.

#에이픽 #apick #DeepSeekAPI #deepseekflash #deepseekpro #생각모드 #thinkingeffort #개발가이드
