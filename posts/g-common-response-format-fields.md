---
id: apick-20261130-g-common-response-format-fields
title: API 공통 응답 형식, data·api 필드와 과금 판정 읽는 순서 #에이픽 #API응답형식 #api.cost
labels: [API 공통 응답 형식, 에이픽 API 응답 필드, 라이선스 정보 조회 API, 에이픽, api.cost 과금 확인, api.success 의미, 잔액 조회 API, apick, API 응답 판정, data.success]
status: ready
---
에이픽 API 를 여러 개 연동하다 보면 응답마다 data 와 api 두 덩어리가 보이는데, 어느 필드로 성공을 판단하고 어느 필드로 과금을 확인해야 하는지 헷갈리기 쉽습니다. 이 글은 "API 공통 요청·응답 형식 안내"라는 제목의 개발가이드 쪽을 기준으로 API 공통 응답 형식의 필드 12개와 판정 순서를 정리합니다. 이 쪽의 실제 소재는 계정 이메일·남은 포인트·이용 가능 여부를 돌려주는 라이선스 정보 조회 API(/rest/info)이며, 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다.

![API 공통 응답 형식 라이선스 정보 조회 개발가이드, 에이픽 apick](images/g-common-response-format-fields/01.png)

*문서 첫 화면에 POST 주소와 Bearer 인증·form-data·JSON 응답 요약이 보입니다.*

## API 공통 응답 형식의 기준 예시, 라이선스 정보 조회

문서는 이 API 를 "인증키에 연결된 계정의 이메일, 남은 포인트, 마지막 로그인 시각, 이용 가능 여부를 조회합니다"라고 소개하고, 무료이며 인증키가 올바른지 처음 확인할 때도 쓴다고 설명합니다. 요청이 단순해서 응답 구조 자체를 익히기에 알맞은 기준 예시입니다.

| 항목 | 값 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/info |
| 인증 | Bearer 키 (Authorization 헤더) |
| 요청 형식 | multipart/form-data, 요청 파라미터 없음 |
| 응답 | JSON |
| 경로 | 1개 |
| 요금 칸 | 서비스별 요금 조건 확인 (소개 문장은 무료) |

문서가 꼽는 도입 효과는 연동 초기 인증 오류 확인, 잔액 부족 장애 사전 차단, 운영 모니터링 연결입니다. 사용처로는 신규 연동 개발자의 인증키 점검, 운영팀 잔액 부족 알림 배치, 서비스 헬스체크 대시보드를 듭니다.

## 응답 필드 12개, data 쪽부터

응답은 data(업무 결과)와 api(호출 메타데이터)로 고정되어 있습니다. 문서의 응답 필드 표는 12줄이며, 이 API 에서 의미가 뚜렷한 필드부터 정리하면 아래와 같습니다.

| 필드 | 타입 | 문서의 설명(요약) |
|---|---|---|
| data | object | 처리 결과 묶음. 하위 필드 구성은 서비스마다 다름 |
| data.email | string | 계정 이메일. 값이 없으면 빈 문자열이거나 필드 생략 |
| data.point | integer | 남은 포인트 숫자 |
| data.last_login | string | 마지막 로그인 일시 문자열 |
| data.is_active | boolean | true 면 API 를 이용할 수 있는 계정, false 는 정지·해지·만료 |
| data.success | integer | 업무 처리 결과 코드. 1 정상, 0 실패 또는 무료 응답, 서비스에 따라 2·3 |
| data.error | string | 오류 원인 문구. 성공 응답에는 없거나 빈 문자열 |

data.success 가 "0은 실패 또는 무료 응답"이라는 설명은 눈여겨볼 대목입니다. 이 API 는 무료이면서 응답 예시의 data.success 가 1 이므로, 0 과 1 의 의미는 서비스마다 같은 응답의 status·msg·error 필드와 함께 읽으라는 것이 문서의 입장입니다.

![API 공통 응답 형식 data 와 api 구분, 에이픽 apick](images/g-common-response-format-fields/02.png)

*data 와 api 가 각각 무엇을 담는지 두 카드로 정리했습니다.*

## 응답 필드 12개, api 쪽과 과금 판정

| 필드 | 타입 | 문서의 설명(요약) |
|---|---|---|
| api | object | 호출 메타데이터. 업무 결과는 data 에서 확인 |
| api.success | boolean | API 서버가 요청을 정상 처리했는지. true 여도 업무 결과는 실패일 수 있음 |
| api.cost | integer | 실제로 차감된 포인트. 실패·무료 조회·같은 요청의 멱등 재전송은 0 |
| api.ms | integer | 서버가 응답 본문을 만들기까지 걸린 시간(밀리초). 네트워크 시간은 제외 |
| api.pl_id | integer | 포인트 차감 기록 ID. 차감이 있었던 호출에만 값이 있음, 무과금은 -1·null 이거나 생략 |

과금 정산에 대해 문서는 분명한 기준을 줍니다. 화면의 표시 단가와 실제 차감액이 다를 수 있으므로 정산은 api.cost 를 기준으로 하라는 것입니다. 과금 내역을 문의할 때는 api.pl_id 번호를 쓴다고 적혀 있습니다. 문서의 응답 예시는 api.cost 0, api.ms 10, api.pl_id 1997119 입니다. 정적 연동 예시이므로 숫자 자체에 의미를 두지 마세요.

## 응답 확인 순서와 업무 실패 응답

문서는 응답을 아래 순서로 읽으라고 안내합니다.

1. HTTP 상태: 전송·인증·입력 오류
2. api.success: API 처리 여부
3. data 와 result: 업무 결과와 오류 문구
4. api.cost: 이번 요청의 과금

결과 유무와 과금 여부는 서로 다르다는 말도 함께 적혀 있습니다. 업무 실패는 data.error(사유 문구)와 data.success=0 으로 오고, HTTP 상태는 사유에 따라 400·404·408·424 중 하나입니다. 이때 api.cost 는 0 이며 과금되지 않습니다. 문서의 업무 실패 예시는 아래와 같습니다.

```json
{
  "data": { "error": "입력값을 확인해 주세요.", "success": 0 },
  "api": { "success": true, "cost": 0, "ms": 5 }
}
```

대처법도 구분되어 있습니다. 입력 오류(400)는 값을 고친 뒤 다시 요청하고, 408·424 는 잠시 후 한 번만 다시 시도합니다. 같은 입력으로 짧은 간격의 자동 반복은 하지 말라고 합니다. 오류 문구는 그대로 기록하고 사용자에게 보여 주라는 안내도 있습니다.

![API 공통 응답 형식 응답 필드 표와 요청 예제, 에이픽 apick](images/g-common-response-format-fields/03.png)

*스크롤한 화면에 요청 예제와 응답 예시, 응답 필드 표가 이어집니다.*

## 응답을 읽는 코드 예시

먼저 호출은 문서의 최소 요청 예제를 그대로 쓰고, 키 자리만 YOUR_API_KEY 로 바꿉니다. 문서의 cURL 은 빈 boundary 를 직접 만들어 보냅니다.

```bash
printf '%s\r\n' '--apick-empty--' | curl --fail-with-body --request POST 'https://apick.app/rest/info' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --header 'Content-Type: multipart/form-data; boundary=apick-empty' \
  --data-binary @-
```

아래 Python 은 받은 HTTP 상태와 JSON 을 위 순서대로 판정하는 이 글의 예시입니다. 에이픽이 제공한 코드가 아니며 문서의 필드 이름만 따랐습니다. 호출 부분은 넣지 않았으므로 사용 중인 HTTP 라이브러리로 받은 값을 넘겨 쓰면 됩니다.

```python
def judge(status, body):
    result = body.get("result") or {}
    data = body.get("data") or {}
    api = body.get("api") or {}
    if "error" in result:                  # 인증·포인트 오류는 result.error
        return "auth_or_point_error", result["error"]
    if status in (400, 404, 408, 424) or data.get("success") == 0:
        return "business_failure", data.get("error")   # api.cost 는 0
    return "ok", {"point": data.get("point"), "cost": api.get("cost")}
```

문서는 인증·포인트 오류를 result.error 로, 업무 실패를 data.error 로 구분해 적습니다. 이 글의 코드는 그 구분을 따라 분기했습니다. 다만 응답 예시마다 필드가 조금씩 다르므로 실제 응답으로 한 번 확인한 뒤 분기 조건을 보강하세요.

## 잔액 점검과 헬스체크 설계(기획 예시)

실제 고객 사례가 아니라 문서의 사용처를 바탕으로 한 기획 예시입니다.

- 운영 알림 배치: 하루에 정해진 시각에 한 번 /rest/info 를 호출해 data.point 를 읽고, 팀이 정한 기준보다 낮으면 알림을 보냅니다. 기준값은 서비스마다 다르게 정하는 값이며 문서에 기준값은 없습니다.
- 헬스체크 대시보드: api.success 와 data.is_active 를 함께 표시하면 키 문제와 계정 상태 문제를 구분해서 볼 수 있습니다. 문서는 is_active 의 false 를 정지·해지·만료로 설명합니다.
- 신규 연동 점검: 개발 첫날 이 호출이 성공하는지 보고 나서 서비스 API 로 넘어갑니다. 인증키 문제인지 서비스 입력 문제인지 가려집니다.

이 호출은 계정 정보가 응답에 담기므로 서버 로그에는 응답 전체를 남기지 말라고 문서가 안내합니다. 필요한 필드만 골라 저장하는 편이 안전합니다.

![API 공통 응답 형식 필드 12개와 오류 코드 숫자](images/g-common-response-format-fields/04.png)

*필드 수와 업무 실패 HTTP 코드 범위를 숫자 카드로 정리했습니다.*

## 문서에서 확인되지 않거나 어긋나 보이는 부분

- 페이지 제목은 "API 공통 요청·응답 형식 안내"이지만 본문은 라이선스 정보 조회 API 한 건의 명세입니다. 다른 API 의 공통 규칙은 [시작하기](https://apick.app/dev_guide/start)와 [조회 API 공통 가이드](https://apick.app/dev_guide/data)에 나뉘어 있습니다.
- 요금 칸은 "서비스별 요금 조건 확인"이고 소개 문장은 "무료"입니다. 응답 예시의 api.cost 는 0 이지만, 실제 차감은 api.cost 로 확인해야 합니다.
- 인증·포인트 오류 표의 api.success 값과 HTTP 상태 조합이 모든 경우에 적혀 있지는 않습니다. 같은 가이드 군의 1원 인증 문서 예시에서는 입력 오류인데 api.success 가 false 로 나오고, 이 문서의 업무 실패 예시에서는 true 로 나옵니다. api.success 하나만으로 성공을 판정하지 마세요.
- 문서는 계정에 따라 표에 없는 항목이 함께 올 수 있으니 표에 있는 항목만 쓰라고 안내합니다.
- 응답 시간 api.ms 는 응답에 포함된 경우에만 제공된다고 적혀 있습니다.

## 자주 묻는 질문

**Q. api.success 가 true 면 성공인가요?**
A. 문서는 true 여도 업무 결과가 실패일 수 있다고 설명합니다. data.success 와 data.status 를 함께 보세요. 인증 실패·잘못된 입력·서버 오류에서는 false 입니다.

**Q. 과금 여부는 어디서 확인하나요?**
A. api.cost 입니다. 유료 성공 응답에서만 단가만큼 차감되고 실패·무료 조회·같은 요청의 멱등 재전송은 0 이라고 적혀 있습니다.

**Q. api.pl_id 는 언제 쓰나요?**
A. 포인트가 차감된 호출에만 값이 있고, 과금 내역을 문의할 때 이 번호를 사용합니다.

**Q. 요청 파라미터가 정말 없나요?**
A. 이 API 는 추가 폼 항목이 없고 인증 헤더만 보내면 된다고 문서에 적혀 있습니다.

**Q. 408·424 가 오면 바로 다시 보내도 되나요?**
A. 잠시 후 한 번 다시 시도하고, 같은 입력으로 짧은 간격의 자동 반복은 하지 말라고 안내합니다.

## 마무리와 공식 문서 링크

API 공통 응답 형식은 data 로 업무 결과를, api 로 처리 여부·과금·기록 ID 를 나눠 읽는 구조이고, 판정은 HTTP 상태, api.success, data, api.cost 순서입니다. 2026-11-30 공개 화면 기준이므로 연동 전에 [라이선스 정보 조회 개발가이드](https://apick.app/dev_guide/info)에서 필드 표를 다시 확인하세요. 서비스 전체는 [에이픽 바로가기](https://apick.app)에서 볼 수 있습니다.

![API 공통 응답 형식 판정 순서, 에이픽 apick](images/g-common-response-format-fields/05.png)

*네 단계로 응답을 읽는 순서를 정리했습니다.*

#에이픽 #apick #API공통응답형식 #api.cost #api.success #라이선스정보조회 #잔액점검 #개발가이드
