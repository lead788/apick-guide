---
id: apick-20261130-g-document-download-bundle-api
title: 문서 ZIP 다운로드 API, DOCX와 첨부를 한 파일로 받는 법 #에이픽 #문서ZIP다운로드API #문서API
labels: [문서 ZIP 다운로드 API, 문서 묶음 다운로드, DOCX 첨부 ZIP, 에이픽, 문서 첨부 ZIP 다운로드, document_download_bundle, DOCX 첨부 묶음 다운로드, 문서 묶음 다운로드 API, content_hash 견적, 에이픽 문서 API]
status: ready
---
문서 ZIP 다운로드 API는 작성한 문서와 거기에 붙여 둔 증빙 파일을 흩어 놓지 않고 압축 파일 하나로 받아 전달하거나 보관하려는 서비스를 위한 경로입니다. 에이픽의 `document_download_bundle`은 DOCX와 첨부를 ZIP으로 돌려주며, 기존 문서 구매 권리를 사용해 최초 100P, 같은 내용의 재다운로드는 무료입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했으며, 파일로 돌아오는 응답을 ZIP으로 저장하는 방법, 견적에서 받는 두 값, 문서 안에서 표기가 어긋나는 부분을 중심으로 설명합니다.

![문서 ZIP 다운로드 API 개발가이드 상단, 최초 100P 요금](images/g-document-download-bundle-api/01.png)

*개발가이드 상단에는 POST 주소와 JSON·파일 응답, 최초 100P·같은 내용 재다운로드 무료 요금이 표시됩니다.*

## 문서 ZIP 다운로드 API 사양 요약

[개발가이드의 문서·첨부 ZIP 다운로드 쪽](https://apick.app/dev_guide/document_download_bundle)에 적힌 기본 사양입니다. 화면 제목은 "문서·첨부 ZIP 다운로드 API"입니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/document_download_bundle |
| 인증 | Bearer 키 |
| 요청 형식 | 상단 요약은 form-data, 요청 칸은 application/json으로 표기 |
| 응답 | 상단 요약은 JSON · 파일, 응답 칸은 파일 직접 응답(application/octet-stream) |
| 경로 | 1개 |
| 요금 | 최초 100P · 같은 내용 재다운로드 무료 |
| 한 줄 설명 | DOCX와 첨부를 ZIP으로 받습니다. 기존 문서 구매 권리를 사용합니다 |

페이지의 소개 문구는 "문서와 첨부를 ZIP 하나로 받습니다"입니다. 문서와 첨부를 각각 받으면 파일이 흩어져 전달이 번거롭다는 점을 이유로 들고, 도입 효과로 문서와 첨부를 한 번에 받음, 전달 파일이 흩어지지 않음, 보관이 간편을 적었습니다. 자주 쓰는 곳은 제출 서류 묶음 전달, 고객 전달용 압축 파일, 업무 보관 묶음입니다.

## 요청 파라미터 4개는 모두 필수

| 이름 | 타입 | 필수 | 문서 설명 |
|---|---|---|---|
| document_id | string | 필수 | 내 문서 ID. 빼거나 빈 값으로 보내면 요청 거부 |
| version | integer | 필수 | 표의 설명은 "요청한 제품의 세대·버전"이라는 공통 문구, 예시 값은 1 |
| content_hash | string | 필수 | 견적 응답의 내용 해시 |
| request_id | string | 필수 | 중복 방지 요청 ID. UUID 권장, 재시도는 같은 값 |

`version`의 설명은 "버전에 따라 지원 길이·해상도·가격이 다릅니다"라는 다른 API에서 가져온 공통 문구여서 문서 버전을 뜻한다고 바로 읽기 어렵습니다. 같은 쪽의 "문서 작성 순서"는 "`document_quote`의 `version`과 `content_hash`를 `document_download`에 전달하면 DOCX를 받습니다"라고 적고, 첨부와 출력 설명은 "기존 문서 견적의 `version`과 `content_hash`를 사용"한다고 합니다. 그래서 이 글은 두 값을 견적 응답에서 받은 값 그대로 전달하는 것으로 읽습니다. 예시의 `1`은 설명 예시일 뿐 모든 문서에 1을 쓰라는 뜻이 아닙니다.

## 견적에서 ZIP까지 값이 넘어가는 순서

1. 문서를 만들고 편집한 뒤 `document_update`에 현재 `version`을 넣어 저장합니다(충돌은 409).
2. 필요한 증빙을 `document_attachment_add`로 붙입니다(문서당 5개, 파일당 10MB).
3. `document_quote`로 견적을 받습니다. 견적은 무료입니다.
4. 견적 응답의 `version`과 `content_hash`를 `document_download_bundle`에 넣고 새 `request_id`로 호출합니다.

내용이 바뀌면 새로운 다운로드 가격을 확인해야 하고, 문서를 수정하거나 첨부가 바뀌면 다시 검증해야 한다고 문서가 안내합니다. 첨부를 추가하거나 삭제한 뒤에는 견적을 다시 받는 순서로 두는 것이 문서의 흐름과 어긋나지 않습니다. 다만 견적 응답의 필드 구성은 이 쪽 문서에 적혀 있지 않으므로 견적 API의 개발가이드를 확인해야 합니다.

![문서 ZIP 다운로드 API 견적에서 ZIP 저장까지 순서](images/g-document-download-bundle-api/02.png)

*문서 저장, 첨부 추가, 견적, 묶음 호출, ZIP 저장으로 이어지는 순서입니다.*

## 호출 예시: 응답을 ZIP으로 저장하기

문서의 최소 요청은 `--output document.zip`으로 응답을 파일로 저장합니다.

```bash
curl --fail-with-body --request POST "https://apick.app/rest/document_download_bundle" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header "Content-Type: application/json" \
  --data-binary @document-request.json \
  --output document.zip
```

```json
{"document_id":"YOUR_DOCUMENT_ID","version":1,"content_hash":"YOUR_CONTENT_HASH","request_id":"YOUR_REQUEST_ID"}
```

문서는 정상 응답의 본문을 파일로 저장하고, 실패하면 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하라고 합니다. 아래는 이 글이 문서의 파라미터를 바탕으로 만든 예시이며 에이픽 제공 코드가 아닙니다. 헤더를 따로 저장해 확인한 뒤, ZIP으로 열 수 있는지 목록을 출력해 봅니다.

```bash
curl --silent --show-error --request POST "https://apick.app/rest/document_download_bundle" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header "Content-Type: application/json" \
  --data-binary @document-request.json \
  --dump-header bundle.headers --output bundle.bin

head -n 1 bundle.headers
grep -i '^content-type' bundle.headers

# Content-Type 이 JSON 이면 bundle.bin 은 오류 본문이니 먼저 내용을 확인합니다.
# 파일 응답이면 ZIP 으로 열 수 있는지 확인한 뒤 이름을 붙여 보관합니다.
unzip -l bundle.bin && mv bundle.bin document.zip
```

ZIP 안의 파일 이름이나 폴더 구조, 첨부가 하나도 없는 문서에서의 동작은 문서에 적혀 있지 않습니다. 위 `unzip -l`은 받은 파일이 실제 ZIP인지 확인하는 용도이며, 내용물의 규칙을 알려 주는 것은 아닙니다.

## 요금: 최초 100P와 무료 재다운로드

| 구분 | 문서에 적힌 내용 |
|---|---|
| 묶음 다운로드 | 최초 100P, 같은 내용 재다운로드 무료 |
| 출력 형식이 달라도 | 같은 문서의 구매한 내용은 보관기간 내 다시 다운로드 가능 |
| 내용이 바뀜 | 새로운 다운로드 가격을 확인 |
| 파일 생성 실패 | 차감 없음 |
| 저장·열기·목록·수정·삭제·견적 | 무료 |

문서가 "같은 문서의 구매한 내용은 출력 형식이 달라도 보관기간 내 다시 다운로드할 수 있다"고 쓰므로, DOCX를 먼저 구매했다면 묶음이나 PDF 형식으로 받을 때도 같은 구매 내용이 적용된다는 설명으로 읽힙니다. 정확한 가격 규칙은 `api.cost`와 요금정책에서 확인하세요.

계산 예시(기획 예시)입니다. 문서를 확정하고 ZIP을 처음 받을 때 100P, 같은 내용을 같은 기한 안에 다시 받으면 0P입니다. 첨부 하나를 바꾸면 내용이 바뀐 것이므로 새로운 가격을 확인해야 한다고 문서가 안내하니, 수정과 재다운로드를 반복하는 서비스는 비용이 늘어날 수 있다는 점을 화면에서 미리 알려 주는 것이 좋습니다. 첨부 변경이 "내용이 바뀜"에 해당하는지는 문서가 직접 쓰지 않으므로 견적 응답의 금액을 기준으로 하세요.

문서는 최초 저장 또는 마지막 수정·다운로드 후 14일간 보관하고, 열기와 변경 없는 저장은 기한을 연장하지 않습니다. 기한이 지나면 문서와 파일이 삭제되며, 이 경우 재다운로드도 어렵다고 보는 것이 안전합니다.

## 오류 응답과 이 문서의 차이

| 상황 | 문서에 적힌 처리 |
|---|---|
| 정상 | 파일 본문(application/octet-stream) |
| 유효하지 않은 API 키 | 401, Authorization: Bearer 헤더 확인 |
| 허용되지 않은 IP | 401, 마이페이지의 허용 IP 설정 확인 |
| 비활성화된 계정 | 401, 고객지원 문의 |
| 포인트 부족 | 오류표는 HTTP 200이어도 `result.error`가 있으면 실패, 보관 안내는 402, 과금 없음 |
| 일시적 확인 실패 | 424, 잠시 후 다시 시도 |
| 폼 입력 오류 | FORM_DATA_INVALID(400), FORM_DATA_FIELD_CONFLICT(400), MULTIPART_LIMIT_OR_PARSE_ERROR(400·413) |
| 없는 문서·만료 문서 | 404 |

이 문서의 오류 코드 절에는 다른 문서 API와 달리 `data.error` 업무 실패 설명이 따로 나오지 않습니다. 대신 정상 응답이 파일이므로 실패가 JSON으로 올 수 있다는 안내가 있습니다. 포인트 부족이 오류표에서는 HTTP 200으로, 보관 안내에서는 402로 서로 다르게 적혀 있으므로, 파일 저장 코드는 상태 코드만이 아니라 Content-Type과 본문이 JSON 오류인지도 함께 확인해야 합니다.

![문서 ZIP 다운로드 API 알아둘 점, 첨부와 출력 안내 화면](images/g-document-download-bundle-api/03.png)

*스크롤한 화면에는 document_download_bundle이 DOCX와 첨부 ZIP을 제공한다는 설명이 보입니다.*

## 활용 장면(기획 예시)

**제출 서류 묶음 전달.** 신청서 문서에 증빙 세 개를 붙인 뒤, 사용자가 "제출용 묶음 받기"를 누르면 견적을 보여 주고 승인하면 ZIP을 받아 담당자에게 전달하는 장면입니다. 승인 화면에 "같은 내용은 보관기간 안에 무료로 다시 받을 수 있음"을 함께 보여 주면 중복 요청을 줄일 수 있습니다.

**고객 전달용 압축 파일.** 받은 ZIP을 고객 메일이나 공유 링크로 보내는 장면입니다. ZIP에 개인정보가 담긴 증빙이 들어 있다면 서비스 쪽 보관 기간과 접근 권한을 따로 정해야 하며, 에이픽 쪽 14일 보관과 서비스 쪽 보관은 별개의 문제입니다.

**업무 보관 묶음.** 확정한 문서와 증빙을 한 파일로 보관하는 장면입니다. 최종본의 기준을 에이픽 문서함에 둘지, 받은 ZIP에 둘지 사전에 정해야 합니다.

![문서 ZIP 다운로드 API 100P와 필수 값 숫자](images/g-document-download-bundle-api/04.png)

*최초 요금과 재다운로드, 필수 값 개수, 문서 보관 기간을 숫자로 정리했습니다.*

## 구현 전 점검 목록

- 네 개 파라미터가 모두 필수이며, `version`과 `content_hash`는 견적 응답에서 받은 값을 그대로 전달합니다.
- 응답 본문을 문자열로 변환하지 말고 바이너리로 저장합니다.
- 저장 전에 HTTP 상태와 Content-Type을 확인하고, JSON이면 오류 본문으로 처리합니다.
- 첨부를 바꾼 뒤에는 견적을 다시 받습니다.
- 같은 요청의 재시도에는 같은 `request_id`를 씁니다.
- 인증키는 서버 환경변수에 두고 브라우저·앱에 넣지 않습니다.

![문서 ZIP 다운로드 API 파일 저장 점검 체크리스트](images/g-document-download-bundle-api/05.png)

*견적 값 전달, 바이너리 저장, 상태 확인, 재시도 ID, 키 보관의 다섯 가지 점검 항목입니다.*

## 자주 묻는 질문

**Q. ZIP 안에는 무엇이 들어 있나요?**
한 줄 설명에 DOCX와 첨부를 ZIP으로 받는다고 적혀 있습니다. 파일 이름이나 폴더 구조는 문서에 없습니다.

**Q. 같은 ZIP을 다시 받으면 또 100P인가요?**
같은 내용의 재다운로드는 무료라고 헤더와 가격 안내에 적혀 있습니다. 내용이 바뀌면 새로운 가격을 확인해야 합니다.

**Q. 응답이 깨진 파일로 저장돼요.**
정상 응답은 파일 본문이고 실패 시 JSON 오류가 올 수 있다고 문서가 안내합니다. 저장한 파일을 텍스트로 열어 JSON 오류 문구가 아닌지 먼저 보세요.

**Q. 필수 파라미터는 몇 개인가요?**
`document_id`, `version`, `content_hash`, `request_id` 네 개가 모두 필수입니다.

## 마무리

`document_download_bundle`은 견적의 `version`과 `content_hash`를 넣어 DOCX와 첨부를 ZIP 하나로 받는 경로이고, 최초 100P 뒤 같은 내용은 보관기간 안에 무료로 다시 받는 구조입니다. 가입은 [에이픽 바로가기](https://apick.app)에서, 최신 사양은 [문서·첨부 ZIP 다운로드 API 개발가이드](https://apick.app/dev_guide/document_download_bundle)에서 확인하세요.

#에이픽 #apick #문서ZIP다운로드API #document_download_bundle #첨부묶음 #content_hash #개발가이드 #문서API
