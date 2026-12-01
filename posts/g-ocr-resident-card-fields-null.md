---
id: apick-20261130-g-ocr-resident-card-fields-null
title: 주민등록증 OCR API, 이름·번호·발급일 필드와 null 처리 설계 #에이픽 #주민등록증OCRAPI #신분증OCR
labels: [주민등록증 OCR API, 신분증 OCR, OCR API, 에이픽, 주민등록증 텍스트 추출, 신분증 OCR 입력 자동화, 회원가입 신분증 촬영, 주민등록증 판독 API, ocr_identi1, 신분증 OCR 개인정보]
status: ready
---
가입 화면에서 고객이 주민등록증을 보며 칸마다 직접 입력하다 지치면 그대로 화면을 닫습니다. 주민등록증 OCR API는 앞면 사진 한 장에서 이름, 주민등록번호 앞·뒤 자리, 발급일자를 항목별로 뽑아 입력칸을 채워 주는 용도입니다. 이 글은 에이픽 개발가이드의 응답 필드 4개가 어떤 형태로 오는지, 항목을 찾지 못해 null일 때 어떻게 처리해야 하는지, 응답에 번호가 그대로 담긴다는 점 때문에 이용 서비스가 지켜야 할 개인정보 처리 기준을 정리합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다.

![주민등록증 OCR API 개발가이드 첫 화면](images/g-ocr-resident-card-fields-null/01.png)

*에이픽 개발가이드의 주민등록증 텍스트 추출(OCR) API 화면 상단입니다.*

## 주민등록증 OCR API의 호출 개요

문서의 소개는 "주민등록증 사진에서 주요 정보를 텍스트로 추출합니다"입니다. 회원가입·계좌 개설 화면의 입력 자동 채움에 쓰며, 문서가 든 사용처는 인터넷은행 비대면 계좌 개설 화면, 보험 가입 시 피보험자 정보 입력, 통신 개통 대리점의 신분증 등록입니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/ocr_identi1 |
| 인증 | Authorization 헤더의 Bearer 키 |
| 요청 형식 | multipart/form-data (파일 첨부) |
| 응답 형식 | JSON |
| 기본 단가 | 12P, 이미지를 판독한 호출 건당 (2026-11-30 개발가이드 화면 기준) |
| 입력 | image 하나. 주민등록증 앞면, JPG·PNG, 최대 50MB |

파라미터는 image 하나이고 필수입니다. 서버가 판독 가능한 크기로 이미지를 최적화하기 때문에 지나치게 큰 해상도는 정확도를 높이지 않고 처리시간만 늘릴 수 있다는 안내가 있습니다. 제한을 넘으면 HTTP 413과 REQUEST_TOO_LARGE 오류가 오고 요금은 차감되지 않습니다.

## 응답 필드 4개와 raw_text

성공하면 data.result에 항목 4개가 들어옵니다. 문서의 설명을 그대로 표로 옮깁니다.

| 필드 | 형식 | 설명(문서 기준) |
|---|---|---|
| data.result.name | string | 이름. 찾지 못하면 null |
| data.result.rrn1 | string | 주민등록번호 앞 6자리(생년월일). OCR이 읽은 값을 그대로 반환하며 문서가 훼손되면 일부가 비어 있을 수 있음 |
| data.result.rrn2 | string | 주민등록번호 뒤 7자리. 성별·지역 코드 포함. 마스킹된 문서에서는 일부가 가려져 있을 수 있음 |
| data.result.date | string | 발급일자 YYYYMMDD |
| data.raw_text | string | 이미지에서 읽은 전체 텍스트. 항목이 null일 때 직접 확인하는 용도 |
| data.success | integer | 1이면 정상 결과, 0이면 실패 또는 무료 응답 |

핵심은 rrn1과 rrn2를 합쳐서 오는 값이 아니라 따로 오는 값이라는 점입니다. 입력칸이 두 개로 나뉜 화면이라면 그대로 채우면 되고, 한 칸이라면 이용 서비스가 이어 붙여야 합니다. 발급일자는 하이픈 없는 8자리 문자열입니다. 같은 분류의 외국인등록증 API는 발급일자를 YYYY-MM-DD로 돌려주므로, 신분증 종류마다 날짜 형식이 다르다는 점은 공통 처리 코드에서 주의해야 합니다.

문서의 raw_text 예시에는 신분증 이름 줄과 번호 줄 말고도 주소 줄과 발급 기관 줄이 함께 보입니다. 구조화된 필드는 이름·번호·발급일자뿐이지만 raw_text에는 그 밖의 글자도 들어올 수 있다는 뜻이므로, raw_text를 로그에 그대로 남기지 않는 편이 안전합니다.

![주민등록증 OCR API 응답 필드 name rrn1 rrn2 date](images/g-ocr-resident-card-fields-null/02.png)

*응답 필드 4개와 형식을 문서 기준으로 정리한 도해입니다.*

## 호출 예시

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 키는 YOUR_API_KEY로 표기했습니다. 문서의 사용 예시 1번과 같은 curl 요청입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/ocr_identi1' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form 'image=@./id_card.jpg'
```

다음은 null 항목을 처리하고 로그에는 개인정보를 남기지 않는 파이썬 예시입니다. 입력값 예시는 모두 자리표시이며 실제 번호를 쓰지 않았습니다.

```python
import os
import requests

with open("id_card.jpg", "rb") as f:
    res = requests.post(
        "https://apick.app/rest/ocr_identi1",
        headers={"Authorization": "Bearer " + os.environ["APICK_API_KEY"]},
        files={"image": ("id_card.jpg", f, "image/jpeg")},
        timeout=60,
    )

body = res.json()
data = body.get("data", {})
if data.get("error"):
    print("실패:", data["error"], "과금:", body["api"]["cost"])   # 과금 0
else:
    r = data["result"]
    missing = [k for k in ("name", "rrn1", "rrn2", "date") if not r.get(k)]
    if missing:
        print("재촬영 또는 직접 입력:", missing)               # 호출은 과금됨
    # 로그에는 값 대신 상태만 남긴다. 값은 화면 입력칸에만 채운다.
    print("판독 완료, 비어 있는 항목 수:", len(missing), "차감:", body["api"]["cost"])
```

Node.js에서는 FormData와 Blob으로 같은 요청을 만들 수 있습니다.

```javascript
import fs from "node:fs";

const form = new FormData();
form.append("image", new Blob([fs.readFileSync("id_card.jpg")], { type: "image/jpeg" }), "id_card.jpg");

const res = await fetch("https://apick.app/rest/ocr_identi1", {
  method: "POST",
  headers: { Authorization: "Bearer " + process.env.APICK_API_KEY },
  body: form,
});
const { data, api } = await res.json();
if (data.error) console.error(data.error, api.cost);
else console.log(Object.keys(data.result), api.cost);
```

## null 항목과 과금 규칙

문서가 강조하는 대목입니다. 이미지를 판독한 호출은 일부 항목이 null이어도 과금됩니다. 반대로 파일이 없거나 이미지가 아니거나 판독에 실패하면 data.error로 응답하고 요금은 차감되지 않습니다. 그래서 설계는 두 갈래입니다.

| 상황 | 응답 | 과금 | 권장 처리 |
|---|---|---|---|
| 항목 일부가 null | data.success 1, 해당 필드 null | 12P | raw_text를 참고하거나 다시 촬영 안내, 사용자가 확인·수정 |
| 파일 없음·이미지 아님 | data.error | 0 | 필드 이름 image와 JPG·PNG 확인 |
| 읽을 수 없는 이미지 형식 | data.error | 0 | JPG로 변환해 재전송 |
| 일시적 처리 실패 | data.error | 0 | 잠시 후 한 번만 재요청 |

그래서 촬영 화면에서 신분증 전체가 반듯하고 선명하게 나오도록 안내하고, 결과는 사용자가 확인·수정할 수 있게 보여 주라는 문서의 권고가 비용 면에서도 의미가 있습니다. 파일 형식 오류는 HTTP 400, 첨부 누락과 문서 처리 실패는 HTTP 424이며, 이 경로는 별도의 data.code를 보장하지 않으므로 오류 문구를 그대로 기록해야 합니다. 인증 오류는 잘못된 키·허용되지 않은 IP·비활성 계정이 401이고, 포인트 부족은 HTTP 200으로 오면서 result.error 문구가 담깁니다.

![주민등록증 OCR API 업로드 제한과 이용 전 확인](images/g-ocr-resident-card-fields-null/03.png)

*아래로 스크롤한 개발가이드 화면입니다.*

## 개인정보 유의 단락

주민등록증은 주민등록번호가 들어 있는 대표적인 개인정보 서류입니다. 이 API는 본인(또는 위임받은 이용자)이 직접 촬영해 올리는 흐름에서, 이용자의 동의를 받은 뒤 쓰는 것을 전제로 설계해야 합니다. 이 문서에는 번호를 가려서 돌려준다는 안내가 없고, rrn1·rrn2는 OCR이 읽은 값을 그대로 반환한다고 적혀 있습니다. 같은 에이픽의 사업자 서류 판독이나 결제카드 판독처럼 응답을 가리는 API와 성격이 다르므로 이용 서비스가 직접 지켜야 합니다.

- 응답의 번호는 화면 입력칸에 채우는 데 쓰고, 서버 로그·오류 추적 도구·분석 도구에 값이 남지 않게 합니다.
- 번호 저장이 꼭 필요한 업무가 아니라면 저장하지 않고, 필요하다면 보관 기간·접근 권한·암호화 기준을 관련 법령과 내부 지침을 확인해 정합니다.
- 번호 가림이 필요한 보관본은 별도의 개인정보 마스킹 API([개인정보 마스킹 개발가이드](https://apick.app/dev_guide/hide_rrn))를 검토합니다.
- 문서·이 글의 예시 값은 모두 자리표시이며, 실제 번호는 어떤 예시에도 쓰지 않습니다.

![주민등록증 OCR API 개인정보 점검표](images/g-ocr-resident-card-fields-null/05.png)

*응답 값이 가려지지 않는 API를 쓸 때의 점검 항목을 정리한 도해입니다.*

법령 조문의 해석은 전문가 영역이며 이 글은 법률 자문이 아닙니다.

## 활용 장면(기획 예시)

![주민등록증 OCR API 가입 화면 처리 흐름](images/g-ocr-resident-card-fields-null/04.png)

*촬영부터 사용자 확인까지의 흐름을 단계로 나눈 기획 예시 도해입니다.*

아래는 문서가 든 사용처를 바탕으로 한 기획 예시이며 실제 고객 사례가 아닙니다. 보험 가입 화면에서 피보험자가 주민등록증을 촬영하면 이름·번호·발급일자가 입력칸에 채워지고, 피보험자가 틀린 칸을 고친 뒤 제출합니다. 문서는 이 API가 진위 확인 API와 바로 이어 쓰기 쉽다고 설명하며, 에이픽에는 이름·주민번호·발급일자를 받는 [주민등록증 진위확인 개발가이드](https://apick.app/dev_guide/identi_card1)가 별도로 있습니다. 비용은 가정으로 계산합니다. 가입 1,000건이 모두 한 번에 성공하면 OCR 호출만 12,000P이고, 가입자 20%가 한 번씩 다시 촬영해 호출이 200번 늘면 14,400P가 됩니다. 이 계산은 OCR 호출만 포함하며 다음 단계 API의 단가는 해당 문서에서 확인해야 합니다.

## 문서에서 확인되지 않거나 어긋나는 부분

- 주민등록증 뒷면 처리는 문서에 없습니다. 입력은 앞면 이미지로 안내됩니다.
- 같은 분류의 운전면허증·여권·등본·외국인등록증 문서는 이미지 형식을 JPG·PNG·WEBP로 안내하지만, 이 문서는 JPG·PNG, 최대 50MB로만 적혀 있습니다. WEBP가 되는지는 이 문서에서 확인되지 않습니다.
- 무료 포인트로 쓸 수 있는지는 이 문서에 적혀 있지 않습니다. 사업자 서류 판독과 결제카드 판독 문서에는 무료 포인트 제외 안내가 있습니다.
- 글자 인식 정확도 수치와 지원하는 신분증 디자인 범위는 문서에 없습니다.

## 자주 묻는 질문

**항목이 null이면 과금이 되나요?**
판독이 끝난 호출은 일부 항목이 null이어도 과금된다고 문서가 안내합니다. 파일 누락·이미지 아님·판독 실패는 과금되지 않습니다.

**주민등록번호가 가려져서 오나요?**
이 문서에는 가려서 돌려준다는 안내가 없고, OCR이 읽은 값을 그대로 반환한다고 적혀 있습니다. 이용 서비스가 저장·로그·화면 표시를 직접 관리해야 합니다.

**발급일자 형식은 무엇인가요?**
YYYYMMDD 문자열입니다.

**진위 확인까지 한 번에 되나요?**
이 API는 글자 추출까지입니다. 문서는 진위 확인 API와 이어 쓰기 쉽다고만 설명하며, 진위 확인은 별도 API입니다.

## 마무리와 공식 문서 링크

주민등록증 OCR API는 이름·번호 앞뒤·발급일자를 12P에 항목별로 돌려줍니다. null 항목의 과금, 번호가 그대로 오는 점, 날짜 형식만 먼저 정리하면 가입 화면 연동 설계가 단순해집니다. 최신 응답 필드는 [주민등록증 텍스트 추출 개발가이드](https://apick.app/dev_guide/ocr_identi1)에서 확인하고, 인증키 발급은 [개발가이드 시작하기](https://apick.app/dev_guide/start), 서비스 소개는 [에이픽 바로가기](https://apick.app)에서 볼 수 있습니다.

#에이픽 #apick #주민등록증OCRAPI #신분증OCR #주민등록증텍스트추출 #가입자동입력 #개인정보유의 #개발가이드
