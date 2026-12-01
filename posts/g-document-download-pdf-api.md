---
id: apick-20261130-g-document-download-pdf-api
title: 문서 PDF 다운로드 API, DOCX와 비교한 선택 기준과 요금 #에이픽 #PDF다운로드API #문서API
labels: [문서 PDF 다운로드 API, PDF 다운로드 API, PDF 변환 API, 에이픽, 문서 PDF 변환, document_download_pdf, DOCX PDF 비교, 문서 재다운로드 무료, 에이픽 문서 API, apick PDF]
status: ready
---
수신자가 고치면 안 되는 안내문이나 인쇄해서 보관할 문서는 서식이 고정된 파일이 필요합니다. 문서 PDF 다운로드 API는 에이픽 문서함에서 편집한 문서를 PDF로 받는 경로이고, 문서는 "기존 문서 구매 권리를 사용합니다"라고 설명합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리해, DOCX·PDF·번들 가운데 무엇을 고를지와 Node.js로 PDF를 저장하는 방법, 요금 규칙을 한 번에 비교할 수 있게 만든 설명서입니다.

![문서 PDF 다운로드 API 개발가이드 상단 화면, 요금 표시](images/g-document-download-pdf-api/01.png)

*개발가이드 상단에는 PDF 다운로드 주소와 JSON·파일 응답, 최초 100P 요금이 표시됩니다.*

## 문서 PDF 다운로드 API 한눈에

[개발가이드의 PDF 다운로드 쪽](https://apick.app/dev_guide/document_download_pdf)에 적힌 사양입니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/document_download_pdf |
| 인증 | Bearer 키 |
| 요청 | application/json |
| 응답 | JSON · 파일(정상은 application/octet-stream 파일 직접 응답) |
| 요금 | 최초 100P · 같은 내용 재다운로드 무료 |
| 설명 | 현재 문서를 PDF로 받습니다. 기존 문서 구매 권리를 사용합니다 |

"왜 PDF인가"를 문서는 이렇게 설명합니다. 수신자가 고치면 안 되는 문서는 서식이 고정된 형식이 필요하고, PDF로 받으면 서식이 흐트러지지 않게 전달하거나 인쇄할 수 있다는 것입니다. 도입 효과로는 서식이 고정된 파일로 전달, 편집 없이 열람, 인쇄용으로 바로 사용 세 가지가 적혀 있습니다.

## DOCX와 PDF, 번들 가운데 고르는 기준

같은 문서 묶음에는 출력 형식이 세 가지로 나와 있습니다. 문서에 적힌 설명을 기준으로 비교하면 다음과 같습니다.

| 구분 | 호출 경로 | 문서의 설명 | 어울리는 경우 |
|---|---|---|---|
| DOCX | document_download | 편집한 문서를 DOCX로 받음 | 받는 쪽이 오피스 프로그램에서 더 고쳐야 할 때 |
| PDF | document_download_pdf | 서식이 고정된 파일로 전달 | 제출·인쇄·보관처럼 고치면 안 되는 문서 |
| 번들 | document_download_bundle | DOCX와 첨부 ZIP 제공 | 문서와 첨부 자료를 함께 건네야 할 때 |

세 경로 모두 "기존 문서 견적의 version과 content_hash를 사용"하며, "같은 문서의 구매한 내용은 출력 형식이 달라도 보관기간 내 다시 다운로드할 수 있다"고 문서가 밝힙니다. 번들의 요금과 파라미터는 이 글이 정리한 PDF 쪽 문서에 적혀 있지 않으므로 여기서는 이름과 역할만 언급합니다.

## 요청 파라미터: DOCX와 같은 네 개

| 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|
| document_id | string | 필수 | 내 문서 ID |
| version | integer | 필수 | 문서 표는 공통 문구, 작성 순서 설명은 document_quote의 version |
| content_hash | string | 필수 | 견적 응답의 내용 해시 |
| request_id | string | 필수 | 중복 방지 요청 ID, UUID 권장 |

파라미터 이름과 필수 여부가 DOCX 다운로드와 똑같아서, 같은 요청 본문 생성 함수를 두고 주소만 바꿔 호출하는 구조로 만들 수 있습니다. 응답을 저장할 때의 확장자만 `.pdf`로 달라집니다.

## 호출 예시: curl과 Node.js

문서가 보여 주는 최소 요청은 응답을 `document.pdf`로 저장합니다.

```bash
curl --fail-with-body --request POST "https://apick.app/rest/document_download_pdf" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header "Content-Type: application/json" \
  --data-binary @document-request.json \
  --output document.pdf
```

```json
{"document_id":"YOUR_DOCUMENT_ID","version":1,"content_hash":"YOUR_CONTENT_HASH","request_id":"YOUR_REQUEST_ID"}
```

다음 Node.js 코드는 문서의 파라미터 표를 바탕으로 이 글이 구성한 예시이며, 에이픽 문서의 Node.js 탭 코드와 다를 수 있습니다. 정상 응답은 바이너리 파일이므로 `arrayBuffer()`로 받아 저장하고, JSON 오류일 때만 문자열로 읽습니다.

```js
import { writeFile } from "node:fs/promises";
import { randomUUID } from "node:crypto";

const res = await fetch("https://apick.app/rest/document_download_pdf", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.APICK_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    document_id: "YOUR_DOCUMENT_ID",
    version: 1,
    content_hash: "YOUR_CONTENT_HASH",
    request_id: randomUUID(),
  }),
});

const type = res.headers.get("content-type") ?? "";
if (res.ok && !type.includes("json")) {
  await writeFile("document.pdf", Buffer.from(await res.arrayBuffer()));
} else {
  console.error(res.status, await res.text()); // JSON 오류 문구를 그대로 기록
}
```

![문서 PDF 다운로드 API와 DOCX·번들 선택 기준 비교](images/g-document-download-pdf-api/02.png)

*DOCX, PDF, 번들 세 가지 출력 형식의 경로와 어울리는 경우를 비교했습니다.*

## 요금: 기존 구매 권리를 쓰는 방식

헤더의 요금은 "최초 100P · 같은 내용 재다운로드 무료"입니다. 문서가 말하는 규칙을 시나리오로 나눠 계산해 봅니다. 아래는 문서에 적힌 규칙만 적용한 기획 예시입니다.

| 시나리오 | 문서 규칙으로 읽은 결과 |
|---|---|
| 확정한 문서를 PDF로 처음 받음 | 최초 100P |
| 같은 내용을 PDF로 다시 받음 | 보관기간 안에서 무료 |
| 같은 내용을 먼저 DOCX로 구매한 뒤 PDF도 필요 | 같은 문서의 구매 내용은 출력 형식이 달라도 보관기간 내 다시 받을 수 있다는 설명에 해당 |
| 내용을 고친 뒤 새로 받음 | 새로운 다운로드 가격 확인 필요 |
| 파일 생성 실패 | 차감 없음 |

세 번째 줄은 문서 문장을 그대로 적용한 것이지만, 실제 과금은 응답의 `api.cost`로 확인하라고 문서가 안내합니다. 처음 연동할 때는 소액 테스트로 `api.cost`가 0P로 찍히는지 확인하는 절차를 권합니다. 보관기간은 최초 저장 또는 마지막 수정·다운로드 후 14일이며, 기한이 지나면 문서와 파일이 삭제됩니다.

## 오류 확인과 파일 저장 주의

이 경로의 오류 코드 절은 DOCX 다운로드와 같은 구성입니다. 인증·포인트 오류로 잘못된 API 키와 허용되지 않은 IP, 비활성화된 계정은 401, 일시적 확인 실패는 424이고, 포인트가 부족하면 HTTP 200이어도 `result.error`가 있으면 실패입니다. 파일 응답 API이므로 HTTP 상태만 보고 "200이면 PDF"라고 가정하지 말고 Content-Type을 확인해야 합니다. 정상 응답의 본문은 파일로 저장하라고 문서가 안내합니다.

## 활용 장면(기획 예시)

**제출용 PDF 변환.** 공공 제출이나 외부 기관 제출처럼 서식이 흐트러지면 안 되는 문서를 마지막 단계에서 PDF로 받습니다. 문서의 "제출용 PDF 변환" 용도와 맞는 흐름입니다.

**고객 안내문 발송.** 안내문을 PDF로 받아 이메일 첨부로 보냅니다. 첨부 전에 파일을 직접 열어 줄바꿈과 표가 의도대로인지 확인하는 단계를 두는 것이 좋습니다. 변환 결과의 상세는 공개 문서에 적혀 있지 않습니다.

**인쇄·보관용 파일.** 인쇄본과 보관본이 같은 파일이어야 할 때 한 번 받은 PDF를 자체 저장소에 두고, 같은 내용이면 에이픽에서 다시 받지 않는 방식도 가능합니다. 에이픽 쪽 보관은 14일이므로 장기 보관은 서비스 쪽 저장소가 맡아야 합니다.

![문서 PDF 다운로드 API 알아둘 점, 출력과 가격 안내 화면](images/g-document-download-pdf-api/03.png)

*스크롤한 화면에는 문서 작성 순서와 JSON 예시, 첨부·출력 안내가 보입니다.*

## 선택 전에 확인할 점

- PDF 변환 결과의 글꼴·쪽 나눔 같은 세부 품질은 2026-11-30 공개 문서에 적혀 있지 않습니다. 중요한 문서는 샘플로 먼저 확인하세요.
- PDF는 수신자가 고치기 어렵다는 점이 장점이지만, 그만큼 수정 요청이 오면 문서함에서 고친 뒤 새 견적으로 다시 받아야 합니다.
- 서명·도장 이미지가 PDF에도 반영되는지는 이 문서에 적혀 있지 않습니다. 필요하면 먼저 시험하세요.

![문서 PDF 다운로드 API 요금과 보관기간 도해](images/g-document-download-pdf-api/04.png)

*최초 100P, 같은 내용 재다운로드 무료, 보관 14일, 필수 파라미터 4개입니다.*

## 자주 묻는 질문

**Q. DOCX를 구매했으면 PDF는 추가 비용이 없나요?**
문서는 같은 문서의 구매한 내용은 출력 형식이 달라도 보관기간 내 다시 다운로드할 수 있다고 설명합니다. 실제 과금은 `api.cost`로 확인하세요.

**Q. PDF 다운로드에만 필요한 별도 파라미터가 있나요?**
없습니다. `document_id`·`version`·`content_hash`·`request_id` 네 개가 모두 필수이고 DOCX와 같습니다.

**Q. 파일이 아니라 JSON이 돌아와요.**
실패하면 JSON 오류가 올 수 있다고 문서가 안내합니다. `data.error`나 `result.error` 문구를 확인하고, 입력 오류는 값을 고친 뒤 다시 요청하세요.

**Q. 서식 자동작성 API로도 PDF를 받을 수 있나요?**
서식 자동작성(`form_document`)은 별도 경로이며 `format` 기본값이 pdf이고 PDF·DOCX·HWPX·RTF가 100P라고 같은 문서 묶음에 적혀 있습니다. 문서함 문서의 PDF와는 호출 방식이 다릅니다.

![문서 PDF 다운로드 API 활용 장면 도해](images/g-document-download-pdf-api/05.png)

*문서가 밝힌 용도를 바탕으로 한 PDF 활용 장면 네 가지입니다.*

## 마무리

`document_download_pdf`는 DOCX와 같은 네 파라미터로 서식이 고정된 PDF를 받는 경로이고, 기존 구매 권리를 써서 같은 내용의 재다운로드가 무료라는 점이 비용 설계의 핵심입니다. 가입은 [에이픽 바로가기](https://apick.app)에서, 최신 사양은 [문서 PDF 다운로드 API 개발가이드](https://apick.app/dev_guide/document_download_pdf)에서 확인하세요.

#에이픽 #apick #PDF다운로드API #문서PDF변환 #PDF변환API #DOCX비교 #document_download_pdf #개발가이드
