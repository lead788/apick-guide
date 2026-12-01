---
id: apick-20261130-g-document-review-api
title: 문서 검토 API, 제출 전 빠진 항목·표현 점검하는 방법 #에이픽 #문서검토API #문서점검
labels: [문서 검토 API, 문서 점검 API, 제출 전 문서 점검, 에이픽, 문서 오류 검토, 계약서 표현 검토, document_review, document_verify 차이, 에이픽 문서 API, apick 문서 검토]
status: ready
---
제출 문서에 필수 항목이 빠지거나 어색한 표현이 남아 있으면 되돌려 받는 일이 생깁니다. 문서 검토 API는 그런 문서를 보내기 전에 입력 오류와 확인할 문장을 표시해 주는 경로로, 에이픽의 `document_review`는 요청 하나에 20P입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했으며, 파라미터가 둘뿐인 이 API가 무엇을 해 주고 무엇은 해 주지 않는지, 이웃 API인 `document_verify`와 어떻게 다른지를 문서에 적힌 범위에서 설명합니다.

![문서 검토 API 개발가이드 상단 화면, 20P 요금 표시](images/g-document-review-api/01.png)

*문서 검토 개발가이드 상단에는 POST 주소와 Bearer 키 인증, JSON 응답, 요금 20P가 표시됩니다.*

## 문서 검토 API가 하는 일과 하지 않는 일

문서는 이 API를 이렇게 소개합니다. "문서의 입력 오류와 확인할 문장을 검토합니다. 외부 사실을 검증했다고 보장하지 않습니다." 도입 문구는 "본문과 항목을 대조해 빠진 부분과 고칠 표현을 미리 표시합니다"입니다.

| 구분 | 문서에 적힌 내용 |
|---|---|
| 하는 일 | 입력 오류 검토, 확인할 문장 표시, 빠진 항목과 고칠 표현 표시 |
| 하지 않는 일 | 외부 사실을 검증했다고 보장하지 않음 |
| 도입 효과 | 빠진 항목을 미리 발견, 부적절한 표현 표시, 제출 전 재작업 감소 |
| 많이 쓰는 곳 | 제출 전 자체 점검, 계약서 표현 검토, 사내 문서 품질 확인 |

핵심은 "점검 표시"와 "사실 확인"을 구분하는 것입니다. 문서 검토는 문서 안의 항목과 표현을 살피는 단계이고, 회사가 실제 존재하는지·금액이 맞는지 같은 외부 사실의 검증은 이 API의 범위가 아니라고 스스로 밝힙니다.

## 호출 개요와 요청 파라미터

[개발가이드의 문서 검토 쪽](https://apick.app/dev_guide/document_review) 기준입니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/document_review |
| 인증 | Bearer 키 |
| 요청 | application/json (요약 칸은 form-data) |
| 응답 | JSON |
| 요금 | 20P |

| 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|
| document | object | 필수 | 검토할 문서 JSON 객체, 하위 항목 이름과 값을 함께 지정 |
| request_id | string | 필수 | 중복 방지 요청 ID, UUID 권장, 같은 요청의 재시도는 같은 값 |

파라미터가 2개이고 둘 다 필수입니다. 문서 JSON은 문서 만들기 API와 같은 `type: doc` 구조를 쓰는 것으로 예제가 보여 줍니다. 눈여겨볼 점은 문서 ID가 아니라 문서 객체를 요청 안에 직접 넣는 방식이라는 것입니다. 예제의 `document`에는 `title`과 `content`가 들어 있고, 문서함에 저장된 문서만 검토할 수 있다는 조건은 문서에 적혀 있지 않습니다.

## 호출 예시: 주간 업무 보고서 검토

문서가 보여 주는 최소 요청은 다음과 같습니다.

```bash
curl --fail-with-body --request POST "https://apick.app/rest/document_review" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header "Content-Type: application/json" \
  --data-binary @document-request.json
```

```json
{"document":{"title":"주간 업무 보고서","content":{"type":"doc","content":[{"type":"paragraph","content":[{"type":"text","text":"이번 주 진행한 업무를 정리합니다."}]}]}},"request_id":"YOUR_REQUEST_ID"}
```

다음 Python 코드는 문서의 파라미터 표를 바탕으로 이 글이 구성한 예시이며, 에이픽 문서의 Python 탭 코드와 다를 수 있습니다. 시간 제한을 두고 실패 응답을 구분합니다.

```python
import os, uuid, requests

payload = {
    "document": {
        "title": "주간 업무 보고서",
        "content": {"type": "doc", "content": [
            {"type": "paragraph", "content": [{"type": "text", "text": "이번 주 진행한 업무를 정리합니다."}]}
        ]},
    },
    "request_id": str(uuid.uuid4()),  # 재시도할 때는 같은 값을 재사용
}

res = requests.post(
    "https://apick.app/rest/document_review",
    headers={"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"},
    json=payload,
    timeout=30,
)
body = res.json()
data, result = body.get("data", {}), body.get("result", {})
if res.status_code != 200 or data.get("success") == 0 or result.get("error"):
    print(res.status_code, data.get("error") or result.get("error"))
```

![문서 검토 API 기능 범위 도해](images/g-document-review-api/02.png)

*검토가 하는 일 세 가지와 하지 않는 일 한 가지를 구분한 도해입니다.*

## 응답: 검토 결과 필드는 문서에 없습니다

"응답 필드" 칸에는 "오른쪽 응답 예시를 확인하세요"라고만 적혀 있고, 공개된 응답 예시는 실패 형태(`data.error`와 `data.success: 0`, `api.cost: 0`) 하나입니다. 빠진 항목 목록이나 고칠 문장 목록이 어떤 필드명·배열 구조로 돌아오는지는 2026-11-30 기준 공개 문서에 적혀 있지 않습니다. 이 글은 필드 이름을 지어내지 않습니다. 화면에 검토 결과를 표시하는 기능을 만들려면 테스트 API로 실제 응답을 먼저 확인하고 연동하세요.

업무 실패 응답에 관한 문서의 안내는 다음과 같습니다.

| 항목 | 내용 |
|---|---|
| 응답 모양 | data.error(사유 문구), data.success=0 |
| HTTP 상태 | 사유에 따라 400·404·408·424 |
| 과금 | api.cost 0, 과금되지 않음 |
| 400 | 값을 고친 뒤 다시 요청 |
| 408·424 | 잠시 후 한 번 다시 시도, 같은 입력의 짧은 간격 자동 반복은 금지 |

## document_verify와 무엇이 다른가

같은 문서 묶음의 `document_verify`는 이름이 비슷하지만 다루는 범위가 다릅니다. 문서가 적은 `document_verify`의 구분은 자료와 일치, 사용자 확인, 공식 근거 확인, 상충, 확인 불가, 최신성 확인 필요입니다. 확인이 어려운 내용은 검증 완료가 아니며, `document_finalize`는 현재 버전의 검증 해시가 일치하고 차단 항목이 없을 때만 확정합니다. 문서를 수정하거나 첨부가 바뀌면 다시 검증해야 합니다.

| 비교 | document_review | document_verify |
|---|---|---|
| 문서에 적힌 성격 | 입력 오류·확인할 문장 검토 | 자료와 일치 여부 등 구분 |
| 외부 사실 | 검증했다고 보장하지 않음 | 공식 근거 확인·확인 불가 등을 구분 |
| 입력 | document 객체 | 이 글에서 다루지 않음 |
| 이 글의 근거 | 이 문서 | 같은 문서 묶음의 공통 안내문 |

verify의 파라미터와 요금은 이 글의 근거 문서에 없으므로 비교표에 적지 않았습니다. 두 단계의 이름과 설명만 구분해 두면 "검토는 표현 점검, 검증은 근거 대조"로 화면 문구를 나눌 수 있습니다. 문서는 현재 공식 요건을 확인하지 못한 문서는 확정이 어렵고, 법적 효력을 자동으로 판단하지 않는다고도 밝힙니다.

![문서 검토 API 알아둘 점 화면, 문서 JSON과 검증 안내](images/g-document-review-api/03.png)

*스크롤한 화면에는 문서 JSON 예시와 문서 검증·확정 규칙 설명이 보입니다.*

## 제출 전 점검 흐름(기획 예시)

아래는 문서에 적힌 용도를 이어 붙인 기획 예시입니다.

1. 사용자가 문서를 다 쓰면 편집 화면의 문서 JSON을 `document`에 담아 검토를 요청합니다.
2. 돌려받은 결과에서 빠진 항목과 고칠 표현을 화면에 표시합니다(필드 구조는 테스트 응답으로 확인).
3. 사용자가 고친 뒤 다시 검토하면 한 번 더 20P가 듭니다. 수정이 잦은 화면이라면 "검토 버튼"을 따로 두어 호출 횟수를 사용자가 정하게 만드는 편이 요금 예측에 유리합니다.
4. 제출 직전에 PDF나 DOCX로 내려받습니다(별도 API).

비용 계산 예시로, 문서 한 건을 평균 2번 검토한다고 가정하면 2 × 20P = 40P이고 하루 50건이면 2,000P입니다. 평균 검토 횟수는 가정일 뿐 실제 값이 아닙니다.

## 구현 전에 확인할 주의사항

- 이 API는 외부 사실을 검증했다고 보장하지 않으므로, 화면에 "검증 완료" 같은 문구를 쓰지 않습니다.
- 계약서처럼 법률 판단이 필요한 문서는 검토 표시와 별개로 전문가 확인이 필요합니다.
- 문서 객체에 개인정보가 들어간다면 서비스의 개인정보 처리 방침과 에이픽 약관 범위를 먼저 확인하세요.
- 인증키는 서버 환경변수에 보관하고 브라우저·앱에는 넣지 않습니다.

![문서 검토 API와 document_verify 차이 비교](images/g-document-review-api/04.png)

*검토는 표현 점검, 검증은 근거 대조라는 문서의 구분을 비교했습니다.*

## 자주 묻는 질문

**Q. 문서를 먼저 문서함에 저장해야 하나요?**
예제는 문서 ID가 아니라 `document` 객체를 직접 보냅니다. 저장 여부 조건은 문서에 적혀 있지 않습니다.

**Q. 검토하면 문서 내용이 사실인지 알려 주나요?**
아니요. 문서는 외부 사실을 검증했다고 보장하지 않는다고 분명히 밝힙니다.

**Q. 실패하면 요금이 드나요?**
업무 실패 응답은 `api.cost`가 0이라 과금되지 않는다고 적혀 있습니다.

**Q. 어떤 문서에 쓰기 좋은가요?**
문서가 꼽은 곳은 제출 전 자체 점검, 계약서 표현 검토, 사내 문서 품질 확인입니다.

![문서 검토 API 제출 전 점검 흐름 도해](images/g-document-review-api/05.png)

*검토 요청에서 파일 내려받기까지 이어지는 다섯 단계 기획 예시입니다.*

## 마무리

`document_review`는 `document`와 `request_id` 두 필수 값으로 입력 오류와 확인할 문장을 점검하는 20P 경로입니다. 결과 필드와 검토 기준의 세부는 공개 문서에 없으니 테스트 응답으로 확인하세요. 가입은 [에이픽 바로가기](https://apick.app)에서, 최신 사양은 [문서 검토 API 개발가이드](https://apick.app/dev_guide/document_review)에서 확인하세요.

#에이픽 #apick #문서검토API #문서점검API #계약서표현검토 #제출전점검 #document_review #개발가이드
