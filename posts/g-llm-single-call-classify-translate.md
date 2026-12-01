---
id: apick-20261130-g-llm-single-call-classify-translate
title: LLM 단발 호출 가이드, 감성 분류·번역·값 추출 system 문구 #에이픽 #LLM단발호출 #LLMAPI
labels: [LLM 단발 호출, LLM API 호출 방법, 리뷰 감성 분류, 에이픽, 리뷰 감성 분류 API, LLM 번역 API, LLM JSON 출력, 값 추출 LLM, LLM API 오류 처리, apick]
status: ready
---
LLM 단발 호출은 질문 하나를 보내고 답 하나를 받는 가장 단순한 사용 방식입니다. 리뷰 한 건을 분류하거나 문장 하나를 번역하는 일처럼 이전 대화를 기억할 필요가 없다면 model과 content만 보내면 됩니다. 이 글은 에이픽 개발가이드 'LLM 단발 호출 가이드'가 안내하는 system 문구, 함께 보낼 값, 실패 처리 규칙을 정리해, 건별 자동화에 어떻게 붙일지 살펴봅니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리한 설명서이며 실제 호출 결과를 담은 후기가 아닙니다. 문서에 없는 내용은 없다고 밝혔습니다. 원문은 [에이픽 LLM 단발 호출 가이드](https://apick.app/dev_guide/llm_single)에서 볼 수 있습니다.

![LLM 단발 호출 가이드 문서 첫 화면](images/g-llm-single-call-classify-translate/01.png)

*개발가이드 첫 화면에서 단발 호출 소개와 요금 요약을 볼 수 있어요.*

## LLM 단발 호출이 맞는 상황

문서는 단발 호출이 맞는 상황을 네 가지로 듭니다. 공통점은 건마다 독립적이어서 앞 건의 맥락이 필요 없다는 점입니다.

| 상황 | 단발 호출이 맞는 이유(문서) |
|---|---|
| 상품 설명·이메일 본문 자동 작성 | 건마다 독립적으로 만들면 됨 |
| 리뷰·댓글 감성 분류, 문의 유형 분류 | 한 건씩 판단하며 앞 건의 맥락이 필요 없음 |
| 문장 번역·요약 | 원문과 결과가 한 번에 끝남 |
| 문장에서 이름·날짜·금액 같은 값 뽑기 | 정해진 형식으로 한 번 답하면 됨 |

반대로 앞선 대화를 이어 가야 하면 '멀티챗 가이드', 말투와 역할이 정해진 챗봇은 '챗봇 구축 가이드'를 보라고 문서가 구분해 줍니다. 즉 단발 호출은 대화 기록(messages)이나 compact 옵션 없이 쓰는 최소 형태입니다.

## 호출 개요와 필수 파라미터

| 항목 | 값 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/llm/chat |
| 인증 | Authorization: Bearer 키 |
| 요청 형식 | multipart/form-data |
| 응답 | JSON, stream=true이면 SSE |
| 요금 | 모델별 가격표 참고, 요청당 기본 5P |

요청 파라미터는 22개로 표시되고 필수는 2개입니다.

| 이름 | 필수 | 설명(문서 기준) |
|---|---|---|
| model | 필수 | 모델 id. 모델 목록 Tool로 조회, 예시로 openai/gpt-oss-120b 형태 |
| content | 필수 | 사용자 메시지 한 건을 보내는 간편 형태. messages와 둘 중 하나는 필수 |
| system | 선택 | 역할·페르소나·정책·배경지식. 미지정 시 기본 한국어 어시스턴트 프롬프트 적용 |
| temperature | 선택 | 0.0~2.0, 낮을수록 재현성 |
| max_tokens | 선택 | 응답 최대 토큰. 미지정 시 모델 컨텍스트 기반 안전 상한 |
| speed | 선택 | fast·medium·slow. 추론 특화 모델에서 효과가 큼 |

전체 입력 항목은 문서의 '대화 API 레퍼런스'에 있고, 단발 호출 문서에서는 `data.compacted_messages`를 쓰지 않아도 된다고 안내합니다. 답변은 `data.message.content`, 차감 포인트는 `api.cost`입니다.

![LLM 단발 호출이 맞는 상황 4가지](images/g-llm-single-call-classify-translate/02.png)

*건마다 독립적인 작업이 단발 호출에 어울려요.*

## system 한 줄로 답 모양 정하기

단발 호출에서도 system 한 줄로 답의 형식과 길이를 고정할 수 있습니다. 문서는 아래 지시문을 그대로 넣어 시작해 보라고 제안합니다.

| 목적 | system 지시문(문서) | 함께 보낼 값 |
|---|---|---|
| JSON으로 분류 | 사용자 문장의 감성을 분류, JSON만 출력, 설명 금지, sentiment는 positive·negative·neutral, confidence는 0.0~1.0 | temperature=0.1, max_tokens=64 |
| 짧은 답 | 답은 1문장, 50자 이내 | max_tokens=80 |
| 번역 | 자연스러운 영어로 번역, 번역문만 출력하고 원문이나 설명을 덧붙이지 않기 | temperature=0.3 |
| 값 추출 | 날짜(YYYY-MM-DD)와 금액(숫자)만 뽑아 {"date":"","amount":0} JSON으로 출력, 없으면 null | temperature=0.1 |

JSON을 받을 때는 `data.message.content`에서 첫 `{`부터 마지막 `}`까지만 잘라 파싱하면 앞뒤에 문장이 붙어도 읽을 수 있다는 팁이 붙어 있습니다.

![LLM 단발 호출 system 문구와 파라미터 조합](images/g-llm-single-call-classify-translate/04.png)

*목적별로 system 문구와 설정값을 한눈에 비교했어요.*

## 호출 예시 1: 리뷰 감성을 JSON으로 분류

키는 `YOUR_API_KEY`로 표기했습니다. 파라미터는 문서 예시 1과 같습니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/chat' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'model=meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo' \
  --form-string 'system=사용자 문장의 감성을 분류합니다. 다음 JSON만 출력하세요. 설명 금지. {"sentiment":"positive|negative|neutral","confidence":0.0~1.0}' \
  --form-string 'content=이 상품 정말 최고예요! 배송도 빨랐어요.' \
  --form-string 'temperature=0.1' \
  --form-string 'max_tokens=64'
```

문서의 예시 응답에서는 답변이 `{"sentiment":"positive","confidence":0.95}`, 사용량이 입력 74·출력 14·합계 88 토큰, `api.cost`가 5, `api.ms`가 640으로 적혀 있습니다. 정적 연동 예시이며 실제 계정을 조회한 값이 아닙니다. 읽기에 실패하면 같은 요청을 한 번 더 보내거나 수동 확인 목록으로 넘기라는 처리 방법도 문서에 있습니다.

## 호출 예시 2·3: 번역과 짧은 답

번역은 system에 "번역문만 출력"을 지시하고 temperature=0.3을 붙입니다. 문서의 입력 문장은 '배송이 정말 빠르네요!'이며, 번역문은 `data.message.content`에 담깁니다.

짧은 답은 문장 수 지시와 max_tokens를 함께 씁니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/chat' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'model=meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo' \
  --form-string 'system=답은 반드시 1문장, 50자 이내로 작성하세요.' \
  --form-string 'content=하늘이 파란 이유를 설명해 줘.' \
  --form-string 'max_tokens=80' \
  --form-string 'speed=fast'
```

문서는 `data.usage.completion_tokens`가 작을수록 비용이 줄어든다고 설명합니다. 다만 요금 항목은 "모델별 가격표 참고, 요청당 기본 5P"로 되어 있고, 토큰 수와 5P의 관계는 이 문서에 자세히 적혀 있지 않으므로 실제 차감액은 `api.cost`로 확인해야 합니다.

![LLM 단발 호출 요청 예제와 응답 화면](images/g-llm-single-call-classify-translate/03.png)

*스크롤한 아래쪽 화면에서 요청 예제와 응답 예시 영역이 이어져요.*

## 실패 처리: 400·402·502

문서가 앱에서 할 일로 정리한 표입니다.

| HTTP | 뜻 | 앱에서 할 일 |
|---|---|---|
| 400 | 입력 오류(모델 ID, 빈 질문 등) | 다시 보내지 말고 data.msg·data.hint를 보고 입력을 고침 |
| 402 | 잔액 부족 | 충전 안내 표시 |
| 502 | 일시적 처리 실패 | data.retryable이 true면 1~2초 뒤 한 번만 재전송 |

실패한 요청은 요금이 차감되지 않습니다(`api.cost` 0). 추론 모델이나 긴 답변은 몇 분이 걸릴 수 있으니 클라이언트 시간 제한을 넉넉히, 최대 10분까지 두라고 안내합니다. 오류 코드 표에는 인증·포인트 오류(401·200·424)와 폼 입력 오류(FORM_DATA_INVALID 등 400·413)도 있고, HTTP 200이어도 `result.error`가 있으면 실패로 보라고 합니다.

![LLM 단발 호출 실패 처리 순서](images/g-llm-single-call-classify-translate/05.png)

*실패 코드별 대응을 순서대로 정리했어요.*

## 건별 자동화 설계 메모(기획 예시)

아래는 문서의 내용을 건별 처리에 적용한 기획 예시이며 실제 사례가 아닙니다.

1. 리뷰 1,000건 분류: 건마다 한 번씩 호출하고, JSON 파싱에 실패한 건만 한 번 더 보내거나 수동 확인 목록으로 보냅니다.
2. 기본 단가로만 단순 계산하면 요청당 기본 5P 기준으로 1,000건은 5,000P입니다. 에이픽 모델 목록 문서에는 1포인트가 1원(부가세 별도)이라고 적혀 있습니다. 다만 모델과 토큰량에 따라 달라질 수 있으니 처음에는 소량으로 `api.cost`를 확인하세요.
3. 한 건의 입력은 서로 섞지 않습니다. 단발 호출은 앞 건을 기억하지 않으므로 건마다 system과 content를 모두 보내면 됩니다.
4. 응답이 오기까지 시간이 걸릴 수 있어 작업 큐에서 호출하고, 시간 제한을 넉넉히 둡니다.

## 단발 호출과 다른 가이드 고르기

| 하고 싶은 일 | 볼 가이드 |
|---|---|
| 한 건씩 독립 처리 | 단발 호출(이 글) |
| 앞 대화를 기억하는 대화 | 멀티챗 가이드 |
| 역할·말투가 정해진 챗봇 | 챗봇 구축 가이드 |
| 정책·출력 형식·거절 규칙을 지키는 비서 | 에이전트 구축 가이드 |
| 어떤 모델을 쓸지 | 모델 카탈로그·가격·컨텍스트 |

## 자주 묻는 질문

**Q. content와 messages를 같이 보내면요?**
A. 문서에는 둘 중 하나는 필수이고 동시에 지정하면 messages가 우선한다고 적혀 있습니다.

**Q. system을 안 보내도 되나요?**
A. 선택 항목이며 미지정 시 기본 한국어 어시스턴트 프롬프트가 적용됩니다. 형식을 고정하려면 보내는 편이 문서의 예시와 같습니다.

**Q. 스트리밍도 되나요?**
A. stream=true를 보내면 SSE로 받습니다. 다만 글자 단위가 아니라 정리된 생성문을 전송하며 토큰별 즉시 전송을 보장하지 않는다고 적혀 있습니다.

**Q. 요금은 얼마인가요?**
A. 2026-11-30 공개 화면 기준 모델별 가격표를 참고하며 요청당 기본 5P입니다. 실패한 요청은 차감되지 않습니다.

## 마무리

LLM 단발 호출은 model과 content, 필요하면 system·temperature·max_tokens만으로 끝나는 방식입니다. 분류·번역·값 추출처럼 결과 형식이 정해진 일은 system 한 줄과 낮은 temperature가 문서의 기본 조합입니다. 자세한 항목은 [에이픽 개발가이드](https://apick.app/dev_guide/llm_single)에서 확인하세요.

#에이픽 #apick #LLM단발호출 #LLMAPI호출 #감성분류API #LLM번역 #JSON출력 #개발가이드
