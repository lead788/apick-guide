---
id: apick-20261130-g-id-card-masking-api-capture
title: 주민번호 마스킹 API, 주민등록증 뒷자리 가린 PNG와 4개 항목 받기 #에이픽 #주민번호마스킹API #주민등록증마스킹
labels: [주민번호 마스킹 API, 주민등록증 마스킹 API, 신분증 사본 마스킹, 에이픽, 주민등록증 개인정보 마스킹, 주민번호 뒷자리 가리기, 주민등록증 정보 추출, apick, identity_document_id_card]
status: ready
---
비대면 가입이나 계약 서류로 받은 주민등록증 사진을 그대로 저장하면 유출 사고 하나가 서비스 전체의 부담이 됩니다. 이 글은 에이픽의 주민번호 마스킹 API 중 주민등록증용 경로가 카드 앞면 이미지에서 성명·생년월일 형태의 앞 6자리·발급일자를 읽고, 주민등록번호 뒷자리 6자리를 가린 PNG를 돌려주는 방식을 촬영 조건과 실패 처리까지 묶어 정리합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다.

![주민번호 마스킹 API 주민등록증 개발가이드 첫 화면, 에이픽 apick](images/g-id-card-masking-api-capture/01.png)

*개발가이드 첫 화면에 POST 주소와 기본 단가 30P, 주민등록증 마스킹 도입 효과가 보입니다.*

## 주민번호 마스킹 API 중 주민등록증 경로의 역할

개발가이드 제목은 "주민등록증 개인정보 마스킹 API"이고 한 줄 소개는 "주민등록증의 지정 정보를 추출하고 주민등록번호 뒷자리 6자리를 마스킹합니다"입니다. 주민등록증 앞면 이미지 하나를 보내면 한 번의 호출로 성명·주민등록번호 앞 6자리·뒷자리 첫 숫자·발급일자를 읽고, 뒷자리 6자리를 가린 PNG(Base64)를 함께 돌려줍니다.

운전면허증·여권·외국인등록증에도 같은 마스킹 문서가 따로 있고, 이 글은 주민등록증 문서 하나만 다룹니다. 문서가 내세우는 도입 효과는 정보 추출과 가림 처리를 동시에 해결하고, 뒷자리 노출 없는 사본만 서버에 남기며, 검수 인력 없이 접수 흐름을 자동화하는 것입니다.

## 호출 개요

| 항목 | 문서 표기 |
|---|---|
| 메서드·주소 | POST `https://apick.app/rest/identity_document_id_card` |
| 인증 | Bearer 키 |
| 요청 형식 | form-data (multipart/form-data) |
| 응답 | JSON |
| 기본 요금 | 30P · 건당 |
| 업로드 제한 | 이미지 최대 50MB, PNG 또는 JPEG |

요청 파라미터는 `image`(file, 필수) 하나입니다. 주민등록증 앞면 이미지 하나이며 PDF·HEIC는 PNG·JPEG로 바꿔 보내라는 안내가 있습니다.

## 호출 예시

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/identity_document_id_card' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form 'image=@./id_card.jpg'
```

Node.js에서 호출하고 마스킹 PNG를 저장하는 설계 예시입니다. 응답 구조(`data.result.masked_image`가 Base64)를 바탕으로 만들었습니다.

```javascript
import fs from "node:fs";

const form = new FormData();
form.append("image", new Blob([fs.readFileSync("id_card.jpg")]), "id_card.jpg");

const res = await fetch("https://apick.app/rest/identity_document_id_card", {
  method: "POST",
  headers: { Authorization: "Bearer YOUR_API_KEY" },
  body: form,
}).then((r) => r.json());

if (res.data?.success === 1) {
  fs.writeFileSync("masked.png", Buffer.from(res.data.result.masked_image, "base64"));
}
```

![주민번호 마스킹 API 주민등록증 응답 구성, 4개 항목과 PNG](images/g-id-card-masking-api-capture/02.png)

*주민등록증 앞면에서 읽는 항목과 가린 이미지 구성입니다.*

## 응답 필드 4개와 masked_image

| 필드 | 문서 설명 |
|---|---|
| fields.name | 성명 |
| fields.rrn_front | 주민등록번호 앞 6자리 |
| fields.rrn_back_first | 뒷자리 첫 숫자 |
| fields.issue_date | 발급일자 |
| masked_image | 뒷자리 6자리를 가린 PNG(Base64) |
| image_mime | image/png |
| elapsed_ms | 처리 시간(밀리초) |

문서의 사용 예시는 "성명·생년월일·발급일자를 받는다"고 쓰는데 응답 필드에는 생년월일이라는 이름의 필드가 없고 앞 6자리 필드(`rrn_front`)가 있습니다. 이 글은 해석하지 않고 병기합니다. 응답 필드 표는 19개로 표시되며 "하위 필드 9개 더 보기"가 접혀 있어, 화면에서 확인한 범위만 적었습니다.

성공 처리 순서는 문서가 안내한 대로입니다. `data.success`가 1이면 `data.result.fields`에서 성명·rrn_front·issue_date를 저장하고, `data.result.masked_image`를 Base64 디코딩해 .png 파일로 보관합니다. 저장하는 필드 범위는 서비스 운영자가 정해야 합니다. 예를 들어 사본 보관만 필요하다면 필드는 저장하지 않고 PNG만 남기는 설계도 가능합니다.

## 촬영 조건: 발급일자까지 읽혀야 성공

입력 조건 안내는 이렇습니다. 카드 한 장이 잘리지 않게, 빛 반사나 손가락 가림 없이 글자가 선명하게 보이도록 촬영하세요. 발급일자까지 읽혀야 성공합니다. 이 문장은 앱의 촬영 안내 문구로 바로 옮길 수 있습니다.

| 촬영 문제 | 예상되는 결과(문서 기준) |
|---|---|
| 흐리거나 일부가 가려진 이미지 | IDENTITY_TEXT_UNREADABLE (HTTP 422), api.cost 0 |
| 주민등록증이 아닌 이미지 | IDENTITY_DOCUMENT_MISMATCH (HTTP 400) |
| 지원하지 않는 형식 | OCR_UNSUPPORTED_IMAGE (HTTP 400) |
| 50MB 초과 | OCR_IMAGE_TOO_LARGE (HTTP 413) |

![주민번호 마스킹 API 제공 정보와 cURL 요청 예제 화면](images/g-id-card-masking-api-capture/03.png)

*스크롤한 화면에 제공 정보 설명과 POST 요청 주소, cURL 요청 예제가 보입니다.*

## 개인정보 유의

주민등록증 이미지는 성명과 주민등록번호가 함께 찍힌 민감한 자료입니다. 이 API는 본인 또는 위임받은 이용자의 동의를 받아 접수하는 업무를 전제로 합니다. 촬영 전에 수집 목적과 보관 범위를 안내하고, 마스킹 결과가 나온 뒤 원본 이미지를 어떻게 처리할지 운영 절차를 정해 두어야 합니다. 앞 6자리와 뒷자리 첫 숫자는 응답으로 돌아오므로, 이 값을 로그나 분석 도구에 그대로 남기지 않는 것이 안전합니다. 문서에는 보관 기간과 마스킹 정책이 따로 적혀 있지 않으며, 화면 하단의 개인정보처리방침과 개인정보 처리위탁 부속약정 메뉴에서 이용 조건을 확인할 수 있습니다. 관련 법령은 직접 확인하고, 법률 판단은 전문가에게 문의하세요.

## 읽기 실패와 오류 처리

문서의 두 번째 사용 예시는 흐리거나 잘린 사진을 보냈을 때의 처리입니다. `data.error_code`가 IDENTITY_TEXT_UNREADABLE(HTTP 422)이면 카드 전체가 선명하게 보이도록 다시 촬영을 요청하고, 이때 `api.cost`는 0입니다. 실패 응답은 `data.success` 0, `api.cost` 0을 유지하며 `data.error_code`로 원인을 구분합니다. IDENTITY_PROCESSING_FAILED(HTTP 424)는 잠시 후 다시 시도하거나 문의하라고 안내합니다. 인증키 오류(401), 허용되지 않은 IP(401), 포인트 부족은 문서의 공통 표를 따릅니다.

문서 안에서 어긋나 보이는 부분이 하나 있습니다. 알아둘 점에는 크기 초과 시 "HTTP 413과 REQUEST_TOO_LARGE 오류가 반환된다"고 적혀 있는데, 오류 표는 413을 OCR_IMAGE_TOO_LARGE로 적습니다. 코드 분기는 HTTP 상태와 `data.error_code`를 함께 기록해 확인하세요.

## 활용 장면과 요금 (기획 예시)

문서가 든 곳은 핀테크 앱 비대면 가입 신분증 접수, 중고차 매매 계약 서류 사본 보관, 병원 접수 창구 신분증 사본 처리입니다. 아래는 기획 예시입니다.

- 가입 화면에서 카드 앞면을 촬영해 업로드합니다.
- 서버가 호출해 성공이면 마스킹 PNG만 보관하고, 422면 재촬영 화면으로 돌려보냅니다.
- 건당 30P이고 실패 응답은 차감되지 않으므로, 재촬영 횟수 제한만 두면 비용 관리가 단순합니다.

![주민번호 마스킹 API 촬영 문제별 오류 코드 비교](images/g-id-card-masking-api-capture/04.png)

*촬영과 파일 문제에 따라 돌아오는 오류 코드 표입니다.*

## 연동 전 점검표

![주민번호 마스킹 API 연동 점검표, 주민등록증 촬영 조건](images/g-id-card-masking-api-capture/05.png)

*주민등록증 마스킹을 연동할 때 확인할 다섯 가지입니다.*

- 이미지는 카드 앞면 한 장, PNG·JPEG, 50MB 이하입니다.
- PDF·HEIC는 변환해서 보냅니다.
- 원본 이미지 처리 절차를 먼저 정합니다.

## 자주 묻는 질문

**뒷면도 보내야 하나요?**
문서는 주민등록증 앞면 이미지 하나를 보내라고 안내합니다.

**뒷자리는 전부 가려지나요?**
문서는 주민등록번호 뒷자리 6자리를 가린 PNG를 돌려준다고 설명합니다. 뒷자리 첫 숫자는 필드로 따로 반환됩니다. 결과 이미지는 눈으로 한 번 확인하세요.

**읽기에 실패하면 요금이 나가나요?**
IDENTITY_TEXT_UNREADABLE 등 실패 응답은 api.cost가 0이라고 문서에 적혀 있습니다.

**발급일자가 안 읽히면 성공이 아닌가요?**
문서는 발급일자까지 읽혀야 성공이라고 안내합니다.

## 마무리

주민번호 마스킹 API의 주민등록증 경로는 촬영 품질이 곧 성공률인 API입니다. 촬영 안내 문구, 422 재촬영 흐름, 원본 이미지 처리 절차 세 가지를 먼저 정해 두세요. 자세한 명세는 [에이픽 주민등록증 개인정보 마스킹 개발가이드](https://apick.app/dev_guide/identity_document_id_card)와 [에이픽 홈](https://apick.app)에서 확인하세요.

#에이픽 #apick #주민번호마스킹API #주민등록증마스킹 #뒷자리가림 #신분증사본 #비대면가입 #개발가이드
