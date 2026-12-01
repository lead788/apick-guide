---
id: apick-20261130-g-ocr-residence-card-number-formats
title: 외국인등록증 OCR API, 영문 이름·등록번호 13자리 필드 정리 #에이픽 #외국인등록증OCRAPI #외국인등록번호
labels: [외국인등록증 OCR API, 외국인등록번호, OCR API, 에이픽, 외국인등록증 텍스트 추출, 외국인등록번호 13자리, 외국인 근로자 등록 자동화, 외국인 고객 가입 신분증 촬영, 신분증 OCR 날짜 형식, ocr_identi5]
status: ready
---
외국인 직원이나 외국인 고객의 영문 이름과 등록번호를 손으로 옮기다 철자 하나를 틀리면 급여 등록이나 계약 접수가 꼬입니다. 외국인등록증 OCR API는 외국인등록증 사진에서 영문 이름, 외국인등록번호, 발급일자를 항목별로 뽑아 입력칸을 채워 주는 API입니다. 이 글은 에이픽 개발가이드를 기준으로 번호가 앞 6자리·뒤 7자리·13자리 전체로 세 가지 형태로 오는 이유, 발급일자 형식이 다른 신분증 OCR과 어떻게 다른지, 필드 설명 문구에서 조심할 부분을 정리합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다.

![외국인등록증 OCR API 개발가이드 첫 화면](images/g-ocr-residence-card-number-formats/01.png)

*에이픽 개발가이드의 외국인등록증 텍스트 추출(OCR) API 화면 상단입니다.*

## 외국인등록증 OCR API 호출 개요

문서의 소개는 "외국인등록증 사진에서 주요 정보를 텍스트로 추출합니다"입니다. 외국인 고객 가입·계약 화면의 입력 자동 채움에 쓰며, 문서가 든 사용처는 외국인 근로자 급여·인사 등록, 외국인 대상 송금 앱 가입, 외국인 원룸 임대 계약 접수입니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/ocr_identi5 |
| 인증 | Authorization 헤더의 Bearer 키 |
| 요청 형식 | multipart/form-data (파일 첨부) |
| 응답 형식 | JSON |
| 기본 단가 | 12P, 이미지를 판독한 호출 건당 (2026-11-30 개발가이드 화면 기준) |
| 입력 | image 하나. 첨부 이미지 합계 최대 50MB |

요청 파라미터는 image 하나이고 필수입니다. 서버가 판독 가능한 크기로 이미지를 최적화하므로 지나치게 큰 해상도는 정확도를 높이지 않고 처리시간만 늘릴 수 있습니다. 제한을 넘으면 HTTP 413과 REQUEST_TOO_LARGE 오류가 오고 요금은 차감되지 않습니다.

## 응답 필드: name, rrn1, rrn2, rrn, made_date

성공하면 data.result에 다섯 항목이 들어옵니다. 문서의 필드 설명을 그대로 옮깁니다.

| 필드 | 형식 | 설명(문서 기준) |
|---|---|---|
| data.result.name | string | 이름(영문). 찾지 못하면 null |
| data.result.rrn1 | string | 번호 앞 6자리(생년월일). OCR이 읽은 값을 그대로 반환하며 문서가 훼손되면 일부가 비어 있을 수 있음 |
| data.result.rrn2 | string | 번호 뒤 7자리. 성별·지역 코드 포함. 마스킹된 문서에서는 일부가 가려져 있을 수 있음 |
| data.result.rrn | string | 외국인등록번호 13자리(하이픈 없음) |
| data.result.made_date | string | 발급일자 YYYY-MM-DD |
| data.raw_text | string | 이미지에서 읽은 전체 텍스트. 항목이 null일 때 직접 확인하는 용도 |
| data.success | integer | 1이면 정상 결과, 0이면 실패 또는 무료 응답 |

문서의 사용 예시 1번은 "data.result.rrn이 13자리 전체 번호입니다. 나눠 쓰려면 rrn1·rrn2를 씁니다"라고 안내합니다. 즉 입력칸이 한 개라면 rrn을, 두 개로 나뉘어 있다면 rrn1·rrn2를 쓰면 되고, 직접 이어 붙일 필요가 없습니다. 이 API에서 특히 눈에 띄는 점은 rrn1·rrn2의 설명 문구가 "주민등록번호"로 적혀 있다는 것입니다. 이 API가 외국인등록증용이라는 점을 고려하면 외국인등록번호 칸을 가리키는 것으로 읽히지만, 문구가 그렇게 적혀 있으니 이용 화면에서는 외국인등록번호라는 명칭으로 안내하고 소량으로 확인하세요. 번호가 하이픈 없는 13자리라는 설명은 rrn 필드에 대해서만 명시되어 있습니다.

![외국인등록증 OCR API 외국인등록번호 rrn 13자리 필드](images/g-ocr-residence-card-number-formats/02.png)

*번호와 발급일자 필드의 형태를 문서 기준으로 정리한 도해입니다.*

## 신분증 OCR 날짜 형식 비교

여러 신분증 OCR을 한 화면에서 처리한다면 날짜 형식 차이를 공통 코드에서 흡수해야 합니다. 아래는 각 문서의 설명과 예시 응답 모양을 비교한 것입니다.

| 신분증 OCR | 날짜 필드 | 형식(문서 기준 또는 예시 응답) |
|---|---|---|
| 주민등록증 | date | YYYYMMDD |
| 운전면허증 | birth_y·birth_m·birth_d | 연·월·일로 분리(예시 응답) |
| 여권 | made_date·exp_date·birth_date | 하이픈 없는 8자리(예시 응답) |
| 외국인등록증 | made_date | YYYY-MM-DD(문서 설명) |

외국인등록증만 발급일자에 하이픈이 들어갑니다. 날짜를 비교하거나 저장 형식을 맞출 때 같은 함수를 돌려쓰면 이 차이 때문에 오류가 생길 수 있습니다.

## 호출 예시

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 키는 YOUR_API_KEY로 표기했습니다. 문서의 사용 예시 1번과 같은 curl 요청입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/ocr_identi5' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form 'image=@./residence_card.jpg'
```

다음은 null 항목을 점검하고 로그에는 값을 남기지 않는 파이썬 예시입니다. 13자리 숫자 검사는 이 글이 만든 단순한 규칙입니다.

```python
import os
import re
import requests

with open("residence_card.jpg", "rb") as f:
    res = requests.post(
        "https://apick.app/rest/ocr_identi5",
        headers={"Authorization": "Bearer " + os.environ["APICK_API_KEY"]},
        files={"image": ("residence_card.jpg", f, "image/jpeg")},
        timeout=60,
    )

body = res.json()
data = body.get("data", {})
if data.get("error"):
    print("실패:", data["error"], "과금:", body["api"]["cost"])   # 과금 0
else:
    r = data["result"]
    checks = {
        "name": bool(r.get("name")),
        "number13": bool(re.fullmatch(r"\d{13}", r.get("rrn") or "")),
        "made_date": bool(re.fullmatch(r"\d{4}-\d{2}-\d{2}", r.get("made_date") or "")),
    }
    bad = [k for k, ok in checks.items() if not ok]
    # 값은 화면 입력칸에만 채우고 로그에는 검사 결과만 남긴다.
    print("재촬영 또는 직접 입력 필요 항목:", bad, "차감:", body["api"]["cost"])
```

Node.js에서는 같은 요청을 FormData와 Blob으로 만듭니다.

```javascript
import fs from "node:fs";

const form = new FormData();
form.append("image", new Blob([fs.readFileSync("residence_card.jpg")], { type: "image/jpeg" }), "residence_card.jpg");

const res = await fetch("https://apick.app/rest/ocr_identi5", {
  method: "POST",
  headers: { Authorization: "Bearer " + process.env.APICK_API_KEY },
  body: form,
});
const { data, api } = await res.json();
console.log(data.error ?? Object.keys(data.result), api.cost);
```

## 판독 실패 항목 처리와 과금

문서의 사용 예시 2번은 이름이 길거나 두 줄로 인쇄된 카드에서 일부 항목을 못 읽는 경우를 다룹니다. null인 항목은 data.raw_text에서 사용자가 직접 확인해 입력하도록 하라는 것이 권장 처리입니다. 판독이 끝난 호출은 일부 항목이 null이어도 과금되고, 파일이 없거나 이미지가 아니거나 판독에 실패하면 data.error로 응답하며 요금은 차감되지 않습니다.

| 상황 | 응답 | 과금 | 권장 처리 |
|---|---|---|---|
| 일부 항목 null | data.success 1, 해당 필드 null | 12P | raw_text를 참고해 사용자가 직접 확인·입력 |
| 파일 없음·이미지 아님 | data.error | 0 | image 필드와 JPG·PNG 확인 |
| 읽을 수 없는 이미지 형식 | data.error | 0 | JPG로 변환해 재전송 |
| 일시적 처리 실패 | data.error | 0 | 잠시 후 한 번만 재요청 |

파일 형식 오류는 HTTP 400, 첨부 누락·문서 처리 실패는 HTTP 424이며 별도의 data.code는 보장되지 않습니다. 인증 오류는 잘못된 키·허용되지 않은 IP·비활성 계정이 401이고, 포인트 부족은 HTTP 200으로 오면서 result.error 문구가 담깁니다.

![외국인등록증 OCR API 업로드 제한과 이용 전 확인](images/g-ocr-residence-card-number-formats/03.png)

*아래로 스크롤한 개발가이드 화면입니다.*

## 개인정보 유의 단락

외국인등록증에는 영문 이름과 외국인등록번호가 들어 있어 노출되면 피해가 큰 개인정보입니다. 이 API는 본인(또는 위임받은 이용자)이 직접 촬영해 올리는 흐름에서, 이용자의 동의를 받은 뒤 쓰는 것을 전제로 설계해야 합니다. 문서는 rrn1·rrn2가 OCR이 읽은 값을 그대로 반환한다고 하며, 응답 값을 가려서 돌려준다는 안내는 없습니다. 특히 rrn 필드는 13자리 전체 번호이므로 로그나 분석 도구에 남지 않게 해야 합니다. 외국인 근로자 급여·인사 등록처럼 번호 저장이 필요한 업무라도 저장 항목과 보관 기간, 접근 권한은 관련 법령과 내부 지침을 확인해 정하세요.

- 응답 값은 화면 입력칸에 채우는 데 쓰고, 서버 로그·오류 추적 도구에 남기지 않습니다.
- raw_text는 이름 줄과 번호 줄이 함께 담길 수 있으므로 저장하지 않는 쪽을 기본으로 합니다.
- 이미지 보관본의 번호를 가려야 한다면 [외국인등록증 개인정보 마스킹 개발가이드](https://apick.app/dev_guide/identity_document_residence_card)를 검토합니다.
- 이 글의 예시 값은 모두 자리표시이며 실제 번호를 쓰지 않았습니다.

법령 해석은 전문가 영역이며 이 글은 법률 자문이 아닙니다.

## 활용 장면(기획 예시)

아래는 문서가 든 사용처를 바탕으로 한 기획 예시이며 실제 고객 사례가 아닙니다. 외국인 근로자를 한 달에 150명 등록하는 인사 시스템이 등록증을 한 번씩 판독해 모두 성공하면 호출은 150건, 12P씩 1,800P입니다. 그중 이름이 길어 두 줄로 인쇄된 카드 때문에 15명이 한 번 더 찍는다면 호출이 15건 늘어 1,980P가 됩니다. 문서는 이 API가 진위 확인 API와 함께 쓰기 쉽다고 설명하며, 에이픽에는 등록번호와 발급일자로 확인하는 [외국인등록증 진위확인 개발가이드](https://apick.app/dev_guide/identi_card5)가 따로 있습니다. rrn과 made_date가 그 입력으로 이어지는 값이라는 점이 설계의 출발점입니다. 진위확인 단가는 해당 문서에서 확인하세요.

![외국인등록증 OCR API 발급일자 형식 신분증 OCR 비교](images/g-ocr-residence-card-number-formats/04.png)

*신분증 OCR 4종의 날짜 형식 차이를 정리한 도해입니다.*

## 문서에서 확인되지 않거나 어긋나는 부분

- rrn1·rrn2의 설명이 "주민등록번호 앞 6자리·뒤 7자리"로 적혀 있습니다. 외국인등록증용 API이므로 외국인등록번호를 뜻하는 것으로 읽히지만 문구는 그대로입니다. rrn 필드는 "외국인등록번호 13자리"로 적혀 있습니다.
- 요청 파라미터 표는 image가 JPG·PNG·WEBP를 지원한다고 적지만, 오류 대처 표는 JPG·PNG 이미지로 보내라고 적습니다. WEBP 지원은 이 문서만으로 확인되지 않습니다.
- 영주증·거소신고증 같은 다른 종류의 카드를 지원하는지는 문서에 적혀 있지 않습니다.
- 지원하는 이름 표기 방식(영문 외 표기)과 뒷면 처리 여부는 문서에 없습니다.

## 자주 묻는 질문

**번호를 한 칸으로 받을 수 있나요?**
data.result.rrn이 13자리 전체 번호(하이픈 없음)입니다. 나눠 쓰려면 rrn1·rrn2를 쓰라고 문서가 안내합니다.

**발급일자 형식은 무엇인가요?**
data.result.made_date는 YYYY-MM-DD 형식입니다.

**이름이 null이면 어떻게 하나요?**
data.raw_text에서 사용자가 직접 확인해 입력하도록 하라고 문서가 안내합니다. 이 호출은 과금됩니다.

**진위 확인까지 한 번에 되나요?**
이 API는 글자 추출까지입니다. 문서는 진위 확인 API와 함께 쓰기 쉽다고만 설명하며 진위 확인은 별도 API입니다.

## 마무리와 공식 문서 링크

외국인등록증 OCR API는 12P에 영문 이름과 등록번호, 발급일자를 돌려줍니다. 번호의 세 가지 형태, 발급일자의 하이픈, 필드 설명 문구를 먼저 정리해 두면 가입·계약 화면에 안전하게 붙일 수 있습니다. 최신 응답 필드는 [외국인등록증 텍스트 추출 개발가이드](https://apick.app/dev_guide/ocr_identi5)에서 확인하고, 인증키 발급은 [개발가이드 시작하기](https://apick.app/dev_guide/start), 서비스 소개는 [에이픽 바로가기](https://apick.app)에서 볼 수 있습니다.

![외국인등록증 OCR API 개인정보 점검표](images/g-ocr-residence-card-number-formats/05.png)

*외국인등록번호를 다룰 때 점검할 항목을 정리한 도해입니다.*

#에이픽 #apick #외국인등록증OCRAPI #외국인등록번호 #외국인등록증텍스트추출 #신분증OCR #개인정보유의 #개발가이드
