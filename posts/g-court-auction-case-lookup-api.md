---
id: apick-20261130-g-court-auction-case-lookup-api
title: 법원 경매 사건 조회 API, 사건번호·법원 입력과 응답 읽는 법 #에이픽 #경매사건조회API #매각기일
labels: [법원 경매 사건 조회 API, 경매 사건번호 조회, 부동산 API, 에이픽, 매각기일 조회 API, 경매 최저매각가격 조회, 배당요구종기일, court_auction, 경매 물건 진행상태 API, apick]
status: ready
---
관심 있는 경매 물건의 매각기일과 최저매각가격을 매일 법원 사이트에서 확인하다가 일정 변경을 놓치는 일은 경매 정보 서비스의 물건 상세 화면을 만드는 개발자, 투자자용 관심 물건 알림을 설계하는 기획자, 담보 물건의 경매 진행을 관리하는 금융 서비스 담당자가 공통으로 겪는 문제입니다. 에이픽의 법원 경매 사건 조회 API는 경매 사건번호와 법원으로 사건 기본정보, 매각물건별 소재지·감정평가액·최저매각가격·매각기일, 배당요구종기일, 관련 사건을 한 번에 돌려줍니다. 이 글은 입력 규칙과 응답 구조, 0건 응답의 과금, 법원 이름을 정하는 방법을 개발가이드 기준으로 정리합니다.

![법원 경매 사건 조회 API 개발가이드 화면, POST 주소와 단가 60P](images/g-court-auction-case-lookup-api/01.png)

*개발가이드 맨 위에 POST 주소와 인증·요청 형식·요금 칸이 보입니다.*

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 직접 호출한 결과가 아니라 개발가이드의 설명과 가상 예시값을 옮겼습니다. 부동산·등기 정보는 거래·투자 판단을 대신하지 않으며, 경매 사건 정보는 공개된 사건 기록을 조회해 주는 것이어서 입찰 여부나 적정 입찰가를 알려 주지 않습니다. 문서도 실제 입찰 전에는 매각공고와 매각물건명세서를 직접 확인하라고 안내하므로, 판단은 전문가와 함께 하세요.

## 법원 경매 사건 조회 API 호출 규격

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/court_auction |
| 인증 | Authorization: Bearer 키 |
| 요청 형식 | multipart/form-data |
| 응답 | JSON |
| 기본 단가 | 60P, 조회 한 건당 |
| 응답 시간 | 보통 5초 이내, 최대 30초. 넘기면 시간 초과(HTTP 408), 요금 없음 |
| 권장 요청 시간 제한 | 35초 이상 |
| 이용 조건 | 최소 1회 결제 후 충전 포인트로 이용(무료 포인트 제외) |

경매 사건 정보 조회에 집중한 상품이며 입찰 대행, 입찰서 작성·제출은 제외된다고 문서가 밝힙니다.

## 요청 파라미터와 법원 이름 정하기

| 이름 | 필수 | 설명 | 예시 |
|---|---|---|---|
| case_no | 필수 | 사건번호. 연도·사건부호·번호 | 2025타경12345 |
| court | 필수 | 법원 이름 또는 법원 코드 | 서울중앙지방법원 |

![법원 경매 사건 조회 API 응답 묶음, case items saleSchedule](images/g-court-auction-case-lookup-api/02.png)

*응답에서 읽는 네 묶음을 카드로 정리했습니다.*

문서는 사건번호가 법원마다 따로 매겨지므로 법원을 함께 보내야 하고, 사건번호만으로 법원을 추정하지 않는다고 설명합니다. 법원이 다르면 같은 사건번호라도 사건이 없을 수 있습니다. 입력과 관련된 문서의 안내를 사례별로 정리하면 다음과 같습니다.

| 입력 형태 | 문서 설명 |
|---|---|
| case_no 2025타경12345, court 서울중앙지방법원 | 기본 형태 |
| case_no 서울중앙지방법원 2025타경12345 | 앞에 붙은 법원 이름은 지우고 읽으므로 결과가 같음 |
| court 인천지방법원 부천지원 | 본원이 아닌 지원 접수 사건. 지원 이름까지 보냄 |
| court 서울 | 이름이 여러 곳에 걸려 법원을 정하지 못해 실패. 전체 이름이나 법원 코드 사용 |

경매 공고를 보고 사건번호와 법원을 그대로 옮겨 적는 흐름이 문서의 첫 예시입니다. 법원 코드의 형식이나 목록은 문서에 적혀 있지 않습니다.

## 응답 구조 읽는 법

| 묶음 | 필드(문서 예시) |
|---|---|
| 처리 결과 | data.result, data.msg, data.success |
| data.case | caseNo, court, caseName, receivedAt, claimAmount, judgeDept, judgeDeptTel, executorTel, auctionStatus, completedAt, suspended, suspensionReason |
| data.items | itemNo, address, propertyKind, appraisedPrice, minimumPrice, failedCount, saleDate, saleTime, depositRate |
| data.saleSchedule | 매각기일·시각별로 묶은 물건 목록, 날짜순 |
| data.claimDeadline | 배당요구종기일. 여러 개면 가장 이른 날짜 |
| data.relatedCases | 관련 사건 최대 20건(caseNo, court, kind) |
| data.count | 매각물건 수(items 길이) |

문서는 res로 시작하는 필드가 case와 items 정보를 병렬로 정리한 확장 필드이며 기존 필드도 그대로 제공한다고 설명합니다. 예를 들어 resDateList에는 기일 내역(date, place, kind, result), resProductList에는 매각물건 정리 목록, resInvolvedCaseList에는 관련 사건, resDistributionList에는 배당요구 목록, resAppealList에는 이의·항고 목록, resInventoryList에는 물건 목록, resInvolvedPersonList에는 이해관계인 목록이 담긴다고 합니다. resDocumentList는 지금은 항상 빈 배열이라고 합니다.

문서의 가상 예시값으로 읽는 연습을 해 보겠습니다. 물건 1번의 appraisedPrice가 350,000,000원, minimumPrice가 280,000,000원이면 최저매각가격은 감정평가액의 80%이고 차이는 70,000,000원입니다. failedCount는 1, saleDate와 saleTime은 2026-11-20 10:00이며, saleSchedule에서도 같은 일정이 minimumPrice와 함께 묶여 나옵니다. 이 수치는 가상 값이며 실제 사건과 무관합니다. 필드 failedCount와 depositRate의 의미 설명은 문서에 없어서, 해석은 매각공고로 확인해야 합니다.

![법원 경매 사건 조회 API 확인 순서, 사건번호 법원 매각공고](images/g-court-auction-case-lookup-api/03.png)

*조회부터 입찰 전 확인까지 순서를 다섯 단계로 정리했습니다.*

## 0건 응답과 과금

사건이 없을 때는 오류가 아니라 HTTP 200으로 data.result 0, data.count 0, data.case null이 오고 msg에 해당 사건번호의 경매 사건이 없다는 문구가 담긴다고 문서가 설명합니다. 조회가 정상으로 끝났으므로 60P가 차감됩니다. 입력이 잘못되었거나 조회에 실패하면 data.error가 오며 api.cost는 0입니다.

| 상황 | HTTP | 구분 | 과금 |
|---|---|---|---|
| 사건 있음 | 200 | result 1, case 객체 | 60P |
| 사건 없음 | 200 | result 0, case null, count 0 | 60P |
| 입력 오류 | 400 | data.error | 없음 |
| 시간 초과 | 408 | data.error | 없음 |
| 일시 제한·조회 실패 | 424 | data.error | 없음 |

같은 사건을 짧은 간격으로 다시 조회하면 최대 10분 전 결과가 올 수 있다고 합니다. 매각기일 당일처럼 최신 상태가 중요한 때는 시간을 두고 다시 확인하라는 안내가 있습니다.

## 호출 예시

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/court_auction' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'case_no=2025타경12345' \
  --form-string 'court=서울중앙지방법원'
```

```python
import os, requests

API = "https://apick.app/rest/court_auction"
H = {"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"}  # 예: YOUR_API_KEY

def auction(case_no: str, court: str) -> dict | None:
    form = {"case_no": (None, case_no), "court": (None, court)}
    body = requests.post(API, headers=H, files=form, timeout=40).json()
    data = body.get("data", {})
    if data.get("error"):
        raise ValueError(data["error"])          # 400·408·424: 과금 없음
    if data.get("result") == 0:
        return None                              # 사건 없음(정상 응답, 과금됨)
    case, items = data["case"], data.get("items", [])
    return {"status": case.get("auctionStatus"),
            "sale": [(i.get("saleDate"), i.get("saleTime"), i.get("minimumPrice")) for i in items],
            "claim_deadline": data.get("claimDeadline")}
```

기획 예시로 경매 정보 서비스의 관심 물건 알림을 가정하면, 사용자가 담은 사건 30건을 하루 한 번 조회하는 구조에서 문서 단가로 30 × 60 = 1,800P가 하루에 듭니다. 이 값은 가정 건수에 문서 단가를 곱한 계산입니다. 직전 조회와 saleDate나 auctionStatus를 비교해 바뀐 때만 알림을 보내는 로직은 이 글의 제안이며 API 기능이 아닙니다.

## 개인정보와 이용 조건

응답에는 이해관계인 목록(resInvolvedPersonList, 각 행에 no·name·role·address)과 담당 경매계 전화번호 같은 항목이 포함될 수 있으며, 문서 예시에서는 이해관계인이 빈 배열입니다. 법원이 공개한 사건 정보라 해도 이름과 주소가 함께 노출되는 화면은 서비스 이용자가 다른 사람의 정보를 열람하는 효과가 있으므로, 어느 항목을 어떤 범위로 보여 주고 얼마나 보관할지 정해야 합니다. 법령상의 기준은 관련 법령 확인이 필요합니다. 인증키는 공개 저장소나 웹페이지가 아닌 서버 환경변수에만 보관하세요.

![법원 경매 사건 조회 API 이용 전 확인 안내와 요청 예제 화면](images/g-court-auction-case-lookup-api/04.png)

*스크롤한 화면에는 이용 전 확인 안내와 curl 요청 예제가 보입니다.*

## 오류와 복구

| 상황 | HTTP | data.error | 해결 |
|---|---|---|---|
| 사건번호가 없거나 같은 항목을 여러 번 보냄 | 400 | 사건번호와 법원이 필요합니다. | case_no·court를 하나씩 보냄 |
| 사건번호 형식 오류 | 400 | 사건번호 형식이 올바르지 않습니다. 예: 2025타경104697 | 연도 4자리 + 사건부호 + 번호 |
| 법원이 없음 | 400 | 법원이 필요합니다. | court에 이름이나 코드 |
| 법원을 하나로 정하지 못함 | 400 | 법원을 찾지 못했습니다. 법원 이름을 정확히 입력해 주세요. | 전체 이름이나 법원 코드 |
| 조회가 일시적으로 제한됨 | 424 | 조회가 일시적으로 제한됐습니다. | 몇 분 뒤 다시 요청 |
| 처리 시간 초과 | 408 | 경매 사건 조회 시간이 초과됐습니다. | 잠시 후 같은 요청 재전송 |
| 일시적 조회 실패 | 424 | 경매 사건정보를 가져오지 못했습니다. | 잠시 후 같은 요청 재전송 |

공통 규칙은 입력 오류는 값을 고쳐 다시 요청하고, 408과 424는 잠시 후 한 번만 다시 시도하며 같은 입력으로 짧은 간격의 자동 반복은 하지 않는 것입니다.

## 문서에서 어긋나거나 적혀 있지 않은 부분

- 사용 예시 2는 data.success가 0이면 청구금액과 과금이 함께 0이라고 설명하지만, 사건이 없는 정상 응답 예시는 success가 1이고 api.cost가 60입니다. success가 0이 되는 경우의 정확한 조건은 문서에 적혀 있지 않습니다.
- 오류 표는 case_no와 court 대신 caseNumberYear와 caseNumberNumber를 함께 보내는 방법을 언급하지만, 요청 파라미터 표에는 이 항목이 없습니다.
- failedCount, depositRate, saleTime 같은 items 필드의 의미 설명이 응답 필드 표에 없습니다.
- 응답 필드가 58개라고 표시되지만 24개는 더 보기에 접혀 있습니다.
- claimAmount는 숫자이고 resClaimAmt는 문자열(청구금액 원문)이며 minimumPrice와 minPrice도 숫자와 문자열로 나뉩니다. 같은 값의 두 표현이므로 하나를 골라 일관되게 쓰세요.
- 법원 코드의 형식과 지원 법원 목록은 문서에 적혀 있지 않습니다.

## 자주 묻는 질문

**Q. 사건번호만으로 조회할 수 있나요?**
A. 문서는 사건번호가 법원마다 따로 매겨지므로 법원을 함께 보내야 하며, 사건번호만으로 법원을 추정하지 않는다고 설명합니다.

**Q. 사건이 없으면 요금이 나가나요?**
A. data.result 0, data.count 0의 정상 응답이며 조회가 정상으로 끝났으므로 60P가 차감됩니다. data.error가 오는 경우만 과금이 없습니다.

**Q. 입찰도 대신해 주나요?**
A. 아닙니다. 문서는 입찰 대행·입찰서 작성·제출은 제외하고 사건 정보 조회에 집중한 상품이라고 밝히며, 입찰 전에는 매각공고와 매각물건명세서를 직접 확인하라고 안내합니다.

**Q. 매각기일 당일에도 최신 값을 받을 수 있나요?**
A. 같은 사건을 짧은 간격으로 다시 조회하면 최대 10분 전 결과가 올 수 있어 시간을 두고 다시 확인하라고 합니다.

**Q. 지원에 접수된 사건은 어떻게 조회하나요?**
A. court에 지원 이름까지 넣은 예시(인천지방법원 부천지원)가 문서에 있습니다.

## 정리와 공식 문서

법원 경매 사건 조회 API는 사건번호와 법원 두 값으로 일정과 가격, 진행 상태를 받는 구조이며, 0건도 과금된다는 점과 10분 캐시 가능성만 설계에 반영하면 알림과 상세 화면에 붙이기 쉽습니다. 원문은 [법원 경매 사건 조회 개발가이드](https://apick.app/dev_guide/court_auction)에서 확인하고, 서비스 소개는 [에이픽 바로가기](https://apick.app)에 있습니다. 가격과 조건은 2026-11-30 공개 문서 기준입니다.

![법원 경매 사건 조회 API 60P와 응답 최대 30초](images/g-court-auction-case-lookup-api/05.png)

*단가와 시간 한도를 큰 숫자 네 칸으로 요약했습니다.*

#에이픽 #apick #법원경매사건조회API #경매사건번호 #매각기일 #최저매각가격 #배당요구종기일 #개발가이드
