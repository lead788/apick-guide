---
id: apick-20261130-g-bldrgst-type-paging-errors
title: 건축물대장 조회 API, type 10종 옵션과 쪽 넘기기 과금 정리 #에이픽 #건축물대장조회API #표제부전유부
labels: [건축물대장 조회 API, 건축물대장 API, 표제부 전유부 조회, 에이픽, 건축물대장 표제부 조회, 전유부 전유공용면적 조회, PNU 건축물대장, 건축물대장 type, 건축물대장 페이징, apick]
status: ready
---
건축물대장 조회 API를 처음 붙이는 개발자가 가장 먼저 부딪히는 것은 type 값 열 가지와, 종류마다 보낼 수 있는 옵션이 다르다는 점입니다. 표제부와 전유부는 같은 주소에서도 결과 건수가 전혀 다르고, 쪽을 넘길 때마다 요금이 붙습니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리한 것으로, 에이픽 건축물대장 조회 API의 type별 옵션 조합, 쪽 넘기기와 과금, 오류 처리를 호출 순서대로 풀어 설명합니다.

![건축물대장 조회 API 개발가이드 첫 화면, 에이픽 apick](images/g-bldrgst-type-paging-errors/01.png)

*개발가이드 첫 화면에 건축물대장 조회 API 소개와 POST 주소, 기본 단가 30P가 보입니다.*

## 건축물대장 조회 API 개요

문서의 소개는 "필지고유번호(PNU) 또는 시군구·법정동·번지로 건축물대장을 조회"한다는 것입니다. 같은 주소로 표제부·총괄표제부·기본개요·층별개요·전유부·전유공용면적·주택가격·오수정화시설·부속지번·지역지구구역 10종을 조회할 수 있고, 한 번의 요청은 type 한 종류만 조회합니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/bldrgst |
| 인증 | Authorization 헤더의 Bearer 키 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | JSON |
| 기본 단가 | 30P, 성공한 조회 한 건당 |
| 결제 조건 | 최소 1회 결제 후 충전 포인트로 이용(무료 포인트 제외) |
| 응답 시간 | 보통 몇 초, 최대 30초. 요청 시간 제한은 35초 이상 |

문서가 꼽는 쓰임새는 프롭테크 매물 상세의 건물 정보, 중개 플랫폼의 허위 매물 검증, 감정·금융사의 담보 물건 확인, 리모델링 업체의 견적 전 사전 조사입니다. 조회 결과는 조회 시점의 대장 기록이라서 이후에 변경·정정된 내용은 반영되지 않고, 오래 보관한 값은 다시 조회하라고 안내합니다.

## 위치를 지정하는 두 가지 방법

위치는 pnu 하나로 보내거나, sigunguCd 와 bjdongCd(그리고 platGbCd·bun·ji)로 나눠 보내는 두 방식 중 한 가지만 씁니다. pnu 를 주면 번지 항목은 무시됩니다.

| 이름 | 형식 | 필수 | 설명 |
|---|---|---|---|
| pnu | 숫자 19자리 | 조건부 | 필지고유번호. 하이픈 없이 문자열로 |
| sigunguCd | 숫자 5자리 | 조건부 | 시군구코드(pnu 가 없을 때) |
| bjdongCd | 숫자 5자리 | 조건부 | 법정동코드(pnu 가 없을 때) |
| platGbCd | 0 또는 1 | 선택 | 0 대지(기본), 1 산. 대지·산·임야 표기도 받음 |
| bun · ji | 1~4자리 숫자 | 선택 | 본번·부번. 부번 기본 0000, 숫자만 보내면 4자리로 채움 |

문서의 예시 응답을 보면 PNU 1168010100100120000 이 data.params 에서 sigunguCd 11680, bjdongCd 10100, platGbCd 0, bun 0012, ji 0000 으로 나뉘어 돌아옵니다. 5자리, 5자리, 1자리, 4자리, 4자리를 합쳐 19자리가 되는 구조입니다. 문서는 PNU 의 11번째 자리가 1 또는 2 가 아니면 오류라고 하고, 예시에서는 11번째 자리 1 이 platGbCd 0 으로 표시됩니다. 두 값의 대응 규칙을 문서가 글로 설명하지는 않으므로, 코드로 나눠 보낼 때는 data.params 를 보고 의도한 필지로 해석됐는지 확인하세요. 같은 필지는 pnu 로 보내든 sigunguCd=11680, bjdongCd=10100, bun=12 로 보내든 동일하게 조회된다고 문서가 밝힙니다.

## type 10종과 함께 쓰는 옵션

type 의 기본값은 title(표제부)입니다. 종류마다 받는 옵션이 정해져 있고, 표에 없는 옵션을 보내면 결과를 걸러 주는 대신 data.error 로 바로 알려 줍니다. 위치 지정 항목과 pageNo·numOfRows 는 모든 종류에서 씁니다.

| type | 이름 | 함께 쓰는 옵션 |
|---|---|---|
| title | 표제부 (건물 한 동의 개요·면적·구조·용도·층수) | startDate · endDate |
| recap | 총괄표제부 (여러 동을 묶은 단지 개요) | startDate · endDate |
| basis | 기본개요 | 없음 |
| floor | 층별개요 | dongNm · hoNm |
| expos | 전유부 (동·호별 전유 부분) | dongNm · hoNm |
| area | 전유공용면적 (호별 전유·공용 면적) | dongNm · hoNm · flrNo |
| price | 주택가격 (공동주택 가격 공시 정보) | dongNm · hoNm |
| wclf | 오수정화시설 (정화조 용량·형식) | 없음 |
| jibun | 부속지번 (건물에 딸린 다른 필지) | 없음 |
| district | 지역지구구역 | 없음 |

옵션의 형식도 문서에 적혀 있습니다. startDate·endDate 는 대장 생성일 범위로 title·recap 에서만 쓰고 2024, 2024-06, 20240101 형식을 받으며, 연·월만 보내면 endDate 는 그 달의 마지막 날로 맞춥니다. flrNo 는 area 전용으로 지하는 음수 정수로 보내고 범위는 -99부터 999입니다. dongNm 은 대장 표기와 같아야 하며, 결과가 비면 dongNm 을 빼고 다시 조회해 표기를 확인하라고 안내합니다.

![건축물대장 조회 API type 10종 옵션 비교 도해](images/g-bldrgst-type-paging-errors/02.png)

*문서의 type 허용값 표를 옵션 기준으로 묶어 정리했습니다.*

## 호출 예시

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 키는 YOUR_API_KEY 자리표시이고 PNU 는 문서 예시의 가상 값입니다. 먼저 특정 호의 전유공용면적을 받는 요청입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/bldrgst' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'pnu=1168010100100120000' \
  --form-string 'type=area' \
  --form-string 'dongNm=101동' \
  --form-string 'hoNm=1203호' \
  --form-string 'numOfRows=20'
```

문서는 이 응답에서 exposPubuseGbCdNm 이 "전유"인 행의 area 가 전용면적이고, "공용"인 행의 area 합이 공용면적이라고 설명합니다. PNU 가 없을 때는 코드와 번지로 보내고 쪽을 넘깁니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/bldrgst' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'sigunguCd=11680' \
  --form-string 'bjdongCd=10100' \
  --form-string 'bun=12' \
  --form-string 'type=expos' \
  --form-string 'numOfRows=100' \
  --form-string 'pageNo=2'
```

![건축물대장 조회 API 이용 전 확인, 건축물대장 표제부 전유부](images/g-bldrgst-type-paging-errors/03.png)

*스크롤한 화면에 30P 차감 안내와 type 한 종류만 조회한다는 설명, 요청 예제가 보입니다.*

## 쪽 넘기기와 과금 계산

같은 필지라도 type 마다 건수가 다릅니다. 문서의 예처럼 표제부는 건물 한 건이지만 전유공용면적은 호·층 단위로 수백 건일 수 있습니다. 한 번에 받을 건수는 numOfRows(기본 20, 최대 100), 다음 쪽은 pageNo 로 정하고, 쪽마다 한 건으로 과금됩니다. 마지막 쪽 번호는 Math.ceil(totalCount / numOfRows) 입니다.

| 가정(기획 예시) | numOfRows | 쪽 수 | 문서 단가 기준 포인트 |
|---|---|---|---|
| totalCount 250 | 20(기본) | 13쪽 | 390P |
| totalCount 250 | 100(최대) | 3쪽 | 90P |
| totalCount 0(해당 대장 없음) | 20 | 1쪽 | 30P |

세 번째 줄이 중요합니다. 조건에 맞는 대장이 없어 totalCount 가 0 인 응답도 정상 조회로 보고 차감된다고 문서가 적습니다. 반면 입력 오류와 조회 실패는 data.error 로 응답하고 차감이 없습니다. 아래는 이 글의 예시 코드이며, 마지막 쪽까지 돌며 항목을 모읍니다.

```python
import math, os, requests

def fetch(page):
    form = {"pnu": "1168010100100120000", "type": "expos",
            "numOfRows": "100", "pageNo": str(page)}
    res = requests.post(
        "https://apick.app/rest/bldrgst",
        headers={"Authorization": "Bearer " + os.environ["APICK_API_KEY"]},
        files={k: (None, v) for k, v in form.items()},
        timeout=35,  # 문서: 요청 시간 제한은 35초 이상
    )
    return res.json()

items, page = [], 1
while True:
    body = fetch(page)
    data = body["data"]
    if data.get("error"):
        raise RuntimeError(data["error"])  # 실패는 과금 없음
    items += data["items"]
    last = math.ceil(data["totalCount"] / data["numOfRows"]) if data["totalCount"] else 1
    if page >= last:
        break
    page += 1  # 쪽마다 30P
print(len(items), "건 수집")
```

![건축물대장 조회 API 쪽 넘기기 순서](images/g-bldrgst-type-paging-errors/04.png)

*결과가 많을 때 마지막 쪽까지 호출하는 순서입니다.*

## 응답 읽기

응답의 data 에는 type, 실제 적용된 조건 params, 항목 목록 items, 이번 응답 건수 count, 전체 건수 totalCount, pageNo, numOfRows 가 있고 api 에는 cost·success·ms 가 있습니다. 문서의 대표 항목 필드는 platPlc(지번 주소), newPlatPlc(도로명 주소), bldNm, dongNm, hoNm, flrNo, flrNoNm, exposPubuseGbCdNm, mainPurpsCdNm, strctCdNm, area, crtnDay 입니다. 종류별 필드는 대장 항목 이름 그대로 오므로 받은 그대로 저장하면 되고, 숫자 값이 문자열로 오는 경우도 있으니 계산 전에 숫자로 바꾸라고 문서가 안내합니다. 표제부 사용 예시에서는 mainPurpsCdNm·strctCdNm·totArea·useAprDay 를 화면에 보여 주라고 합니다.

![건축물대장 조회 API 단가 30P와 type 10종 정리](images/g-bldrgst-type-paging-errors/05.png)

*단가와 type 종류 수, 한 쪽 최대 건수를 숫자 카드로 정리했습니다.*

## 오류와 복구

실패 응답은 data.error 와 data.success 0 을 돌려주며 api.cost 는 0 입니다. 입력을 고쳐야 하는 오류는 400, 잠시 후 다시 시도할 오류는 424 입니다.

| 상황 | HTTP | 대처 |
|---|---|---|
| type 이 허용값에 없음 | 400 | 표의 영문 값이나 한글 이름으로 보냄 |
| pnu 형식 오류(19자리 아님, 하이픈 포함) | 400 | 숫자 19자리로 보내거나 pnu 를 빼고 코드로 보냄 |
| bjdongCd 가 없거나 5자리 아님 | 400 | 법정동코드 10자리의 뒤 5자리 |
| 그 type 이 받지 않는 옵션을 보냄 | 400 | 문구 끝의 '사용 가능' 목록만 보냄 |
| startDate 가 endDate 보다 늦음 | 400 | 두 값을 바꿔 보냄 |
| flrNo 범위 밖 | 400 | -99부터 999 사이 정수 |
| 점검 중 | 424 | data.maintenance 가 true 이고 retry_after(초) 가 옴. 그 뒤 재요청 |
| 일시적 조회 실패·시간 초과 | 424 | 잠시 후 같은 요청 |

그 밖에 문서에는 인증·포인트 오류(401, 포인트 부족 시 HTTP 200 에 result.error)와 폼 입력 오류(FORM_DATA_INVALID 등)가 공통으로 적혀 있습니다. 포인트 부족은 HTTP 200 이어도 result.error 가 있으면 실패이니 상태 코드만 보지 말고 본문을 읽으세요. 무료 포인트로는 쓸 수 없는 서비스라서 최소 1회 결제 후 이용해야 한다는 오류 문구도 있습니다.

## 문서에서 확인되지 않는 부분과 어긋나는 값

- type 허용값 설명에 "title = title 값을 뜻하며" 같은 자동 생성 문구가 반복되어 의미 설명이 비어 있습니다. 종류별 의미는 문서 하단의 type 허용값 표를 따랐습니다.
- 오류 응답 예시는 api.success 가 true 이면서 api.cost 가 0 인 형태입니다. 다른 응답 설명에서는 입력 오류에서 api.success 가 false 라고 하므로, 업무 결과는 data.error 로 판단하세요.
- 응답 예시의 dongNm 은 공백 한 칸이고 사용 예시에서는 101동을 보냅니다. 동 이름이 없는 건물에서 값이 어떻게 오는지는 문서에 더 적혀 있지 않습니다.
- 응답 필드 표 36개 중 하위 필드 24개가 접힌 채 수집되어 type별 필드 전체 목록은 이 글에 없습니다.
- 대장 정정 반영 주기, 호출 한도(초당 건수)는 문서에 적혀 있지 않습니다.

## 건축물대장 조회 활용 장면(기획 예시)

실제 고객 사례가 아니라 문서의 사용처를 바탕으로 한 기획 예시입니다.

- 매물 상세 화면: title 로 주용도·구조·연면적·사용승인일을 보여 주고, 같은 PNU 로 area 를 한 번 더 호출해 전용면적과 공용면적을 나눠 표시합니다.
- 담보 물건 사전 확인: 표제부와 지역지구구역(district)을 type 만 바꿔 두 번 호출해 건물 개요와 대지가 속한 지역 정보를 한 자료로 묶습니다.
- 리모델링 견적 전 조사: 층별개요(floor)로 층마다의 구조·용도·면적을 받아 견적 입력표에 옮깁니다.

## 자주 묻는 질문

**Q. 표제부와 전유부를 한 번에 받을 수 있나요?**
A. 한 번의 요청은 type 한 종류만 조회합니다. 둘 다 필요하면 type 을 바꿔 두 번 요청하고, 각각 30P 가 차감됩니다.

**Q. 결과가 0건이면 요금이 나가나요?**
A. 조건에 맞는 대장이 없어 totalCount 가 0 인 응답도 정상 조회라서 차감됩니다. 입력 오류와 조회 실패는 차감이 없습니다.

**Q. 쪽마다 과금되나요?**
A. 그렇습니다. 쪽마다 한 건으로 과금되므로 numOfRows 를 최대 100 까지 올려 쪽 수를 줄이는 방법이 있습니다.

**Q. 보관해 둔 결과를 계속 써도 되나요?**
A. 결과는 조회 시점의 대장 기록이라서 이후 변경·정정은 반영되지 않습니다. 오래 보관한 값은 다시 조회하라고 문서가 안내합니다.

## 마무리와 공식 문서 링크

건축물대장 조회 API는 type 을 정하고, 그 type 이 받는 옵션만 보내고, totalCount 로 쪽 수를 계산하는 세 가지만 지키면 구조가 단순합니다. 위 내용은 2026-11-30 공개 화면 기준이므로 연동 전에 [건축물대장 조회 개발가이드](https://apick.app/dev_guide/bldrgst)에서 단가와 오류 문구를 다시 확인하세요. 서비스 전체는 [에이픽 바로가기](https://apick.app)에서 볼 수 있습니다.

#에이픽 #apick #건축물대장조회API #건축물대장API #표제부 #전유공용면적 #PNU조회 #개발가이드
