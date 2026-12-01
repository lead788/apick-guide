---
id: apick-20261130-g-document-download-docx-api
title: 문서 DOCX 다운로드 API, 견적 해시로 파일 받는 순서 #에이픽 #DOCX다운로드API #문서API
labels: [문서 DOCX 다운로드 API, DOCX 다운로드 API, 문서 견적, 에이픽, 워드 파일 다운로드 API, document_download, content_hash 견적, 문서 재다운로드 무료, 에이픽 문서 API, apick DOCX]
status: ready
---
문서 DOCX 다운로드 API는 편집이 끝난 문서를 다른 프로그램에서 열거나 제출용으로 건네야 할 때 쓰는 파일 출력 경로입니다. 에이픽의 `document_download`는 JSON이 아니라 파일 본문을 그대로 돌려주고, 최초 한 번은 100P지만 같은 문서의 구매한 내용은 보관기간 안에 다시 받아도 무료입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했으며, 견적에서 받은 `content_hash`를 넣는 순서와 응답을 파일로 저장하는 방법에 초점을 맞춥니다.

![문서 DOCX 다운로드 API 개발가이드 상단, 최초 100P 요금](images/g-document-download-docx-api/01.png)

*개발가이드 상단에는 POST 주소와 JSON·파일 응답, 최초 100P·재다운로드 무료 요금이 표시됩니다.*

## 문서 DOCX 다운로드 API 사양 요약

[개발가이드의 DOCX 다운로드 쪽](https://apick.app/dev_guide/document_download)에 적힌 사양입니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/document_download |
| 인증 | Bearer 키 |
| 요청 | application/json (요약 칸은 form-data로 표기) |
| 응답 | JSON · 파일. 정상 응답은 파일 직접 응답(application/octet-stream) |
| 요금 | 최초 100P · 같은 내용 재다운로드 무료 |
| 설명 | 편집한 문서를 DOCX로 받습니다 |

응답 형식 칸이 "JSON · 파일"인 이유는 정상일 때만 파일이 오고, 실패하면 JSON 오류가 올 수 있기 때문입니다. 문서도 "HTTP 상태와 Content-Type을 먼저 확인하세요"라고 안내합니다.

## 요청 파라미터 4개는 모두 필수

| 이름 | 타입 | 필수 | 문서 설명 |
|---|---|---|---|
| document_id | string | 필수 | 내 문서 ID. 빼거나 빈 값이면 요청 거부 |
| version | integer | 필수 | 문서 표의 설명은 "요청한 제품의 세대·버전"이라는 공통 문구, 작성 순서 설명은 document_quote의 version |
| content_hash | string | 필수 | 견적 응답의 내용 해시 |
| request_id | string | 필수 | 중복 방지 요청 ID, UUID 권장, 재시도는 같은 값 |

`version` 칸의 설명은 다른 API에서 가져온 공통 문구라 문서 버전과 곧바로 연결되지 않습니다. 같은 문서 묶음의 작성 순서 설명이 "document_quote의 version과 content_hash를 document_download에 전달하면 DOCX를 받습니다"라고 하므로, 견적 응답에서 받은 값을 그대로 쓰는 것으로 읽는 것이 안전합니다.

## 견적에서 다운로드까지 값이 넘어가는 순서

다운로드 요청에 필요한 `version`과 `content_hash`는 사용자가 직접 정하는 값이 아니라 견적 단계에서 받는 값입니다.

1. 문서를 `document_create`로 만들고 `document_update`로 저장합니다(수정은 현재 `version`을 넣고, 충돌은 409).
2. `document_quote`로 견적을 받습니다. 견적은 무료입니다.
3. 견적 응답의 `version`과 `content_hash`를 `document_download`에 넣습니다.

내용이 바뀌면 새로운 다운로드 가격을 확인하라고 문서가 알려 주므로, 사용자가 문서를 고친 뒤에는 견적을 다시 받아야 합니다. 견적이 무료인 구조이기 때문에 "다운로드 직전 견적 재확인"을 습관으로 두어도 비용 부담이 없습니다.

![문서 DOCX 다운로드 API 견적에서 파일 저장까지 순서](images/g-document-download-docx-api/02.png)

*견적에서 받은 version·content_hash를 다운로드 요청에 넣는 흐름입니다.*

## 호출 예시: 응답을 파일로 저장하기

문서의 최소 요청은 응답을 `--output document.docx`로 바로 저장합니다.

```bash
curl --fail-with-body --request POST "https://apick.app/rest/document_download" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header "Content-Type: application/json" \
  --data-binary @document-request.json \
  --output document.docx
```

```json
{"document_id":"YOUR_DOCUMENT_ID","version":1,"content_hash":"YOUR_CONTENT_HASH","request_id":"YOUR_REQUEST_ID"}
```

실패가 JSON으로 올 수 있으니, 아래는 이 글이 문서의 파라미터를 바탕으로 구성한 확인용 스크립트 예시입니다. 응답 헤더를 따로 저장해 Content-Type부터 보고 파일 이름을 정합니다.

```bash
curl --silent --show-error --request POST "https://apick.app/rest/document_download" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header "Content-Type: application/json" \
  --data-binary @document-request.json \
  --dump-header response.headers --output result.bin

head -n 1 response.headers
grep -i '^content-type' response.headers

  # Content-Type 이 JSON 이면 result.bin 은 오류 본문이니 내용을 먼저 확인하세요.
  # 파일 응답이면 확장자를 붙여 보관합니다.
mv result.bin document.docx
```

`--fail-with-body`를 쓰면 HTTP 오류 때 본문까지 받을 수 있고, 위 확인용 스크립트는 헤더를 눈으로 확인하는 방식입니다. 둘 중 하나를 고르면 되며, 자동화에서는 상태 코드가 200이고 Content-Type이 JSON이 아닐 때만 `.docx`로 이름을 바꾸는 분기를 두면 됩니다.

## 응답과 오류: 파일이냐 JSON이냐

| 상황 | 문서에 적힌 처리 |
|---|---|
| 정상 | 파일 본문. 본문을 파일로 저장 |
| 잘못된 API 키 | 401. Authorization: Bearer 헤더 확인 |
| 허용되지 않은 IP | 401. 마이페이지의 허용 IP 설정과 요청 서버 IP 확인 |
| 포인트 부족 | HTTP 200이어도 result.error가 있으면 실패, 과금 없음 |
| 일시적 확인 실패 | 424. 잠시 후 다시 시도 |
| 폼 입력 오류 | FORM_DATA_INVALID(400), FORM_DATA_FIELD_CONFLICT(400), MULTIPART_LIMIT_OR_PARSE_ERROR(400·413) |

보관 안내에는 없는 문서·만료 문서는 404, 잔액 부족은 402로 알려 준다고도 적혀 있습니다. 포인트 부족이 문서 안에서 HTTP 200과 402로 따로 표기되므로, 파일 저장 코드는 상태 코드만이 아니라 본문이 JSON 오류인지도 확인해야 합니다. 이 문서의 오류 코드 절에는 다른 API와 달리 `data.error` 업무 실패 설명이 따로 나오지 않습니다.

## 요금: 최초 100P와 무료 재다운로드

- 같은 문서에서 구매한 내용은 보관기간 안에 무료로 다시 받을 수 있습니다.
- 내용이 바뀌면 새로운 다운로드 가격을 확인해야 합니다.
- 실패한 파일 생성은 차감이 없습니다.
- 문서는 최초 저장 또는 마지막 수정·다운로드 후 14일 보관되며, 열기와 변경 없는 저장은 기한을 연장하지 않습니다.
- 같은 문서의 구매 내용은 PDF(`document_download_pdf`)나 DOCX와 첨부 ZIP(`document_download_bundle`)처럼 출력 형식이 달라도 보관기간 안에 다시 받을 수 있다고 문서가 설명합니다.

비용 예시(기획 예시)로, 한 문서를 확정해 처음 받을 때 100P가 들고, 같은 내용을 같은 날 다시 받으면 0P입니다. 문서를 두 번 고쳐 매번 새로 받는다면 가격 규칙을 다시 확인해야 하며, 이 문서만으로 수정 횟수별 금액을 단정할 수는 없습니다.

![문서 DOCX 다운로드 API 알아둘 점, 견적과 다운로드 안내 화면](images/g-document-download-docx-api/03.png)

*스크롤한 화면에는 document_quote와 document_download를 잇는 작성 순서 설명이 보입니다.*

## 활용 장면(기획 예시)

**제출용 문서 확보.** 사용자가 편집을 끝내고 제출 버튼을 누를 때만 견적을 받아 100P를 확인시키고, 승인하면 다운로드합니다. 승인 화면에 "같은 내용은 14일 안에 무료로 다시 받을 수 있음"을 함께 보여 주면 불필요한 중복 요청을 줄일 수 있습니다.

**오피스 프로그램에서 계속 편집.** DOCX는 표준 파일이라 다른 편집 프로그램에서 열어 마무리하는 경로로 쓸 수 있습니다. 다만 편집을 외부에서 이어간 내용은 에이픽 문서함의 내용과 별개이므로, 최종본의 기준을 어디에 둘지 정해야 합니다.

**고객에게 파일 전달.** 받은 파일을 서버에서 고객 전달용으로 저장한다면 개인정보가 들어간 파일의 보관 기간과 접근 권한을 별도로 정해야 합니다. 에이픽 쪽 보관(14일)과 서비스 쪽 보관은 서로 다른 문제입니다.

![문서 DOCX 다운로드 API 요금 규칙 비교 도해](images/g-document-download-docx-api/04.png)

*처음 다운로드, 재다운로드, 내용 변경, 실패 때의 요금 규칙을 비교했습니다.*

## 구현 점검 목록

- `version`과 `content_hash`는 견적 응답에서 받은 값을 그대로 전달합니다.
- 응답 본문을 문자열로 변환하지 말고 바이너리로 저장합니다(문서가 파일 직접 응답이라고 안내).
- 저장 전에 HTTP 상태와 Content-Type을 확인합니다.
- 같은 요청의 재시도에는 같은 `request_id`를 씁니다.
- 인증키는 서버 환경변수에 두고 브라우저·앱에 넣지 않습니다.

![문서 DOCX 다운로드 API 파일 저장 점검 체크리스트](images/g-document-download-docx-api/05.png)

*파일 응답을 안전하게 저장하기 위한 다섯 가지 확인 항목입니다.*

## 자주 묻는 질문

**Q. 같은 문서를 다시 받으면 또 100P인가요?**
같은 문서에서 구매한 내용은 보관기간 안에 무료로 다시 받는다고 적혀 있습니다. 내용이 바뀌면 새 가격을 확인해야 합니다.

**Q. 필수 파라미터는 몇 개인가요?**
`document_id`·`version`·`content_hash`·`request_id` 네 개가 모두 필수입니다.

**Q. 응답이 깨진 파일로 저장돼요.**
정상 응답은 파일 본문이고 실패 시 JSON 오류가 올 수 있다고 문서가 안내합니다. 저장한 파일을 텍스트로 열어 JSON 오류 문구가 아닌지 먼저 보세요.

**Q. 편집한 내용이 DOCX에 어떻게 반영되는지 보장되나요?**
2026-11-30 공개 문서에는 서식별 변환 결과가 자세히 적혀 있지 않습니다. 중요한 문서는 받은 파일을 직접 열어 확인하세요.

## 마무리

`document_download`는 견적의 `version`·`content_hash`를 넣어 DOCX 파일을 받는 경로이고, 최초 100P 뒤 같은 내용은 보관기간 안에 무료로 다시 받는 구조입니다. 가입은 [에이픽 바로가기](https://apick.app)에서, 최신 사양은 [문서 DOCX 다운로드 API 개발가이드](https://apick.app/dev_guide/document_download)에서 확인하세요.

#에이픽 #apick #DOCX다운로드API #문서다운로드API #워드파일API #content_hash #document_download #개발가이드
