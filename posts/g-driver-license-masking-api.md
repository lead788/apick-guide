---
id: apick-20261130-g-driver-license-masking-api
title: 운전면허증 마스킹 API, 면허번호 추출과 뒷자리 가림을 한 번에 #에이픽 #운전면허증마스킹API #면허증사본마스킹
labels: [운전면허증 마스킹 API, 운전면허증 개인정보 마스킹, 면허증 사본 마스킹, 에이픽, 운전면허증 주민번호 가리기, 운전면허증 정보 추출, 외국인 국내 운전면허증, apick, identity_document_driver_license]
status: ready
---
렌터카·카셰어링 회원 등록이나 배달 라이더 지원 서류 접수처럼 운전면허증 사진을 매일 받는 서비스는 사본을 어떻게 보관하느냐가 곧 개인정보 부담입니다. 이 글은 에이픽의 운전면허증 마스킹 API가 면허증 앞면 이미지 한 장에서 면허 정보를 텍스트로 읽고, 주민등록번호 뒷자리 6자리를 가린 PNG를 함께 돌려주는 방식을 응답 구조 중심으로 정리합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다.

![운전면허증 마스킹 API 개발가이드 첫 화면, 에이픽 apick](images/g-driver-license-masking-api/01.png)

*개발가이드 첫 화면에 POST 주소와 기본 단가 30P, 운전면허증 마스킹 도입 효과 안내가 보입니다.*

## 운전면허증 마스킹 API가 한 번에 돌려주는 것

개발가이드의 제공 정보는 이렇게 설명합니다. 주민등록번호가 인쇄된 운전면허증 앞면 이미지 하나를 보내면, 한 번의 호출로 성명·주민등록번호 앞 6자리·뒷자리 첫 숫자·면허번호·발급일자·암호일련번호를 읽어 주고, 주민등록번호 뒷자리 6자리를 가린 PNG 이미지(Base64)를 함께 돌려줍니다. 즉 "읽기(추출)"와 "가리기(마스킹)"가 한 호출로 끝납니다. 별도의 운전면허증 텍스트 추출(OCR)과 이미지 텍스트 추출 API가 관련 API 목록에 따로 있으므로, 이 글에서는 마스킹이 붙은 이 경로만 다룹니다.

## 호출 개요

| 항목 | 문서 표기 |
|---|---|
| 메서드·주소 | POST `https://apick.app/rest/identity_document_driver_license` |
| 인증 | Bearer 키 |
| 요청 형식 | form-data (multipart/form-data) |
| 응답 | JSON |
| 기본 요금 | 30P · 건당 |
| 업로드 제한 | 이미지 최대 50MB, PNG 또는 JPEG만 지원 |

요청 파라미터는 `image` 하나(file, 필수)입니다. 주민등록번호(또는 외국인등록번호)가 인쇄된 운전면허증 앞면 이미지 하나이며 PNG 또는 JPEG만 받습니다. 주민등록번호가 인쇄되지 않은 면허증은 가릴 대상이 없어 실패한다는 입력 조건도 문서에 있습니다.

## 호출 예시

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 파일 이름은 가상입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/identity_document_driver_license' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form 'image=@./driver_license.jpg'
```

응답에서 마스킹 이미지를 파일로 저장하는 부분은 이렇게 구성할 수 있습니다. 이 코드는 응답 구조(`data.result.masked_image`가 Base64)를 바탕으로 만든 설계 예시입니다.

```python
import base64, requests

with open("driver_license.jpg", "rb") as f:
    res = requests.post(
        "https://apick.app/rest/identity_document_driver_license",
        headers={"Authorization": "Bearer YOUR_API_KEY"},
        files={"image": f},
    ).json()

if res["data"].get("success") == 1:
    png = base64.b64decode(res["data"]["result"]["masked_image"])
    open("masked.png", "wb").write(png)
```

![운전면허증 마스킹 API 한 번의 호출 결과, 정보 추출과 가림](images/g-driver-license-masking-api/02.png)

*추출과 마스킹이 한 호출로 처리되는 구성입니다.*

## 응답 구조: fields와 masked_image

성공 응답의 `data.result`에는 다음이 들어 있습니다.

| 필드 | 문서 설명 |
|---|---|
| document_type | 문서 종류. 이 API는 driver_license |
| fields.name | 성명 |
| fields.rrn_front | 주민등록번호 앞 6자리 |
| fields.rrn_back_first | 뒷자리 첫 숫자 |
| fields.license_number | 면허번호(11-22-333333-44 형식) |
| fields.issue_date | 발급일자 |
| fields.serial_number | 암호일련번호 |
| masked_image | 뒷자리 6자리를 가린 PNG (Base64) |
| image_mime | image/png |
| elapsed_ms | 처리 시간(밀리초) |

문서의 응답 예시는 가상의 값(예시 이름, 6자리 날짜 형식)으로 적혀 있습니다. 중요한 주의가 하나 있습니다. `issue_date`와 `serial_number`는 null일 수 있으므로 필수 값으로 다루면 안 됩니다. 또한 응답 필드 표에는 "하위 필드 11개 더 보기"가 접혀 있어, 이 글은 화면에서 확인한 범위만 적었습니다.

가려지는 것은 주민등록번호 뒷자리 6자리이고, 뒷자리 첫 숫자는 `rrn_back_first`로 따로 돌려줍니다. 사본에는 첫 숫자도 남지 않는지, 어떤 위치를 가리는지에 대한 자세한 설명은 문서에 적혀 있지 않으니 결과 이미지를 직접 눈으로 확인하세요.

## 외국인 국내 운전면허증

외국인이 국내에서 발급받은 운전면허증도 같은 경로로 요청합니다. 번호는 외국인등록번호이며 같은 필드(`rrn_front`, `rrn_back_first`)로 돌려줍니다. 뒷자리 첫 숫자가 5~8이면 외국인등록번호입니다. 이때 `fields.name`은 면허증에 인쇄된 영문 대문자 표기 그대로라는 점이 한국인 면허와 다릅니다. 이름 비교나 중복 확인 로직을 만들 때 대소문자와 표기 차이를 고려해야 합니다.

![운전면허증 마스킹 API 제공 정보와 cURL 요청 예제 화면](images/g-driver-license-masking-api/03.png)

*스크롤한 화면에 제공 정보, 외국인 국내 운전면허증 안내, POST 주소와 cURL 예제가 보입니다.*

## 개인정보 유의

운전면허증 이미지에는 성명, 주민등록번호, 면허번호 등 민감한 정보가 모두 담깁니다. 이 API는 본인 또는 위임받은 이용자의 동의를 전제로 한 접수 업무에서 쓰는 것이며, 사본을 받기 전에 수집 목적과 보관 기간을 안내하고 동의를 받아야 합니다. 문서가 내세우는 효과는 "주민번호 뒷자리 노출을 처음부터 차단"하는 것이지만, 가려진 사본만 남기고 원본 이미지를 어떻게 처리할지는 서비스 운영자가 정해야 하는 부분입니다. 원본을 호출 직후 삭제하는 절차, 추출한 면허번호와 성명의 저장 범위를 미리 정하세요. 문서에 보관 기간·마스킹 정책이 별도로 적혀 있지 않으므로 화면 하단 개인정보처리방침과 개인정보 처리위탁 부속약정 메뉴를 확인하고, 관련 법령은 직접 확인하세요. 법률 판단은 전문가 영역입니다.

## 오류 코드와 대응

| HTTP | 코드 | 문서 의미·조치 |
|---|---|---|
| 400 | OCR_IMAGE_MISSING | 이미지 파일 첨부 |
| 400 | OCR_UNSUPPORTED_IMAGE | PNG·JPEG 형식으로 변환 |
| 413 | OCR_IMAGE_TOO_LARGE | 50MB 이하로 줄여 다시 전송 |
| 422 | IDENTITY_TEXT_UNREADABLE | 글자가 선명한 문서 전체 이미지 다시 업로드 |
| 400 | IDENTITY_DOCUMENT_MISMATCH | 요청한 종류와 맞는 신분증 업로드 |
| 424 | IDENTITY_PROCESSING_FAILED | 잠시 후 다시 시도하거나 문의 |

실패 응답은 `data.success` 0, `api.cost` 0을 유지하며 `data.error_code`로 원인을 구분합니다. 문서 안에서 어긋나 보이는 부분이 하나 있습니다. 알아둘 점에는 크기 제한 초과 시 "HTTP 413과 REQUEST_TOO_LARGE 오류"라고 적혀 있는데, 오류 표에는 같은 413이 OCR_IMAGE_TOO_LARGE로 나옵니다. 이 글은 해석하지 않고 병기합니다. 코드를 분기할 때는 HTTP 상태 413도 함께 보고, 실제로 오는 코드는 `data.error_code`로 기록해 확인하세요.

## 요금과 활용 장면 (기획 예시)

기본 단가는 30P·건당이고 실제 차감 금액은 `api.cost`로 확인합니다. 실패 응답은 과금되지 않는다고 적혀 있습니다. 문서가 "이런 곳에서 많이 씁니다"로 든 곳은 렌터카·카셰어링 회원 면허 등록, 배달·퀵 라이더 지원 서류 접수, 대리운전 기사 등록 서류 보관입니다. 아래는 기획 예시입니다.

- 앱에서 면허증 앞면을 촬영해 서버로 올립니다.
- 서버가 호출해 면허번호와 성명을 저장하고, 마스킹 PNG만 보관소에 넣습니다.
- 422가 오면 "카드 전체가 선명하게 나오도록 다시 촬영해 주세요"를 안내합니다. 이때 요금은 차감되지 않습니다.

![운전면허증 마스킹 API 단가 30P와 업로드 50MB 수치](images/g-driver-license-masking-api/04.png)

*요금, 업로드 제한, 가림 범위의 핵심 수치입니다.*

## 연동 전 점검표

![운전면허증 마스킹 API 연동 점검표, 면허증 사본 가림](images/g-driver-license-masking-api/05.png)

*운전면허증 마스킹을 연동할 때 확인할 다섯 가지입니다.*

- 이미지는 PNG·JPEG, 50MB 이하로 맞춥니다.
- issue_date·serial_number는 null을 허용합니다.
- 결과 PNG를 눈으로 확인하는 표본 검수 절차를 둡니다.

## 자주 묻는 질문

**PDF나 HEIC 면허증 사진도 보낼 수 있나요?**
문서는 PNG 또는 JPEG만 받는다고 적고 있습니다. 같은 묶음의 주민등록증 문서에는 PDF·HEIC는 PNG·JPEG로 바꿔 보내라는 안내가 있습니다.

**뒷면도 보내야 하나요?**
문서는 주민등록번호가 인쇄된 앞면 이미지 하나를 보내라고 안내합니다.

**암호일련번호는 항상 오나요?**
아닙니다. issue_date와 serial_number는 null일 수 있다고 문서에 적혀 있습니다.

**외국인 면허도 같은 주소로 보내나요?**
네. 같은 경로이며 뒷자리 첫 숫자가 5~8이면 외국인등록번호입니다.

## 마무리

운전면허증 마스킹 API는 읽기와 가리기를 한 번에 끝내는 대신, null 가능 필드와 오류 코드 표기 차이를 직접 챙겨야 하는 API입니다. 자세한 명세는 [에이픽 운전면허증 개인정보 마스킹 개발가이드](https://apick.app/dev_guide/identity_document_driver_license)와 [에이픽 홈](https://apick.app)에서 확인하세요.

#에이픽 #apick #운전면허증마스킹API #개인정보마스킹 #면허번호추출 #주민번호뒷자리 #렌터카회원등록 #개발가이드
