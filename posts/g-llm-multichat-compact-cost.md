---
id: apick-20261130-g-llm-multichat-compact-cost
title: LLM 멀티챗 구현, compact 3가지와 window_pairs 5·10·20 기준 #에이픽 #LLM멀티챗 #멀티턴대화
labels: [LLM 멀티챗, 멀티턴 대화 API, 대화 기록 관리, 에이픽, compacted_messages, window_pairs, 대화 기록 compact, 입력 토큰 관리, sliding_window, relevance]
status: ready
---
LLM 멀티챗을 구현할 때 가장 먼저 계산하게 되는 것은 대화가 길어질수록 매 요청에 보내는 기록이 커진다는 사실입니다. 에이픽 개발가이드의 'LLM 멀티챗 가이드'는 이전 대화를 이어 가며 질문하는 방법을 설명하고, 대화 기록이 저장되지 않으므로 앱이 기록을 보관하고 매 요청에 messages로 함께 보내라고 안내합니다. 이 글은 같은 문서에서 기록을 이어 붙이는 순서와 compact 옵션별 범위, window_pairs 고르는 기준, 실패했을 때 기록 처리에 초점을 맞춥니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리한 설명서입니다. 직접 구현해 본 후기가 아니며, 숫자 계산은 문서의 규칙을 적용한 예시임을 표시했습니다. 원문은 [LLM 멀티챗 가이드](https://apick.app/dev_guide/llm_multichat)입니다.

![LLM 멀티챗 가이드 문서 첫 화면](images/g-llm-multichat-compact-cost/01.png)

*LLM 멀티챗 가이드 첫 화면에서 호출 주소와 사용 상황 표를 볼 수 있어요.*

## LLM 멀티챗이 필요한 상황

문서는 이전 대화가 필요한 이유를 상황별로 나열합니다.

| 상황 | 이전 대화가 필요한 이유 |
|---|---|
| 코드 설명, 수정 요청, 다시 설명 | 앞에서 보여 준 코드와 피드백을 알아야 함 |
| 번역 후 "좀 더 공손하게" 같은 수정 | 원문과 첫 번역이 맥락 |
| 여행·운동·학습 계획 세우기 | 앞에서 고른 조건을 반영해 다음을 제안 |
| 문서 하나를 두고 여러 번 질문 | 첫 메시지에 넣은 문서를 계속 참고 |

역할·말투·회사 정책처럼 매번 같은 배경지식이 필요하면 챗봇 구축·에이전트 구축 가이드를 함께 보라고 합니다. 이 글은 그 방향이 아니라, 대화 기록의 크기와 비용 쪽을 다룹니다. 호출 경로는 POST https://apick.app/rest/llm/chat 하나이고 인증은 Bearer 키, 요청은 form-data, 응답은 JSON 또는 SSE이며 요금은 모델별 가격표를 참고하고 요청당 기본 5P입니다.

## 기록을 이어 붙이는 4단계

문서의 순서는 단순합니다.

| 단계 | 할 일 |
|---|---|
| 1 | 앱에 사용자별 대화 기록(빈 목록)을 만듭니다 |
| 2 | 기록 끝에 새 user 메시지를 붙여 전체를 messages[0]부터 순서대로 보냅니다 |
| 3 | 응답의 data.compacted_messages로 기록을 통째로 바꿉니다. 이번 답변은 이미 끝에 붙어 있습니다 |
| 4 | 다음 질문에서 2~3단계를 반복합니다 |

여기서 문서가 가장 강조하는 주의점은 "받은 답변(data.message)을 기록에 직접 붙이지 말라"는 것입니다. compact로 앞부분이 줄었을 때 앱의 기록과 실제로 보낸 기록이 어긋나기 때문입니다. compacted_messages 맨 앞에는 system 메시지가 들어 있으니 그대로 다시 보내면 됩니다. 문서의 응답 예시는 compacted_messages가 5개(system, user, assistant, user, assistant)였고, 다음 질문을 보낼 때는 이 5개를 messages[0]~messages[4]로, 새 질문을 messages[5]로 보내라고 설명합니다.

![LLM 멀티챗 기록을 이어 붙이는 순서](images/g-llm-multichat-compact-cost/02.png)

*빈 기록에서 시작해 compacted_messages로 교체하는 반복 흐름이에요.*

## compact 세 가지가 보내는 범위

문서는 compact[strategy]별로 모델에 보내는 범위와 compacted_messages에 남는 범위를 따로 적습니다.

| 값 | 모델에 보내는 범위 | compacted_messages에 남는 범위 | 추천 상황 |
|---|---|---|---|
| none | 보낸 기록 전체 | 보낸 기록 전체 + 이번 답변 | 짧은 대화 |
| sliding_window | system 메시지 + 최근 window_pairs쌍 | 모델에 보낸 범위 + 이번 답변 | 최근 대화만 중요할 때 |
| relevance | system + 최근 2쌍 + 지금 질문에 필요한 이전 쌍(합계 window_pairs쌍 이내) | system + 최근 50쌍 + 이번 답변 | 앞에서 말한 이름·조건·숫자를 다시 묻는 긴 상담 |

두 가지 차이를 눈여겨볼 만합니다. sliding_window는 모델에 보낸 범위가 곧 남는 범위라서 오래된 대화가 기록에서도 사라집니다. 반면 relevance는 모델에 보내는 것은 줄이되 compacted_messages에는 최근 50쌍까지 남깁니다. 다음 질문에서 다시 고를 수 있게 하기 위해서라고 레퍼런스 문서가 설명합니다. 레퍼런스에는 relevance에서 이전 대화를 고르는 데 쓴 사용량도 같은 요청에 합산된다는 문장도 있습니다. 즉 relevance는 입력을 줄이는 대신 고르는 작업의 토큰이 더해지는 구조입니다. 이 합산 규모가 얼마인지는 문서에 적혀 있지 않으니 api.cost로 직접 확인해야 합니다.

![LLM 멀티챗 compact 전략 범위 비교](images/g-llm-multichat-compact-cost/03.png)

*none, sliding_window, relevance가 모델에 보내는 범위를 비교했어요.*

## window_pairs는 5, 10, 20 중에서

window_pairs는 모델에 보낼 대화쌍 수이며 최소 1, 기본 10입니다. 문서의 권장은 아래와 같습니다.

| 대화 성격 | 권장 window_pairs |
|---|---|
| 최근 2~3턴만 중요 | 5 |
| 일반 대화 | 10 |
| 긴 상담·튜터링 | 20 |

값이 클수록 맥락을 많이 기억하지만 입력 토큰이 늘어납니다. 사용량은 응답의 data.usage.prompt_tokens로 확인하라고 합니다.

![LLM 멀티챗 window_pairs 권장값](images/g-llm-multichat-compact-cost/04.png)

*문서가 권하는 대화쌍 수와 relevance가 남기는 기록 범위예요.*

## 쌓인 대화가 30쌍일 때의 메시지 수 (계산 예시)

문서의 규칙을 적용해 메시지 개수만 계산해 본 예시입니다. 토큰 수나 금액은 모델과 문장에 따라 달라 문서에서 계산할 수 없으므로 개수까지만 셉니다. 대화쌍은 user와 assistant 메시지 한 쌍이며, 30쌍이면 메시지 60개(+system 1개)라고 가정합니다.

| 설정 | 모델에 보내는 메시지 수(계산) | 근거 |
|---|---|---|
| none | 최대 60개 + system | 보낸 기록 전체 |
| sliding_window, window_pairs=5 | 10개 + system | 최근 5쌍 |
| sliding_window, window_pairs=10 | 20개 + system | 최근 10쌍 |
| relevance, window_pairs=4 | 최대 8개 + system | 최근 2쌍 + 필요한 이전 쌍, 합계 4쌍 이내 |

이 표는 개수의 상한만 보여 줍니다. relevance는 "필요한 이전 쌍"을 고르므로 4쌍보다 적게 보낼 수도 있습니다. 실제 입력 토큰은 항상 data.usage.prompt_tokens로 확인하세요. 문서의 응답 예시에서는 짧은 3턴 대화가 prompt_tokens 98, completion_tokens 12, total_tokens 110이었고 api.cost는 5였습니다.

## 호출 예시: 네 가지 장면

문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 키는 YOUR_API_KEY입니다.

이어 묻기(세 번째 메시지).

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

최근 5쌍만 보내기. 위 요청에 아래 두 줄을 더합니다.

```bash
  --form-string 'compact[strategy]=sliding_window' \
  --form-string 'compact[window_pairs]=5'
```

앞에서 말한 내용을 다시 찾는 긴 상담. 문서는 모델을 meta-llama/Llama-3.3-70B-Instruct-Turbo로 바꾸고 아래 두 줄을 씁니다.

```bash
  --form-string 'compact[strategy]=relevance' \
  --form-string 'compact[window_pairs]=4'
```

첫 메시지에 지시문 넣기. system 메시지를 messages[0]에 직접 넣어 대화 전체의 말투를 정합니다.

```bash
  --form-string 'messages[0][role]=system' \
  --form-string 'messages[0][content]=당신은 존댓말로 짧게 답하는 영어 회화 선생님입니다.' \
  --form-string 'messages[1][role]=user' \
  --form-string 'messages[1][content]="오랜만이야"를 영어로 어떻게 말해?'
```

마지막 예에서는 data.compacted_messages[0]에 보낸 system 메시지가 그대로 남아 있는지 확인하라고 문서가 안내합니다. 각 예시에서 확인할 값은 sliding_window 때 data.usage.prompt_tokens가 줄었는지, 그리고 data.compacted_messages가 최근 5쌍으로 줄어 있으니 그대로 다음 요청에 쓰는 것입니다.

![LLM 멀티챗 요청 예제와 파라미터 화면](images/g-llm-multichat-compact-cost/05.png)

*스크롤한 아래쪽 화면에서 요청 예제와 파라미터 영역이 이어져요.*

## 요청이 실패했을 때 기록은

문서의 FAQ는 실패한 요청의 user 메시지를 기록에 반영하지 말고, 이전 compacted_messages에 다시 붙여 보내라고 합니다. 오류별 후속 조치는 다음과 같습니다.

| 오류 | 문서의 안내 |
|---|---|
| 400 | 입력을 고친 뒤 다시 보냄 |
| 402 | 잔액을 고친 뒤 다시 보냄 |
| 502 | data.retryable이 true일 때만 한 번 다시 보냄 |

기록을 먼저 갱신하고 요청하는 구조라면 실패 때 되돌릴 수 있게 "응답을 받은 뒤에만 기록을 교체"하도록 짜는 것이 문서 순서(3단계)와 맞습니다. 이 단락의 마지막 문장은 문서 순서에서 이어진 구현 제안입니다. 오류 코드 전체와 재시도 정책은 별도 글(LLM 채팅 API 오류 처리)에서 다룹니다.

## 사용자별 기록, 새로고침, 아주 긴 대화

FAQ에서 구현에 바로 쓸 수 있는 답을 모으면 다음과 같습니다.

| 질문 | 문서의 답 |
|---|---|
| 새로고침해도 대화를 유지하려면 | 앱의 저장소(브라우저 저장소나 앱 DB)에 compacted_messages를 저장해 두고 다음 요청에 보냄 |
| 여러 사용자를 동시에 응대하려면 | 사용자마다 기록을 따로 보관. 한 사용자의 기록을 다른 사용자 요청에 섞지 않음 |
| 대화가 아주 길어지면 | 앞부분을 대화 API로 따로 요약한 뒤, 요약문을 system 메시지로 넣고 오래된 메시지를 빼서 보냄 |
| 같은 질문에 같은 답을 받으려면 | temperature를 0.1~0.2로 낮춤. 그래도 완전히 같은 답은 아닐 수 있음 |

레퍼런스 문서에는 "요약해서 줄이는 방식은 없다"는 문장이 있습니다. 즉 compact 옵션에는 요약 방식이 없고, 요약이 필요하면 앱이 별도 호출로 처리해야 합니다. 개인정보가 담긴 대화를 저장할 때는 저장 위치와 보관 기간을 서비스 정책에 맞게 정하세요. 문서가 정한 부분은 아닙니다. 서버에 대화를 맡기는 방법은 대화 세션 관리 API 문서에서 따로 다룹니다.

## 문서에서 확인되지 않은 부분

- compact 옵션이 입력 토큰을 얼마나 줄이는지에 대한 수치는 없습니다.
- relevance가 "필요한 이전 쌍"을 고르는 기준(알고리즘)은 설명되어 있지 않습니다.
- 한 요청에 보낼 수 있는 messages 개수의 상한은 이 문서에 적혀 있지 않습니다.
- 파라미터 표에는 relevance가 "검색어와의 관련도가 높은 순서로 정렬"하는 일반 설명이 붙어 있어 대화 맥락 설명과 표현이 다릅니다. 본문(알아둘 점 표)의 설명을 기준으로 읽는 편이 안전합니다.

## 자주 묻는 질문

**Q. 대화 기록은 에이픽이 보관해 주나요?**
A. 이 문서에서는 저장되지 않는다고 합니다. 서버에 맡기려면 session_id를 쓰는 대화 세션 관리 API를 보세요.

**Q. 답변을 직접 기록에 붙이면 안 되는 이유는?**
A. compact로 앞부분이 줄었을 때 앱의 기록과 실제로 보낸 기록이 어긋나기 때문입니다.

**Q. window_pairs 기본값은?**
A. 10이며 최소 1입니다.

**Q. 멀티챗 요금은 어떻게 되나요?**
A. 2026-11-30 기준 모델별 가격표를 참고하며 요청당 기본 5P입니다. 입력 토큰이 늘수록 비용도 늘기 때문에 data.usage.prompt_tokens와 api.cost를 함께 기록하세요.

## 마무리

LLM 멀티챗 구현은 compacted_messages를 통째로 교체하고, 기록 길이는 compact와 window_pairs로 관리하는 것으로 요약됩니다. 대화 성격에 따라 5, 10, 20 중 하나로 시작하고 prompt_tokens가 의도대로 줄었는지 확인하세요. 원문은 [에이픽 LLM 멀티챗 가이드](https://apick.app/dev_guide/llm_multichat)에서 볼 수 있습니다.

#에이픽 #apick #LLM멀티챗 #멀티턴대화 #compactedmessages #windowpairs #입력토큰 #개발가이드
