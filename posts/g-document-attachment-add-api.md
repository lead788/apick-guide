---
id: apick-20261130-g-document-attachment-add-api
title: 문서 첨부 추가 API, 문서당 5개·파일당 10MB와 base64 전송 #에이픽 #문서첨부추가API #문서API
labels: [문서 첨부 추가 API, 문서 첨부 API, base64 파일 업로드, 에이픽, document_attachment_add, 증빙 파일 첨부 API, base64 파일 업로드 API, 문서 파일 첨부 10MB, 에이픽 문서 API, apick 문서 첨부]
status: ready
---
문서 첨부 추가 API는 이미 저장해 둔 내 문서에 증빙 파일을 붙여, 나중에 문서와 자료를 한 묶음으로 내려받고 싶을 때 쓰는 경로입니다. 에이픽의 `document_attachment_add`는 문서당 5개, 파일당 10MB까지 첨부를 받고 요금은 무료입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했으며, 파일을 base64 문자열로 만들어 보내는 준비 과정과 한도 숫자를 해석하는 방법에 초점을 맞춥니다.

![문서 첨부 추가 API 개발가이드 상단, 무료 요금](images/g-document-attachment-add-api/01.png)

*개발가이드 상단에는 POST 주소와 Bearer 인증, 응답 형식, 무료 요금 표시가 보입니다.*

## 문서 첨부 추가 API 호출 개요

[개발가이드의 문서 첨부 추가 쪽](https://apick.app/dev_guide/document_attachment_add)에 적힌 기본 사양입니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/document_attachment_add |
| 인증 | Bearer 키 |
| 요청 형식 | 상단 요약은 form-data, 요청 칸은 application/json으로 표기 |
| 응답 | JSON |
| 경로 | 1개 |
| 요금 | 무료 |
| 한 줄 설명 | 내 문서에 파일을 추가합니다. 문서당 5개, 파일당 10MB입니다 |

페이지의 소개 문구는 "증빙 자료를 문서에 첨부합니다"이고, 도입 효과로 문서와 자료를 함께 보관, 묶음 다운로드로 한 번에 전달, 첨부 누락 감소를 듭니다. 자주 쓰는 곳으로는 신청서에 증빙 첨부, 계약서에 별첨 추가, 보고서에 자료 붙이기가 적혀 있습니다.

## 요청 파라미터 4개는 모두 필수

| 이름 | 타입 | 필수 | 문서 설명 |
|---|---|---|---|
| document_id | string | 필수 | 내 문서 ID. 빼거나 빈 값으로 보내면 요청 거부 |
| name | string | 필수 | 문서 설명 문구는 조회 API 공통 설명(성명·법인명)이고, 예시 값은 `홍길동` |
| base64 | string | 필수 | 파일의 base64, 최대 10MB 문자열. 빼거나 빈 값이면 요청 거부 |
| request_id | string | 필수 | 중복 방지 요청 ID. UUID 권장, 재시도는 같은 값 |

`name`의 설명 문구가 "조회 대상의 이름입니다. 개인 조회에서는 성명, 기업 조회에서는 법인명·상호"로 되어 있어 첨부 파일 이름을 뜻하는지 곧바로 알기 어렵습니다. 같은 쪽의 요청 예제는 `"name":"자료.txt"`로 파일 이름처럼 쓰고 있으므로, 예제를 기준으로 첨부 파일 이름을 넣는 값으로 읽는 것이 자연스럽습니다. 다만 이름에 확장자가 필요한지, 같은 이름을 여러 번 넣을 수 있는지는 문서에 적혀 있지 않습니다.

문서 예제의 `base64` 값 `7J6Q66OMOiDsnpHshLHsnpDqsIAg7ZmV7J247ZWgIOuCtOyaqQ==`는 UTF-8 한글 짧은 문장을 base64로 바꾼 문자열입니다. 내용은 중요하지 않고, 예제가 "파일 내용을 통째로 문자열로 바꿔 JSON 안에 넣는다"는 모양을 보여 준다는 점이 핵심입니다. 여기서 두 가지를 알 수 있습니다. 하나는 파일이 multipart 업로드가 아니라 JSON 문자열로 전달된다는 점이고, 다른 하나는 요청 본문의 크기가 파일 크기보다 커진다는 점입니다.

## 한도 숫자 읽기: 5개와 10MB

첨부 한도는 문서에 두 군데 다르게 적혀 있습니다.

| 위치 | 표기 |
|---|---|
| 한 줄 설명 | 문서당 5개, 파일당 10MB |
| `base64` 파라미터 | 파일의 base64, 최대 10MB 문자열 |

"파일당 10MB"가 원본 파일 크기인지, base64로 바꾼 문자열의 크기인지는 두 표기만으로 단정할 수 없습니다. base64는 원본보다 문자열이 커지므로 두 해석은 서로 다른 기준이 됩니다. 이 글은 어느 쪽이 맞는다고 적지 않습니다. 10MB에 가까운 파일을 다루는 서비스라면 사전에 테스트 API(에이픽 문서 하단 메뉴의 "테스트 API (포인트 없이 호출)")로 경계 크기를 확인하고, 안전하게 시작하려면 한도보다 충분히 작은 파일부터 올리는 것이 좋습니다.

문서 개수 한도(5개)를 넘으면 어떤 오류가 오는지는 이 문서에 적혀 있지 않습니다. 크기 초과는 오류표의 `MULTIPART_LIMIT_OR_PARSE_ERROR`(400·413)와 관련 있어 보이지만, "파일 크기·필드 개수를 확인하세요"라는 일반 안내이므로 첨부 한도 초과와 같은 코드인지는 알 수 없습니다.

![문서 첨부 추가 API 개수와 크기 한도 비교](images/g-document-attachment-add-api/02.png)

*개수와 크기 한도, 요금이 문서의 어느 위치에 어떻게 적혀 있는지 비교했습니다.*

## 호출 예시: 파일을 base64로 만들어 보내기

문서의 최소 요청은 JSON 파일을 보내는 형태입니다.

```bash
curl --fail-with-body --request POST "https://apick.app/rest/document_attachment_add" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header "Content-Type: application/json" \
  --data-binary @document-request.json
```

```json
{"document_id":"YOUR_DOCUMENT_ID","name":"자료.txt","base64":"7J6Q66OMOiDsnpHshLHsnpDqsIAg7ZmV7J247ZWgIOuCtOyaqQ==","request_id":"YOUR_REQUEST_ID"}
```

아래는 이 글이 문서의 파라미터를 바탕으로 만든 예시이며 에이픽 제공 코드가 아닙니다. 파일이 클 수 있으므로 base64 문자열을 명령행 인자에 직접 넣지 않고 JSON 파일로 저장한 뒤 `--data-binary @`로 보냅니다.

```bash
FILE="자료.txt"
B64=$(base64 -w0 "$FILE")   # macOS 는 base64 -i "$FILE" | tr -d '\n'
printf '{"document_id":"%s","name":"%s","base64":"%s","request_id":"%s"}' \
  "YOUR_DOCUMENT_ID" "$FILE" "$B64" "YOUR_REQUEST_ID" > document-request.json

curl --fail-with-body --request POST "https://apick.app/rest/document_attachment_add" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header "Content-Type: application/json" \
  --data-binary @document-request.json
```

Windows PowerShell에서는 `[Convert]::ToBase64String([IO.File]::ReadAllBytes("자료.txt"))`로 같은 문자열을 만들 수 있습니다. 파일 이름에 따옴표나 역슬래시가 들어가면 JSON이 깨지므로, 실제 코드에서는 JSON을 문자열 이어 붙이기가 아니라 JSON 직렬화 라이브러리로 만드세요.

이 API의 성공 응답 필드는 문서에 적혀 있지 않습니다. 문서의 응답 예시는 실제 호출이 아닌 업무 실패 형식(`data.error`, `data.success: 0`, `api.cost: 0`)뿐입니다. 그래서 첨부가 만들어졌을 때 첨부 ID가 응답으로 오는지도 이 문서만으로는 알 수 없습니다. 첨부 ID가 필요한 삭제 API 쪽 문서도 ID를 어디서 얻는지 적고 있지 않으므로, 이 값의 출처는 테스트 API로 확인해야 합니다.

## 요금과 보관: 무료, 그리고 14일

헤더의 요금은 무료입니다. 같은 문서 묶음의 가격 안내는 다음과 같습니다.

| 구분 | 문서에 적힌 내용 |
|---|---|
| 첨부 추가 | 무료 |
| 저장·열기·목록·수정·삭제·견적 | 무료 |
| 공개 API AI 작성 | 성공당 20P |
| DOCX 다운로드 | 최초 100P, 같은 문서의 구매 내용은 무료로 다시 받음 |
| 실패한 AI 작업과 파일 생성 | 차감 없음 |

문서는 최초 저장 또는 마지막 수정·다운로드 후 14일간 보관되고, 열기와 변경 없는 저장은 기한을 연장하지 않습니다. 기한이 지나면 문서와 파일이 삭제됩니다. 첨부를 추가하는 것이 이 14일 기한을 새로 시작시키는지는 문서에 적혀 있지 않습니다. 첨부가 많은 문서를 오래 두고 쓰는 서비스라면 보관 기한을 별도로 관리하세요.

## 오류 응답과 처리 기준

| 상황 | 문서에 적힌 처리 |
|---|---|
| 입력값 오류·대상 없음·일시 처리 불가 | `data.error`와 `data.success=0`, HTTP 400·404·408·424, `api.cost` 0 |
| 입력 오류(400) | 값을 고친 뒤 다시 요청 |
| 408·424 | 잠시 후 한 번 다시 시도, 짧은 간격의 자동 반복 금지 |
| 없는 문서·만료 문서 | 404 |
| 유효하지 않은 API 키·허용되지 않은 IP | 401 |
| 폼 입력 오류 | FORM_DATA_INVALID(400), FORM_DATA_FIELD_CONFLICT(400), MULTIPART_LIMIT_OR_PARSE_ERROR(400·413) |

포인트 부족은 오류표에 HTTP 200이어도 `result.error`가 있으면 실패라고, 보관 안내에는 402라고 따로 적혀 있습니다. 첨부 추가는 무료라서 포인트 부족과 직접 관련은 없어 보이지만, 코드에서는 상태 코드만 보지 말고 본문의 오류 문구도 함께 확인하세요.

## 활용 장면(기획 예시)

**신청서와 증빙을 한 번에 전달.** 사용자가 문서를 작성한 뒤 증빙 파일을 하나씩 붙이면, 나중에 DOCX와 첨부를 ZIP 하나로 받는 경로(`document_download_bundle`)로 전달 파일을 한 번에 만들 수 있다고 문서가 설명합니다. 첨부가 문서에 묶여 있으면 제출 때 짝을 맞추기 어렵다는 문제를 줄일 수 있습니다.

**계약서 별첨.** 계약서 본문 문서에 별첨 자료를 붙이는 장면입니다. 파일 개수 제한이 5개이므로 별첨이 많은 계약은 별첨 내용을 합쳐서 올리는 방식도 고려해야 하며, 합치는 도구는 이 API의 범위 밖입니다.

**내부 점검.** 첨부 직후 목록 API로 올라간 파일의 구성을 확인하는 단계를 둘 수 있습니다. 목록 API에 관해서는 별도 글에서 다룹니다.

![문서 첨부 추가 API 알아둘 점, 첨부와 출력 안내 화면](images/g-document-attachment-add-api/03.png)

*스크롤한 화면에는 첨부를 관리하는 API 이름과 문서 작성 순서 설명이 보입니다.*

## 문서 작성 흐름에서 이 API의 자리

문서의 "첨부와 출력" 설명에는 `document_attachment_add`·`list`·`remove`로 첨부를 관리하고, `document_download_pdf`는 PDF를, `document_download_bundle`은 DOCX와 첨부 ZIP을 제공한다고 적혀 있습니다. 검증 쪽 설명에는 문서를 수정하거나 첨부가 바뀌면 다시 검증해야 한다는 문장이 있어, 첨부를 추가한 뒤 확정(`document_finalize`)까지 갈 계획이라면 첨부 추가를 검증보다 앞에 두는 순서가 자연스럽습니다.

![문서 첨부 추가 API base64 파일 전송 순서](images/g-document-attachment-add-api/04.png)

*파일을 읽어 base64로 바꾼 뒤 네 개 필수 값을 채워 호출하는 순서입니다.*

## 구현 전 점검 목록

- 네 개 파라미터가 모두 필수이고, `request_id`는 같은 요청 재시도 때 같은 값을 씁니다.
- 파일은 base64 문자열로 바꾸어 JSON에 넣고, 한도(문서당 5개, 파일당 10MB)를 보내기 전에 확인합니다.
- `name`에는 예제처럼 첨부 파일 이름을 넣되, 정확한 규칙은 테스트 API로 확인합니다.
- 성공 응답 필드가 문서에 없으므로 응답 해석 코드는 확인 후에 작성합니다.
- 인증키는 서버 환경변수에 두고 브라우저·앱에 넣지 않습니다.

![문서 첨부 추가 API 구현 점검 체크리스트](images/g-document-attachment-add-api/05.png)

*필수 값, 한도, name 규칙, 응답 확인, 키 보관의 다섯 가지 점검 항목입니다.*

## 자주 묻는 질문

**Q. 한 문서에 몇 개까지 붙일 수 있나요?**
한 줄 설명에 문서당 5개, 파일당 10MB라고 적혀 있습니다.

**Q. 첨부 추가에도 포인트가 드나요?**
헤더 요금은 무료입니다. 실제 차감 금액은 응답의 `api.cost`로 확인하세요.

**Q. name에는 무엇을 넣나요?**
문서 설명 문구는 조회 API의 공통 문구이고 예제 값은 `자료.txt` 같은 파일 이름 형태입니다. 확실하지 않으면 테스트 API로 확인하세요.

**Q. 첨부를 붙인 뒤 문서의 기한은 어떻게 되나요?**
최초 저장 또는 마지막 수정·다운로드 후 14일이 문서에 적혀 있고, 첨부 추가가 기한을 바꾸는지는 적혀 있지 않습니다.

## 마무리

`document_attachment_add`는 문서 ID와 파일 이름, base64 파일 내용, 요청 ID 네 값으로 내 문서에 증빙을 붙이는 무료 경로입니다. 가입은 [에이픽 바로가기](https://apick.app)에서, 최신 사양은 [문서 첨부 추가 API 개발가이드](https://apick.app/dev_guide/document_attachment_add)에서 확인하세요.

#에이픽 #apick #문서첨부추가API #document_attachment_add #base64업로드 #증빙첨부 #개발가이드 #문서API
