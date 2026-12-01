---
id: apick-20261130-g-bldrgst-issue-chobon-vs-deungbon-api
title: 건축물대장 초본 발급 API, 등본과 호출·응답 차이 비교 #에이픽 #건축물대장초본발급API #등본초본비교
labels: [건축물대장 초본 발급 API, 건축물대장 초본, 등본 초본 비교, 에이픽, 건축물대장 초본 발급, 건축물대장 초본 API, 건축물대장 등본 초본 차이, req_building_register_cho, 건축물대장 PDF 발급, 건축물대장 발급 API]
status: ready
---
매매나 경매 물건을 검토하는 팀은 건물마다 초본을 떼어 소유자와 변동 사항을 확인하는 일을 반복합니다. 건축물대장 초본 발급 API는 에이픽이 접수형으로 제공하는 발급 API로, 건물 주소를 보내면 초본 발급을 접수하고 결과 조회용 transactionId 를 돌려줍니다. 이 글은 같은 묶음의 등본 발급 API와 무엇이 같고 무엇이 달라지는지, 두 문서를 모두 받을 때의 비용과 저장 방법을 표로 비교합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다.

![건축물대장 초본 발급 API 소개와 호출 주소 화면](images/g-bldrgst-issue-chobon-vs-deungbon-api/01.png)

*개발가이드 상단에 초본 발급 접수 설명과 POST 주소, 접수 20P·결과 80P 요금이 보입니다.*

## 건축물대장 초본 발급 API 한눈에

[건축물대장 초본 발급](https://apick.app/dev_guide/data_building_register_cho) 개발가이드는 "이용자 인증 없이 요청한 주소의 대장을 발급하고, 결과 조회에 쓸 transactionId 를 바로 돌려줍니다"라고 소개합니다. 이름·생년월일·휴대전화번호를 받지 않으며 사용자 승인 단계도 없습니다. 문서가 적은 도입 효과는 소유자와 변동 내역까지 확인, 발급 절차를 화면 안에서 완료, 계약 검토 자료로 바로 사용이고, 사용처는 경매 물건 권리 분석, 매매 계약 전 소유자 확인, 법무·세무 검토 자료 준비입니다.

| 항목 | 내용 |
|---|---|
| 발급 접수 | POST https://apick.app/rest/req_building_register_cho |
| 결과 조회 | POST https://apick.app/rest/get_building_register_cho |
| 한 번 호출 | /rest/building_register_cho (문서 본문 설명) |
| 응답의 product 값 | building_register_cho |
| 결과 키 | result.buildingRegisterDocCho |
| 기본 단가 | 접수 20P / 결과 80P |

## 등본 API와 같은 것, 다른 것

문서를 나란히 놓으면 초본 API는 경로 이름, 상품 코드, 결과 키, 파일명, 소개 문구가 다르고 입력과 요금, 흐름은 같습니다.

| 비교 항목 | 등본 발급 | 초본 발급 |
|---|---|---|
| 접수 경로 | /rest/req_building_register | /rest/req_building_register_cho |
| 조회 경로 | /rest/get_building_register | /rest/get_building_register_cho |
| 소스 유형(type) | BUILDING_REGISTER | BUILDING_REGISTER_CHO |
| 결과 키 | buildingRegisterDoc | buildingRegisterDocCho |
| 예시 파일명 | 건축물대장(등본).pdf | 건축물대장(초본).pdf |
| 요청 파라미터 | 11개, 필수 2 | 11개, 필수 2 |
| 요금 | 접수 20P, 결과 80P | 접수 20P, 결과 80P |
| 소개 문구 | 서류 없이 데이터로 받기 | 소유자 표시까지 함께 |

문서는 등본과 초본의 법적 차이나 기재 항목의 차이를 따로 설명하지 않습니다. 초본 소개문이 소유자와 변동 사항을 강조하지만 응답 규격을 보면 소유자정보가 등본 문서에도 같은 형태로 정의되어 있으니, 어느 쪽이 내 업무에 맞는지는 발급 문서의 기재 사항을 공식 안내로 확인해서 고르세요. 이 글은 두 문서의 법적 효력을 판단하지 않습니다. 필드 이름이 같다고 값이 같다는 뜻도 아닙니다.

![건축물대장 초본 발급 API 등본 초본 비교 도해](images/g-bldrgst-issue-chobon-vs-deungbon-api/02.png)

*등본과 초본의 파일명과 단가를 비교한 표입니다.*

## 입력은 등본과 같은 11개, 초본에서 고르는 값

필수는 address(시도·시군구를 뺀 도로명과 건물번호)와 ledgerSe(일반 또는 집합) 두 개입니다. 선택 항목은 addrSe(01 도로명, 02 지번), ground(지상·지하·공중), bubun(부번), dngNo·dngNm·hoNm(동 코드·동명·호명), kind(일반일 때 총괄·일반·다가구), part(집합일 때 총괄·표제부·전유부·임대형기숙사), receive(수령방법)입니다. 아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 단독주택이나 다가구 건물이라는 가정으로 일반 대장의 다가구를 골랐습니다.

```javascript
// 접수 후 폴링하는 예시: 등본·초본은 경로 접미사만 다릅니다
const BASE = 'https://apick.app/rest';
const headers = { Authorization: `Bearer ${process.env.APICK_API_KEY}` };

async function post(path, fields) {
  const form = new FormData();
  for (const [k, v] of Object.entries(fields)) form.append(k, v);
  const res = await fetch(`${BASE}/${path}`, { method: 'POST', headers, body: form });
  return (await res.json()).data;
}

async function issueCho(address) {
  const accepted = await post('req_building_register_cho', {
    address, addrSe: '01', ledgerSe: '일반', kind: '다가구',
  });
  const waits = [5, 10, 20, 30];
  for (let i = 0; i < 12; i++) {
    await new Promise(r => setTimeout(r, 1000 * waits[Math.min(i, 3)]));
    const data = await post('get_building_register_cho', { transactionId: accepted.transactionId });
    if (data.resultAvailable) return data.result;
    if (data.status === 'FAILED') throw new Error(data.errorCode || data.message);
  }
  throw new Error('대기 시간 초과');
}
```

문서가 말하는 종류별 표시 내용은 일반 대장의 일반이 "본인 건물만 표시", 다가구가 "다가구주택의 대장", 집합 대장의 표제부가 "해당 지번에 있는 동 표시", 전유부가 "동의 호수 표시"입니다. 대장 구분이 일반이면 kind 를, 집합이면 part 를 보내는 구조라 두 값을 함께 채우지 않도록 화면에서 분기하세요.

## 두 문서를 모두 받을 때의 비용

접수 성공 때 20P, 결과 최초 반환 때 80P가 차감되므로 한 건의 성공은 100P입니다. 기간 배수는 적용되지 않습니다. 등본과 초본은 서로 다른 상품이라 각각 접수와 결과가 따로 과금됩니다.

| 상황 | 계산 | 합계 |
|---|---|---|
| 초본 1건 성공 | 20P + 80P | 100P |
| 같은 주소의 등본·초본 각 1건 | 100P + 100P | 200P |
| 10개 주소의 초본 | 100P × 10 | 1,000P |
| 접수 후 발급 실패(FAILED) | 20P만 | 20P |
| 결과 수령 뒤 24시간 안 재조회 | 무료 | 0P |

위 합계는 문서의 단가를 곱한 계산이며 실제 차감은 응답의 api.cost 와 data.charged 를 기준으로 합니다. 접수 응답은 api.cost 20, 최초 결과 응답은 api.cost 80 으로 예시되어 있습니다. 동일 계정·동일 상품의 접수는 기존 transactionId 를 재사용할 수 있다고 하니, 같은 주소를 중복 접수하는 버튼 연타는 서비스 쪽에서 막아 두세요.

![건축물대장 초본 발급 API 비용 계산 도해](images/g-bldrgst-issue-chobon-vs-deungbon-api/03.png)

*초본 1건 100P, 등본과 함께 200P, 접수 후 실패 20P, 재조회 무료를 정리했습니다.*

## 결과 저장 설계: 문서확인번호와 해시

SUCCESS 응답의 result 에는 문서확인번호, 발급일자(YYYYMMDD), 성명, 조건부 소유자정보, 발급문서(PDF를 base64 로 인코딩한 문자열), 문서파일명이 오고, 조건부로 문서해시(SHA-256)와 문서크기가 옵니다. 거절되면 조회결과에 기관 안내 문구가 옵니다. 문서는 이 PDF가 직인과 문서확인번호가 찍힌 발급본이며 열람본이 아니라고 설명합니다.

결과는 24시간만 보관되고 그 뒤에는 errorCode=RESULT_EXPIRED 가 오므로 받는 즉시 저장해야 합니다. 저장 단위는 문서확인번호, 발급일자, 문서해시, 파일 경로, 접수 시각의 transactionId 를 한 줄에 묶는 방식을 생각할 수 있습니다. 나중에 파일이 바뀌지 않았는지 문서해시와 다시 계산한 SHA-256 을 비교하는 용도로 쓸 수 있다고 문서가 안내합니다. 해시가 조건부로만 오므로 값이 없을 때는 서비스 쪽에서 직접 계산해 기록하는 대안도 있습니다.

## 실패와 재시도 규칙

오류 처리는 등본과 같은 표를 씁니다. 같은 상품의 앞선 요청이 처리 중이면 429, 결과를 청구하는 순간 포인트가 부족하면 402 이고 이때는 충전 후 같은 transactionId 로 다시 조회하며 결과는 24시간 보관됩니다. 접수 때 포인트가 모자라면 HTTP 200 이어도 result.error 에 부족 문구가 오므로 성공으로 처리하면 안 됩니다. 발급하지 못한 경우는 status=FAILED, errorCode=COLLECT_FAILED 이고 결과 단가가 발생하지 않으며, 기관 서비스 점검은 errorCode=SERVICE_MAINTENANCE 와 maintenance=true 로 구분됩니다. 점검은 입력 오류가 아니므로 입력을 고치지 말고 점검이 끝난 뒤 접수부터 다시 합니다. 서버 처리 중 HTTP 424 가 올 수 있고 그때는 본문의 오류를 확인하되 접수를 자동 반복하지 말라고 문서가 적습니다.

## 개인정보와 문서의 불일치

초본 응답의 소유자정보에는 성명, 주민(법인)등록번호(문서 원본의 마스킹 그대로), 주소, 소유권지분, 변동일자, 변동원인이 담깁니다. 개인 소유자의 정보가 포함될 수 있으니 조회 목적과 근거를 확인하고, 받은 문서는 서비스의 개인정보 처리방침에 맞게 보관·파기하며 접근 권한을 업무 담당자로 제한하세요. 관련 법령은 직접 확인해야 하며 이 글은 법률·세무 판단을 하지 않습니다.

문서에서 확인되는 어긋남도 있습니다. 요청 예시의 address 는 HRD-0000-0000 이지만 설명의 예는 세종대로 110 입니다. 상태표와 오류표에 사용자 승인·5분 만료 문구가 남아 있어 인증 없는 이 API에는 해당하지 않는 공통 문구로 보입니다. 상단은 전체 2개 경로라고 하면서 본문은 한 번 호출 경로도 설명합니다. 동 코드를 구하는 동 목록 조회 API의 이름은 문서에 없습니다. 이 점들은 실제 응답과 api.cost 로 확인하는 것이 안전합니다.

![건축물대장 초본 발급 API 호출 단계와 단가 화면](images/g-bldrgst-issue-chobon-vs-deungbon-api/04.png)

*스크롤한 화면에 접수와 결과 조회 경로, 문서 준비 시간, 단가가 보입니다.*

## 건축물대장 초본 발급 API 활용 장면(기획 예시)

기획 예시로, 부동산 투자 검토 도구가 후보 물건의 주소를 입력받아 초본을 접수하고 폴링으로 PDF를 받은 뒤 문서확인번호를 검토 기록에 붙이는 흐름을 생각할 수 있습니다. 문서가 제시한 활용 사례도 초본 PDF로 건축물 개요를 확인하기, 표제부 항목을 계약 상대가 준 자료와 대조하기, 문서확인번호를 확인 기록에 남기기입니다. 권리 분석과 계약 판단은 변호사·법무사 같은 전문가의 영역이므로 도구는 문서를 가져오고 정리해 보여 주는 데까지로 선을 긋는 것이 좋습니다.

![건축물대장 초본 발급 API 결과 저장 항목 점검표](images/g-bldrgst-issue-chobon-vs-deungbon-api/05.png)

*초본 PDF와 함께 남길 값을 다섯 줄로 정리했습니다.*

## 자주 묻는 질문

**건축물대장 초본 발급에서 어떤 자료를 받나요?**
문서확인번호, 발급일자, 성명, 조건부 소유자정보, PDF 원본(base64)과 파일명이며 조건부로 SHA-256 해시와 문서 크기가 옵니다.

**건축물대장 초본 발급의 조회 비용은 어떻게 확인하나요?**
접수 20P와 결과 80P가 기본 단가입니다. 실제 차감은 api.cost 와 data.charged 로 확인하고, 결과를 받은 뒤 24시간 안의 재조회는 무료입니다.

**건축물대장 초본 발급 자료가 비어 있으면 어떻게 처리하나요?**
거절되면 조회결과에 기관 안내 문구가 오고, 조회 실패는 status=FAILED 로 결과 단가가 발생하지 않습니다. data.message 안내를 보고 입력을 고친 뒤 접수부터 다시 합니다.

**등본 발급 API와 같은 키로 호출하나요?**
같은 Bearer 키와 form-data 방식이며 경로만 다릅니다. 등본은 req_building_register, 초본은 req_building_register_cho 입니다.

## 마무리

건축물대장 초본 발급 API는 등본 API와 같은 입력·요금 구조에 경로와 결과 키만 달라, 한 함수로 두 문서를 처리하는 구성이 가능합니다. 접수 20P와 결과 80P, 24시간 보관을 기준으로 저장과 재시도를 설계하세요. 원문은 [건축물대장 초본 발급 공식 문서](https://apick.app/dev_guide/data_building_register_cho)에서 확인하고, 서비스 소개는 [에이픽 바로가기](https://apick.app)에서 볼 수 있습니다. 가격·조건은 2026-11-30 공개 화면 기준이며 이용 전 다시 확인하세요.

#에이픽 #apick #건축물대장초본 #초본발급API #등본초본차이 #발급접수API #문서해시 #개발가이드
