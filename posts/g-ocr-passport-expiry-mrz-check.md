---
id: apick-20261130-g-ocr-passport-expiry-mrz-check
title: 여권 OCR API, 만료일 확인과 MRZ 대조로 입력 오류 거르기 #에이픽 #여권OCRAPI #여권만료일확인
labels: [여권 OCR API, 여권 텍스트 추출, OCR API, 에이픽, 여권 만료일 확인, 여권 기계판독영역 MRZ, 호텔 체크인 여권 촬영, 여권번호 자동 입력, ocr_identi3, 신분증 OCR 개인정보]
status: ready
---
호텔 무인 체크인이나 해외 예약 화면에서 낯선 양식에 영문 이름과 여권번호를 직접 입력하다 철자를 틀리고 포기하는 고객이 있습니다. 여권 OCR API는 여권 정보면 사진에서 영문 이름, 여권번호, 발급일, 만료일, 생년월일, 기계판독영역 문자열을 항목별로 뽑아 줍니다. 이 글은 에이픽 개발가이드를 기준으로 만료일(exp_date)로 만료된 여권을 거르는 방법, 기계판독영역(pass_code)에 든 여권번호와 pass_num을 대조해 오판독을 거르는 방법, 정보면만 잘라 보내야 하는 이유를 정리합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다.

![여권 OCR API 개발가이드 첫 화면](images/g-ocr-passport-expiry-mrz-check/01.png)

*에이픽 개발가이드의 여권 텍스트 추출(OCR) API 화면 상단입니다.*

## 여권 OCR API 호출 개요

문서의 소개는 "여권 사진에서 주요 정보를 텍스트로 추출합니다"입니다. 해외 예약·외국인 고객 등록 화면의 입력 자동 채움에 쓰며, 문서가 든 사용처는 호텔 무인 체크인 키오스크, 항공·여행 예약의 승객 정보 입력, 여행자 유심·통신 개통 화면입니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/ocr_identi3 |
| 인증 | Authorization 헤더의 Bearer 키 |
| 요청 형식 | multipart/form-data (파일 첨부) |
| 응답 형식 | JSON |
| 기본 단가 | 12P, 이미지를 판독한 호출 건당 (2026-11-30 개발가이드 화면 기준) |
| 입력 | image 하나. 첨부 이미지 합계 최대 50MB |

요청 파라미터는 image 하나이고 필수입니다. 서버가 판독 가능한 크기로 이미지를 최적화하므로 지나치게 큰 해상도는 정확도를 높이지 않고 처리시간만 늘릴 수 있습니다. 제한을 넘으면 HTTP 413과 REQUEST_TOO_LARGE 오류가 오고 요금은 차감되지 않습니다.

## 응답 필드: 여권 정보 6개와 raw_text

문서의 예시 응답에서 data.result에는 6개 필드가 들어옵니다. 응답 필드는 모두 15개로 표시되며 하위 필드 6개가 접힌 표에 있어, 아래 설명은 예시 응답의 모양과 사용 예시의 문장에서 확인한 범위입니다.

| 필드 | 내용 | 비고 |
|---|---|---|
| name | 영문 이름 | 예시에서 영문 대문자. null이면 정보면 전체가 들어오게 재촬영 |
| pass_num | 여권번호 | 기계판독영역의 번호와 비교해 오판독을 거름 |
| made_date | 발급일 | 예시 응답은 하이픈 없는 8자리 |
| exp_date | 만료일 | 오늘 이전이면 만료된 여권이므로 다른 여권을 요청 |
| birth_date | 생년월일 | 예시 응답은 하이픈 없는 8자리 |
| pass_code | 기계판독영역 문자열 | 예시 응답에서는 하나의 문자열로 옴 |
| raw_text(data) | 이미지에서 읽은 전체 텍스트 | 항목이 null일 때 직접 확인하는 용도 |

문서가 직접 권하는 검증은 두 가지입니다. 하나는 exp_date가 오늘 이전이면 만료된 여권이므로 다른 여권을 요청하라는 것이고, 다른 하나는 pass_code(기계판독영역)에 들어 있는 여권번호와 pass_num이 같은지 비교해 오판독을 걸러내라는 것입니다. 나머지 필드는 이용 서비스가 필요한 만큼만 검증하면 됩니다. 입국 요건처럼 남은 유효기간을 몇 개월로 볼지는 서비스별 기준이므로 문서에는 없고 이용 서비스가 정해야 합니다.

![여권 OCR API 만료일 exp_date와 기계판독영역 pass_code](images/g-ocr-passport-expiry-mrz-check/02.png)

*응답에서 검증에 쓰는 값 네 가지를 정리한 도해입니다.*

## 호출 예시

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 키는 YOUR_API_KEY로 표기했습니다. 문서의 사용 예시 2번(정보면만 잘라서 보내기)과 같은 형태의 curl 요청입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/ocr_identi3' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form 'image=@./passport_info_page.png'
```

다음은 만료일과 기계판독영역을 검사하는 파이썬 예시입니다. 날짜 형식은 예시 응답처럼 8자리라고 가정한 것이고, `pass_num in pass_code` 비교는 이 글이 만든 단순한 규칙입니다. 실제 서비스에서는 기계판독영역의 패딩 문자를 고려해 규칙을 다듬어야 합니다.

```python
import os
from datetime import date, datetime
import requests

with open("passport_info_page.png", "rb") as f:
    res = requests.post(
        "https://apick.app/rest/ocr_identi3",
        headers={"Authorization": "Bearer " + os.environ["APICK_API_KEY"]},
        files={"image": ("passport_info_page.png", f, "image/png")},
        timeout=60,
    )

body = res.json()
data = body.get("data", {})
if data.get("error"):
    print("실패:", data["error"], "과금:", body["api"]["cost"])   # 과금 0
else:
    r = data["result"]
    if not r.get("name"):
        print("정보면 전체가 보이게 다시 촬영")                      # 호출은 과금됨
    elif r.get("exp_date") and datetime.strptime(r["exp_date"], "%Y%m%d").date() < date.today():
        print("만료된 여권, 다른 여권 요청")
    elif r.get("pass_num") and r.get("pass_code") and r["pass_num"] not in r["pass_code"]:
        print("여권번호 오판독 가능성, 사용자 확인 요청")
    else:
        print("입력칸을 채우고 사용자 확인으로 넘기기")
```

Node.js에서는 같은 요청을 FormData와 Blob으로 만듭니다.

```javascript
import fs from "node:fs";

const form = new FormData();
form.append("image", new Blob([fs.readFileSync("passport_info_page.png")], { type: "image/png" }), "passport_info_page.png");

const res = await fetch("https://apick.app/rest/ocr_identi3", {
  method: "POST",
  headers: { Authorization: "Bearer " + process.env.APICK_API_KEY },
  body: form,
});
const { data, api } = await res.json();
console.log(data.error ?? Object.keys(data.result), api.cost);
```

## 사진은 정보면만, 펼침면 전체는 피하기

문서의 사용 예시 2번 제목은 "정보면만 잘라서 보내기"입니다. 여권 펼침면 전체보다 사진이 있는 정보면만 보내면 인식률이 좋아진다고 설명합니다. 키오스크나 앱 촬영 화면에서 가이드 틀을 정보면 크기로 맞추고, 정보면 전체가 반듯하고 선명하게 나오도록 안내하라는 문서의 권고와 같은 방향입니다. 이름이 null이면 정보면 전체가 들어오도록 다시 촬영하게 하면 됩니다. 판독이 끝난 호출은 일부 항목이 null이어도 과금되므로 촬영 단계의 안내가 비용에도 영향을 줍니다.

| 상황 | 응답 | 과금 | 권장 처리 |
|---|---|---|---|
| 일부 항목 null | data.success 1, 해당 필드 null | 12P | 정보면 전체가 보이게 재촬영, 사용자가 확인·수정 |
| 파일 없음·이미지 아님 | data.error | 0 | image 필드와 JPG·PNG 확인 |
| 읽을 수 없는 이미지 형식 | data.error | 0 | JPG로 변환해 재전송 |
| 일시적 처리 실패 | data.error | 0 | 잠시 후 한 번만 재요청 |

파일 형식 오류는 HTTP 400, 첨부 누락·문서 처리 실패는 HTTP 424이며 별도의 data.code는 보장되지 않습니다. 인증 오류는 잘못된 키·허용되지 않은 IP·비활성 계정이 401이고, 포인트 부족은 HTTP 200으로 오면서 result.error 문구가 담깁니다.

![여권 OCR API 업로드 제한과 이용 전 확인](images/g-ocr-passport-expiry-mrz-check/03.png)

*아래로 스크롤한 개발가이드 화면입니다.*

## 개인정보 유의 단락

여권 정보에는 영문 이름, 여권번호, 생년월일, 기계판독영역이 함께 들어 있어 유출되면 피해가 큰 개인정보입니다. 이 API는 본인(또는 위임받은 이용자)이 직접 촬영해 올리는 흐름에서, 이용자의 동의를 받은 뒤 쓰는 것을 전제로 설계해야 합니다. 이 문서에는 응답 값을 가려서 돌려준다는 안내가 없습니다. 특히 pass_code는 기계판독영역 문자열이므로 한 문자열에 여러 개인정보가 들어 있다고 보고 취급해야 합니다. 외국인 고객의 정보를 받는 서비스라면 보관 기간과 접근 권한, 국외 이전 여부를 관련 법령과 내부 지침을 확인해 정하세요.

- 응답 값은 화면 입력칸에 채우는 데 쓰고, 서버 로그·오류 추적 도구에 남기지 않습니다.
- pass_code와 raw_text는 저장하지 않는 쪽을 기본으로 합니다.
- 이미지 보관본의 번호를 가려야 한다면 [여권 개인정보 마스킹 개발가이드](https://apick.app/dev_guide/identity_document_passport)를 검토합니다.
- 이 글의 예시 값은 모두 자리표시이며 실제 번호를 쓰지 않았습니다.

법령 해석은 전문가 영역이며 이 글은 법률 자문이 아닙니다.

## 활용 장면(기획 예시)

아래는 문서가 든 사용처를 바탕으로 한 기획 예시이며 실제 고객 사례가 아닙니다. 호텔 무인 체크인 키오스크가 하루에 120명의 여권 정보면을 한 번씩 촬영해 모두 성공하면 호출은 120건, 12P씩 1,440P입니다. 이 가운데 20명이 반사나 잘린 사진 때문에 한 번 더 찍는다면 호출이 20건 늘어 1,680P가 됩니다. 이름이 null인 호출도 과금되므로 촬영 틀과 안내 문구를 먼저 다듬는 편이 맞습니다. 여행자 유심 개통 화면이라면 만료일 검사를 먼저 보여 줘 만료된 여권으로는 다음 단계로 진행하지 않게 하는 구성이 가능합니다. 글자 추출 이후의 진위 확인은 별도 상품이며, 에이픽에는 [여권 진위 확인 개발가이드](https://apick.app/dev_guide/identi_card3)가 따로 있습니다.

![여권 OCR API 만료일 확인과 MRZ 대조 순서](images/g-ocr-passport-expiry-mrz-check/04.png)

*촬영부터 번호 대조까지의 순서를 단계로 나눈 기획 예시 도해입니다.*

## 문서에서 확인되지 않거나 어긋나는 부분

- 요청 파라미터 표는 image가 JPG·PNG·WEBP를 지원한다고 적지만, 오류 대처 표는 JPG·PNG 이미지로 보내라고 적습니다. WEBP 지원은 이 문서만으로 확인되지 않습니다.
- 응답 필드 15개 중 data.result 하위 6개가 접힌 표에 있어 필드별 설명 문장은 확인하지 못했고, 날짜 자리 수는 예시 응답의 모양으로 해석했습니다.
- 지원하는 여권 종류(일반·관용·외교 등)와 외국 여권 지원 여부는 문서에 적혀 있지 않습니다. 문서의 예시는 대한민국 여권 모양입니다.
- 기계판독영역의 줄 수와 형식 설명은 없습니다.

## 자주 묻는 질문

**만료된 여권은 어떻게 거르나요?**
문서는 exp_date가 오늘 이전이면 만료된 여권이므로 다른 여권을 요청하라고 안내합니다.

**오판독은 어떻게 확인하나요?**
기계판독영역(pass_code)에 든 여권번호와 pass_num이 같은지 비교하라고 문서가 안내합니다.

**펼침면 전체를 보내도 되나요?**
문서는 펼침면 전체보다 사진이 있는 정보면만 보내면 인식률이 좋아진다고 설명합니다.

**일부 항목이 null이면 과금되나요?**
판독이 끝난 호출은 일부 항목이 null이어도 과금됩니다. 파일 누락·이미지 아님·판독 실패는 과금되지 않습니다.

## 마무리와 공식 문서 링크

여권 OCR API는 12P에 영문 이름·여권번호·날짜·기계판독영역을 항목별로 돌려줍니다. 만료일 검사, 기계판독영역 대조, 정보면 촬영 안내 세 가지를 먼저 설계하면 접수 화면의 입력 오류를 줄이는 데 도움이 됩니다. 최신 응답 필드는 [여권 텍스트 추출 개발가이드](https://apick.app/dev_guide/ocr_identi3)에서 확인하고, 인증키 발급은 [개발가이드 시작하기](https://apick.app/dev_guide/start), 서비스 소개는 [에이픽 바로가기](https://apick.app)에서 볼 수 있습니다.

![여권 OCR API 개인정보 점검표](images/g-ocr-passport-expiry-mrz-check/05.png)

*여권 정보를 다룰 때 점검할 항목을 정리한 도해입니다.*

#에이픽 #apick #여권OCRAPI #여권텍스트추출 #MRZ #여권만료일 #체크인자동화 #개발가이드
