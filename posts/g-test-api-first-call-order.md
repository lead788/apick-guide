---
id: apick-20261130-g-test-api-first-call-order
title: 에이픽 테스트 API, 키 발급 후 처음 호출하는 순서 정리 #에이픽 #테스트API #포인트차감없이호출
labels: [에이픽 테스트 API, 테스트 API, 에이픽 API, API 연동 테스트, 포인트 차감 없이 호출, API 테스트 호출, 에이픽, apick, test_case, API 키 처음 호출]
status: ready
---
API 키를 받았지만 포인트를 충전하기 전이라면, 연동 코드가 제대로 짜였는지 어떻게 확인할 수 있을까요? 에이픽 테스트 API는 호출 주소 끝에 `/test`만 붙이면 포인트 차감 없이 정상 응답과 오류 응답을 고정 값으로 돌려받는 기능입니다. 이 글은 에이픽 개발가이드의 테스트 API 문서에 적힌 범위 안에서, 인증키를 준비한 뒤 처음 호출하는 순서와 응답에서 확인할 값, 문서 안에서 어긋나 보이는 곳, 실제 호출로 넘어가기 전 점검표를 정리합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했으며 직접 호출한 결과는 담지 않았습니다.

![에이픽 테스트 API 개발가이드 첫 화면](images/g-test-api-first-call-order/01.png)

*포인트 없이 호출하는 테스트 API 개발가이드 상단 화면입니다.*

## 에이픽 테스트 API가 하는 일

문서의 첫 문장은 "충전 전에도, 잔여 포인트와 상관없이 모든 상품의 연동을 미리 확인할 수 있습니다"입니다. 원래 호출 주소 끝에 `/test`를 붙이면 정상 응답과 오류 응답을 고정 값으로 돌려받아, 연동 코드와 오류 처리, 응답 파싱을 실제 결과 없이 검증할 수 있다는 설명입니다.

| 항목 | 문서에 적힌 내용 |
|---|---|
| 호출 방법 | 원래 호출 주소 끝에 /test를 붙임 |
| 지원 메서드 | GET·POST 모두 |
| 인증 | 일반 API와 같음(Authorization 헤더의 Bearer 키) |
| 과금 | 포인트 차감·이용 기록 없음. 몇 번을 호출해도 잔여 포인트가 줄지 않음 |
| 응답 | 사전에 정의된 고정 값. 요청 입력과 무관 |
| 입력 | 일반 API의 입력 파라미터는 넣지 않아도 됨 |
| 요금 표기 | 서비스별 요금 조건 확인 |

이 기능의 용도는 연동 확인입니다. 문서는 응답 데이터가 실제 조회 결과가 아니므로 결과값 자체의 정확성을 검증하는 데에는 쓸 필요가 없다고 분명히 적습니다. 테스트 호출로 확인하는 것은 "내 코드가 에이픽 응답의 모양을 제대로 읽는가"이고, "조회 결과가 맞는가"는 실제 호출에서 봐야 합니다.

## 호출 주소 규칙: 끝에 /test

문서의 예시 주소는 `https://apick.app/rest/ocr/test`입니다. 일반 호출 주소 `https://apick.app/rest/ocr`의 끝에 `/test`가 붙은 모양입니다. 같은 규칙을 다른 상품의 주소에 적용하면 아래 표처럼 쓸 수 있습니다. 두 번째 줄 이하는 문서의 "원래 호출 주소 끝에 /test" 규칙을 이 글이 적용해 쓴 표기이고, 상품별 고정 응답의 내용은 이 문서에 적혀 있지 않으니 각 상품 문서에서 확인하세요.

| 구분 | 일반 호출 | 테스트 호출(규칙 적용) |
|---|---|---|
| 문서 예시 | https://apick.app/rest/ocr | https://apick.app/rest/ocr/test |
| 도메인으로 IP 조회 | https://apick.app/rest/nslookup | https://apick.app/rest/nslookup/test |
| 웹페이지 캡처+텍스트 좌표 | https://apick.app/rest/web_capture_extract | https://apick.app/rest/web_capture_extract/test |

## 키 발급 후 처음 호출하는 순서

문서는 순서를 번호로 나누어 적지 않으므로, 문서에 있는 사실을 이어 붙여 정리한 순서입니다.

1. 인증키를 준비합니다. 키 발급과 인증 방식은 개발가이드의 [시작하기·인증](https://apick.app/dev_guide/start) 안내를 따릅니다. 키는 서버 환경변수에 두고 브라우저나 앱에 넣지 않는다는 것이 문서의 연동 팁입니다.
2. 셸에 `APICK_API_KEY` 환경변수를 설정합니다. 문서의 cURL 예제는 POSIX 셸 기준이며 Windows에서는 Unicode를 지원하는 cURL을 쓰라고 안내합니다.
3. 문서의 예시 요청을 그대로 호출합니다. 입력 파라미터가 필요 없어 빈 form-data를 보내는 모양입니다.
4. 응답에서 `api.test`가 true인지, 구조를 읽는 코드가 동작하는지 확인합니다.
5. `test_case` 값을 바꿔 오류 응답도 받아 봅니다.
6. 오류 코드 표에 맞춰 내 코드의 분기(HTTP 상태, `data.error`, `api.cost`)를 확인합니다.
7. 점검이 끝나면 주소 끝의 `/test`를 지우고 실제 호출로 전환합니다.

## 문서의 예시 호출

문서의 최소 요청은 아래와 같습니다. 입력이 필요 없는 호출이라 빈 multipart 본문을 보내기 위해 경계 문자열만 있는 본문을 파이프로 넘기는 형태입니다.

```bash
printf '%s\r\n' '--apick-empty--' | curl --fail-with-body --request POST 'https://apick.app/rest/ocr/test' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header 'Content-Type: multipart/form-data; boundary=apick-empty' \
  --data-binary @-
```

문서의 응답 예시는 아래와 같습니다. 정적 연동 예시이며 실제 계정이나 개인정보를 조회한 결과가 아닙니다.

```json
{
  "data": {
    "success": 0,
    "error": "이미지에서 텍스트를 찾지 못했습니다.",
    "error_code": "OCR_NO_TEXT"
  },
  "api": { "success": true, "ms": 0, "cost": 12, "pl_id": "test", "test": true }
}
```

| 필드 | 타입 | 읽는 법(문서 기준) |
|---|---|---|
| data.success | integer | 1이면 정상 결과, 0이면 실패 또는 무료 응답 |
| data.error | string | 오류 원인 문구 |
| data.error_code | string | 'error_code' 문자열 값. 없으면 빈 문자열이거나 생략 |
| api.success | boolean | 서버가 요청을 처리했는지 여부 |
| api.ms | integer | 서버 처리 시간(밀리초) |
| api.cost | integer | 실제 차감 포인트로 설명됨 |
| api.pl_id | string | 포인트 차감 기록 ID. 이 문서에서는 문자열로 표기 |
| api.test | boolean | 테스트 응답임을 나타내는 true |

![에이픽 테스트 API 요청 예제와 응답 예시 화면](images/g-test-api-first-call-order/02.png)

*요청 예제와 test:true 응답 예시가 이어지는 스크롤 화면입니다.*

## test_case로 정상 응답과 오류 응답 고르기

요청 파라미터는 `test_case` 하나이고 선택입니다. 문서는 비워 두거나 `success`를 보내면 정상 응답, 그 밖의 값(예: `error`)을 보내면 오류 응답 픽스처를 돌려준다고 적습니다. 아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. GET으로 호출할 때 `test_case`를 어떻게 전달하는지는 문서에 적혀 있지 않습니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/ocr/test' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'test_case=error'
```

응답을 받는 쪽 코드에서는 테스트 응답인지부터 확인하는 습관이 유용합니다. 아래 Python 예시도 문서의 필드 이름으로 만든 것입니다.

```python
import os, requests

def call(url, test_case=None):
    files = {"test_case": (None, test_case)} if test_case else None
    r = requests.post(url, headers={"Authorization": "Bearer " + os.environ["APICK_API_KEY"]},
                      files=files, timeout=30)
    body = r.json()
    data, api = body.get("data", {}), body.get("api", {})
    if api.get("test") is True:
        print("테스트 응답입니다. 실제 결과가 아닙니다.")
    if data.get("success") != 1:
        print("업무 실패:", data.get("error_code"), data.get("error"))
    return body

call("https://apick.app/rest/ocr/test")
call("https://apick.app/rest/ocr/test", test_case="error")
```

## 문서 안에서 어긋나 보이는 곳

테스트 API 문서를 읽을 때 세 군데에서 설명과 예시가 맞아떨어지지 않습니다. 해석하지 않고 병기합니다.

| 설명 | 예시·표기 | 확인 방법 |
|---|---|---|
| 테스트 호출은 과금되지 않음 | 응답 예시의 api.cost가 12 | api.test가 true이고 pl_id가 "test"인지 보고, 잔여 포인트가 줄지 않는지 직접 확인 |
| test_case를 비우면 정상 응답 | 예시 요청은 test_case 없이 오류 형태 응답 | 첫 호출에서 받은 응답을 그대로 기록하고 test_case 값별 차이를 비교 |
| 실제 차감 포인트가 api.cost | 같은 필드가 테스트에서는 12 | 정산 기준은 실제 호출의 api.cost이고, 테스트 값은 고정 값으로 취급 |

또 `api.pl_id`는 다른 개발가이드에서는 정수로 설명되지만 이 문서에서는 문자열(`"test"`)입니다. 응답 파서가 타입을 엄격히 검사한다면 테스트 호출과 실제 호출에서 타입이 달라질 수 있으니 값을 받는 쪽을 느슨하게 작성해야 합니다. 문서에는 접힌 "안내 2개 더 보기" 항목이 두 군데 있는데 공개 본문에서 확인되지 않았고, 이 글은 그 내용을 단정하지 않습니다.

## 테스트 호출로 확인할 수 있는 것과 없는 것

| 확인할 수 있음 | 확인할 수 없음 |
|---|---|
| 인증 헤더 형식과 키 설정 | 실제 조회 결과의 정확성 |
| 응답 JSON 파싱과 필드 접근 | 상품별 실제 단가와 차감액 |
| 오류 응답 분기 코드 | 입력값 검증 규칙(입력과 무관한 고정 값) |
| 포인트 없이 반복 호출하는 시험 | 처리 시간(예시 ms는 0) |

입력과 무관하게 고정 값이 나가므로, 이름이나 형식을 틀리게 보내 입력 오류를 재현하는 용도로는 쓸 수 없습니다. 입력 오류의 실제 문구는 각 상품 개발가이드의 오류 표에서 확인하세요. 이 구분을 놓치면 테스트 호출을 통과한 코드가 실제 호출에서 입력 오류를 만날 수 있습니다.

![에이픽 테스트 API 처음 호출하는 순서 도해](images/g-test-api-first-call-order/03.png)

*키 준비부터 실제 호출 전환까지 다섯 단계로 정리했습니다.*

## 실제 호출로 넘어가기 전 점검

테스트에서 응답 구조와 오류 분기가 확인되면 `/test`를 지우고 실제 호출을 시작합니다. 문서의 공통 오류 표를 기준으로 아래를 점검합니다. HTTP 200이어도 오류 문구가 있으면 실패인 경우(포인트 부족)가 있고, 허용 IP 오류(401)는 마이페이지의 허용 IP 설정과 요청 서버 IP가 맞아야 해결됩니다. 실패 응답은 `api.cost` 0이며, 같은 입력을 짧은 간격으로 자동 반복하지 말라는 것이 문서의 안내입니다. 실제 차감액은 해당 상품 문서의 단가와 응답의 `api.cost`로 확인하고, 요금은 서비스별 조건을 따릅니다.

![에이픽 테스트 API와 실제 호출 비교 도해](images/g-test-api-first-call-order/04.png)

*테스트 호출과 실제 호출의 차이를 표로 비교했습니다.*

![에이픽 테스트 API 연동 점검표 도해](images/g-test-api-first-call-order/05.png)

*테스트 호출에서 확인할 다섯 가지를 점검표로 정리했습니다.*

## 자주 묻는 질문

**테스트 호출도 포인트가 드나요?** 문서는 과금·포인트 차감·이용 기록이 생기지 않고 대량으로 호출해도 잔여 포인트가 줄지 않는다고 적습니다. 다만 예시 응답의 `api.cost`는 12로 보이므로 첫 호출 뒤 잔여 포인트를 직접 확인하는 것이 안전합니다.

**충전하지 않아도 호출할 수 있나요?** 문서는 충전 전에도, 잔여 포인트와 상관없이 모든 상품의 연동을 미리 확인할 수 있다고 적습니다.

**GET으로도 되나요?** GET·POST 모두 지원하며 인증 방식은 일반 API와 같다고 문서가 적습니다.

**테스트 응답으로 결과 정확성을 확인해도 되나요?** 아닙니다. 응답은 사전에 정의된 고정 값이라 정확성 검증에는 쓸 필요가 없다는 것이 문서의 설명입니다.

**오류 응답은 어떻게 받나요?** `test_case`에 `success`가 아닌 값(예: `error`)을 보내면 오류 응답 픽스처를 돌려줍니다.

## 마무리와 공식 문서

테스트 API는 "주소 끝에 /test"라는 규칙 하나로 충전 전에 연동 코드를 점검하게 해 주는 기능입니다. 고정 값이라는 한계와 문서 속 어긋나는 표기를 알고 쓰면 첫 호출의 부담을 덜 수 있습니다. 원문은 [에이픽 테스트 API 개발가이드](https://apick.app/dev_guide/test_api)에서 볼 수 있고, 시작 안내는 [시작하기·인증](https://apick.app/dev_guide/start)에 있습니다. 서비스 전체는 [에이픽 바로가기](https://apick.app)에서 확인하세요. 가격과 조건은 2026-11-30 공개 화면 기준이므로 연동 전에 다시 확인하세요.

#에이픽 #apick #에이픽테스트API #테스트API #포인트차감없이호출 #API연동테스트 #test_case #개발가이드
