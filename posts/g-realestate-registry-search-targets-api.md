---
id: apick-20261130-g-realestate-registry-search-targets-api
title: 부동산 등기 검색 API, targets·pin 고르는 법과 오류 코드 분기 #에이픽 #부동산등기검색API #부동산고유번호
labels: [부동산 등기 검색 API, 부동산고유번호 조회, 부동산 API, 에이픽, 등기 대상 검색 API, 지번 목록 일괄 조회, pin 고유번호 14자리, registry_realestate_search, 등기 열람 전 대상 확인, apick]
status: ready
---
같은 주소에 동과 호가 여러 개라서 엉뚱한 건물의 등기를 떼는 실수는 중개 앱, 전세 계약 플랫폼, 담보 물건 점검 화면에서 자주 걱정하는 문제입니다. 에이픽의 부동산 등기 검색 API는 주소나 14자리 부동산고유번호로 열람·발급할 등기 대상을 먼저 찾아 목록으로 돌려줍니다. 이 글은 응답의 targets에서 어떤 행을 고르고 pin을 어떻게 다음 단계에 넘기는지, 결과가 비었을 때 검색어를 어떻게 고쳐 다시 보내는지, error_code를 어떻게 나눠 처리하는지를 개발가이드 기준으로 정리합니다.

![부동산 등기 검색 API 개발가이드 화면, POST 주소와 단가 40P](images/g-realestate-registry-search-targets-api/01.png)

*개발가이드 맨 위에 POST 주소와 인증·요청 형식·요금 칸이 보입니다.*

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 직접 호출한 결과가 아니라 개발가이드의 설명과 가상 예시값만 옮겼습니다. 부동산·등기 정보는 거래·투자 판단을 대신하지 않으며, 검색 결과 목록은 대상을 고르기 위한 단계일 뿐 권리관계를 알려 주지 않습니다. 계약 전 판단은 전문가와 함께 하세요.

## 부동산 등기 검색 API 호출 규격

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/registry_realestate_search |
| 인증 | Authorization: Bearer 키 |
| 본문 형식 | application/json 또는 multipart/form-data |
| 응답 | JSON |
| 기본 단가 | 40P, 검색 한 건당 |
| 결과 개수 | 한 번에 일치도 높은 순 최대 10건 (limit 옵션 없음) |
| 응답 시간 | 단건 보통 5초 이내, 배열 조회 보통 40초 이내, 최대 120초 |
| 이용 조건 | 최소 1회 결제 후 충전 포인트로 이용(무료 포인트 제외) |

등기부등본은 세 단계로 받는다고 문서가 설명합니다. 이 API가 첫 단계이고, 고른 대상의 pin으로 부동산 등기 열람·발급을 접수한 뒤 PDF를 내려받는 순서입니다. 주소만으로 접수하면 맨 위 대상이 발급되므로 특정 건물이나 호실을 받으려면 pin 접수를 권한다고 합니다.

## 요청 파라미터

| 이름 | 필수 | 설명 |
|---|---|---|
| query | 필수 | 주소(도로명·지번) 또는 부동산고유번호 14자리. 2~120자 |
| queries | 선택 | 지번·주소·고유번호를 1~50건 담은 배열. 각 항목은 query와 같은 규칙 |

query가 없거나 빈 값이면 요청이 거부됩니다. query와 queries를 함께 보내면 queries를 쓴다고 문서가 설명합니다. 배열의 응답은 data.queries[]에 검색어별 결과가 순서대로 옵니다.

## targets와 pin 고르는 법

단건 응답은 data.total과 data.targets[]로 구성됩니다. 문서 예시의 targets 한 행에는 아래 필드가 있습니다.

| 필드 | 예시(가상 값) | 쓰임 |
|---|---|---|
| index | 1 | 주소 접수 때 일치 결과 순번으로 쓸 수 있는 번호 |
| pin | 11000000000001 | 접수 요청에 넘기는 부동산고유번호 |
| kind | 건물 | 대상 종류 |
| address | 서울특별시 예시구 예시동 12 | 확정 주소 |
| road_address | 서울특별시 예시구 예시로 123 | 도로명 주소 |
| lot_address | 서울특별시 예시구 예시동 12 | 지번 주소 |
| status | 열람가능 | 접수 가능 여부 |

![부동산 등기 검색 API targets 필드, pin 고유번호와 status](images/g-realestate-registry-search-targets-api/02.png)

*검색 결과 한 행에서 확인할 필드를 카드로 정리했습니다.*

문서의 예시 2는 data.targets[]에서 맞는 행의 index와 pin을 접수 요청에 넘기고, status가 열람가능이 아닌 행은 접수하지 않는다고 설명합니다. data.total은 검색어에 맞는 전체 대상 수이며 돌려준 targets(최대 10건)보다 클 수 있습니다. 원하는 대상이 목록에 없으면 동·호수까지 넣어 검색어를 좁히라는 안내가 있습니다.

기획 예시로 중개 앱의 동·호 선택 화면을 가정해 보겠습니다. 사용자가 도로명 주소를 입력하면 서버가 검색 API를 한 번 호출하고, targets의 kind·road_address·status를 목록으로 보여 줍니다. 사용자가 행을 고르면 그 행의 pin을 저장해 접수 단계로 넘깁니다. 이 구조에서는 사용자가 고르기 전에 접수가 일어나지 않으므로 잘못된 등기 발급 위험을 줄일 수 있다는 것이 문서의 안내입니다.

## 결과가 비었을 때 검색어를 고치는 순서

대상이 없는 것은 오류가 아니라 HTTP 200과 빈 targets라고 문서가 설명합니다. 빈 결과에는 data.message(예: 등기 검색 조건을 바꿔 다시 검색해 주세요)가 온다고 합니다. 문서의 해결 안내를 순서로 정리하면 다음과 같습니다.

1. 도로명 주소와 지번 주소 중 다른 표기로 바꿔 다시 검색합니다.
2. 동·호수를 빼거나 넣어 봅니다.
3. 지번을 보낼 때는 시·도 명칭을 넣고, 그래도 비면 시·도를 빼거나 동과 번지를 띄운 형태로 보냅니다.
4. 고유번호 14자리를 알고 있으면 그 값으로 대상을 하나로 찾습니다.

빈 결과도 검색이 정상으로 끝난 것이어서 40P가 차감됩니다. 재검색을 자동으로 여러 번 돌리면 그만큼 비용이 늘어나므로, 사용자가 검색어를 수정한 뒤에 호출하는 방식이 비용 면에서 낫습니다.

![부동산 등기 검색 API 결과 없음 보정 순서, 도로명 지번 고유번호](images/g-realestate-registry-search-targets-api/03.png)

*빈 결과가 나왔을 때 검색어를 고치는 순서를 단계로 정리했습니다.*

## 과금과 배열 조회

| 상황 | 차감 |
|---|---|
| 단건 검색 성공 | 40P |
| 결과가 0건인 정상 검색 | 40P |
| 검색 실패(data.error) | 0P |
| 배열 5건 | 40 × 5 = 200P |
| 배열 50건(문서 상한) | 40 × 50 = 2,000P |

배열은 한 요청에 최대 50건이고 50건을 넘는 항목은 무시됩니다. 문서가 강조하는 점은 중복 제거입니다. 같은 주소를 두 번 넣으면 두 번 검색하고 같은 결과를 순서대로 돌려주며 과금도 건수만큼 정상 청구되고 환불은 없습니다. 그러므로 보내기 전에 중복을 제거해야 합니다. 문서의 예시 1은 지번 목록으로 부동산고유번호를 한 번에 찾는 용도로 소개합니다.

![부동산 등기 검색 API 40P와 배열 50건 한도](images/g-realestate-registry-search-targets-api/04.png)

*단가와 응답 한도를 큰 숫자 네 칸으로 요약했습니다.*

## 호출 예시

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/registry_realestate_search' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'query=서울특별시 중구 세종대로 110'
```

```python
import os, json, requests

API = "https://apick.app/rest/registry_realestate_search"
H = {"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"}  # 예: YOUR_API_KEY

def search_many(addresses: list[str]) -> list:
    uniq = list(dict.fromkeys(addresses))[:50]      # 중복 제거, 최대 50건
    form = {"queries": (None, json.dumps(uniq, ensure_ascii=False))}
    r = requests.post(API, headers=H, files=form, timeout=250)   # 배열은 긴 시간 제한
    data = r.json().get("data", {})
    if data.get("error_code"):
        raise RuntimeError(data["error_code"])
    return data.get("queries", [])
```

위 코드의 timeout 값은 문서의 배열 조회 권장치 중 큰 쪽을 고른 선택이며, 아래 어긋나는 부분을 참고하세요. 결과 행에서 status가 열람가능인 것만 골라 접수 단계로 넘기는 로직은 직접 구성해야 합니다.

![부동산 등기 검색 API 이용 전 확인 안내 화면](images/g-realestate-registry-search-targets-api/05.png)

*스크롤한 화면에는 이용 전 확인 안내와 요청 예제가 이어집니다.*

## 오류 코드와 대처

실패하면 data.error(안내 문구)와 data.error_code가 오고 요금은 차감되지 않습니다. 문서는 분기를 error_code로 하고 화면에는 data.error를 보여 주라고 안내합니다.

| error_code | HTTP | 대처 |
|---|---|---|
| REGISTRY_BAD_REQUEST | 400 | query 또는 queries 항목을 2~120자로 보냄 |
| REGISTRY_MAINTENANCE | 503 | 몇 분 뒤 다시 검색. 점검 중에는 접수도 받지 않음. maintenance_window·maintenance_start·maintenance_end와 Retry-After가 올 수 있음 |
| REGISTRY_TIMEOUT | 408 | 등기소 응답이 단건 최대 60초를 넘은 경우. 잠시 후 같은 요청 재전송 |
| REGISTRY_TEMPORARILY_UNAVAILABLE, REGISTRY_DISABLED | 503 | 잠시 후 다시 시도 |
| REGISTRY_UPSTREAM_ERROR, REGISTRY_LOGIN_FAILED 등 | 422 | 잠시 후 같은 요청 재전송 |

단건 검색이 10초를 넘겨 끝나면 api.delayed가 true와 api.notice가 함께 오며, 등기소 자체의 서버 지연이라는 안내입니다. 정상 응답이고 추가 요금은 없다고 합니다. 배열 조회는 건수에 비례해 오래 걸리므로 전체 경과 시간으로 지연을 판정하지 않는다고 합니다.

## 개인정보와 이용 조건

검색 요청에는 건물 주소나 고유번호가 들어가고, 문서 예시의 targets 응답에는 소유자나 권리 정보 필드가 보이지 않습니다. 그래도 특정 주택의 등기를 확인하는 흐름은 거래 상대방이나 소유자의 정보와 이어질 수 있으므로, 서비스를 설계할 때는 확인 목적과 이용자 동의, 보관 기간을 따로 정해야 합니다. 법령상의 기준은 관련 법령 확인이 필요합니다. 인증키는 공개 저장소나 웹페이지가 아닌 서버 환경변수에만 보관하라는 문서 안내를 지키세요.

## 문서에서 어긋나거나 적혀 있지 않은 부분

- 배열 조회의 시간 제한 안내가 두 군데 다릅니다. 한 문단은 요청 시간 제한을 240초 이상으로 잡으라고 하고(50건 실측 약 90초), 다른 문단은 최대 120초이므로 130초 이상으로 잡으라고 합니다. 넉넉한 값을 쓰는 쪽이 안전합니다.
- 상단 요약은 요청 형식을 form-data로 표시하지만 입력 조건 표는 application/json 또는 multipart/form-data라고 적습니다.
- 사용 예시 1은 query와 queries를 함께 보내는데, 둘을 함께 보내면 queries를 쓴다는 설명과 같은 맥락입니다.
- 응답 필드가 20개라고 표시되지만 수집본에는 일부만 펼쳐져 있고 나머지 하위 필드는 문서의 더 보기에 있습니다.
- 부동산고유번호는 이 문서에서 14자리이고, 등기 변동 모니터링 문서의 lot_no는 19자리입니다. 검색 응답의 pin을 모니터링에 그대로 쓸 수 있는지는 문서에 적혀 있지 않습니다.

## 자주 묻는 질문

**Q. 검색 결과가 10건을 넘으면 어떻게 하나요?**
A. 한 번에 최대 10건이고 limit 옵션이 없습니다. data.total로 전체 수를 확인하고, 원하는 대상이 없으면 동·호수까지 넣어 검색어를 좁히라고 안내합니다.

**Q. 결과가 없어도 요금이 나가나요?**
A. 검색이 정상으로 끝났다면 결과가 없어도 40P가 차감됩니다. 검색 자체가 실패하면 차감이 없습니다.

**Q. 지번만 있는 필지의 고유번호도 찾을 수 있나요?**
A. 문서는 지번만으로 현행 토지와 고유번호를 찾을 수 있다고 하며, 배열 조회를 그 용도로 소개합니다.

**Q. 접수는 어느 단계에서 하나요?**
A. 이 API는 대상 검색까지입니다. 접수와 PDF 내려받기는 부동산 등기 열람·발급 API가 맡습니다.

**Q. 점검 중에는 어떻게 되나요?**
A. REGISTRY_MAINTENANCE가 503으로 오며 점검 중에는 접수도 받지 않는다고 합니다. 점검 시간이 알려진 경우 응답에 시간 정보가 함께 옵니다.

## 정리와 공식 문서

부동산 등기 검색 API는 열람·발급 자동화의 출발점이어서 targets 해석, 중복 제거, error_code 분기를 먼저 정리해 두면 이후 단계가 단순해집니다. 원문은 [부동산 등기 검색 개발가이드](https://apick.app/dev_guide/registry_realestate_search)에서 확인하고, 서비스 소개는 [에이픽 바로가기](https://apick.app)에서 볼 수 있습니다. 가격과 조건은 2026-11-30 공개 문서 기준입니다.

#에이픽 #apick #부동산등기검색API #부동산고유번호 #등기대상검색 #지번일괄조회 #오류코드 #개발가이드
