---
id: apick-20261130-g-registry-corporate-search-targets-items
title: 법인 등기 검색 API, items 50건 일괄조회와 error_code 분기 #에이픽 #법인등기검색API #법인등록번호
labels: [법인 등기 검색 API, 법인등록번호 조회, 법인 등기 일괄 조회, 에이픽, 법인등록번호 조회 API, 사업자번호로 법인 등기 찾기, REGISTRY error_code, 법인 등기 대상 확인, 등기 검색 40P, apick]
status: ready
---
법인 등기 검색 API는 열람·발급 전에 "어느 법인의 등기를 뗄 것인가"를 번호로 확정하는 단계이고, 여러 법인을 한 요청에 조회하는 items 배열, 사업자등록번호만 있을 때의 처리, 실패 코드 분기가 구현에서 가장 자주 막히는 지점입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리한 것으로, 에이픽 법인 등기 검색 API의 요청 규칙, targets 읽기, items 50건 일괄 조회와 과금, error_code 분기를 중심으로 설명합니다. 검색 뒤의 열람·발급 접수와 결과조회는 별도 문서의 내용이라 이 글에서는 연결 지점만 다룹니다.

![법인 등기 검색 API 개발가이드 첫 화면, 에이픽 apick](images/g-registry-corporate-search-targets-items/01.png)

*개발가이드 첫 화면에 법인 등기 검색 API 소개와 POST 주소, 기본 단가 40P가 보입니다.*

## 법인 등기 검색 API 개요

문서의 소개는 "법인등록번호(13자리) 또는 사업자등록번호(10자리)로 법인 등기 대상을 찾습니다"입니다. 문서가 꼽는 쓰임새는 B2B 플랫폼 입점 법인 확인, 금융사 기업 대출 서류 준비, 법무·회계 사무소의 거래처 확인이고, 효과로 법인 식별 실수 예방, 거래처 검증 자동화의 시작점, 번호만으로 대상 확정을 듭니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/registry_corporate_search |
| 인증 | Authorization 헤더의 Bearer 키 |
| 요청 형식 | multipart/form-data (입력 규칙 표에는 application/json 도 허용으로 적힘) |
| 응답 형식 | JSON |
| 기본 단가 | 40P, 검색 건당. 최소 1회 결제 후 충전 포인트로 이용(무료 포인트 제외) |
| 응답 시간 | 보통 1분 이내. 사업자번호 요청은 최대 약 3분 |

문서는 법인 등기사항증명서를 세 단계로 받는다고 설명합니다. 이 API 로 등기 대상을 확인하고, 같은 번호로 [법인 등기 열람·발급](https://apick.app/dev_guide/registry_corporate_jobs)을 접수한 뒤, 작업이 끝나면 PDF 를 내려받는 순서입니다.

## 요청 파라미터와 번호 선택 규칙

| 이름 | 형식 | 필수 | 설명 |
|---|---|---|---|
| corp_reg_no | 숫자 13자리 | 조건부 | 법인등록번호, 하이픈 제외 |
| biz_no | 숫자 10자리 | 조건부 | 사업자등록번호, corp_reg_no 가 없을 때 사용 |
| items | 배열(최대 50건) | 조건부 | 여러 법인을 한 번에 조회. 각 항목은 corp_reg_no 또는 biz_no 를 담은 객체 |

세 가지 규칙을 기억하면 됩니다. corp_reg_no 와 biz_no 중 하나는 반드시 보내고, 둘 다 보내면 corp_reg_no 만 씁니다. items 를 보내면 단건 번호는 쓰지 않습니다. 법인 등기가 있는 법인의 번호로 검색해야 하며 개인사업자는 법인 등기 대상이 아닙니다. 법인등록번호 13자리를 알 때가 가장 정확하다고 문서가 안내합니다.

사업자등록번호만 있다면 biz_no 로 요청할 수 있습니다. 이때는 먼저 법인등록번호를 확인한 뒤 검색하고, 확인한 법인등록번호로 등기상 상호·본점 주소·등기 상태까지 함께 확인해 대상을 확정합니다. 확인하지 못하면 과금 없이 실패합니다. 응답의 data.corp_reg_no 에 확인된 법인등록번호가 담기니 저장해 두고 다음부터 직접 쓰라는 안내가 있습니다.

![법인 등기 검색 API 번호 선택 규칙 비교](images/g-registry-corporate-search-targets-items/02.png)

*문서가 설명하는 요청 값별 동작을 네 줄로 정리했습니다.*

## 응답 targets 읽기

문서의 응답 예시(가상 값)에서 data 는 corp_reg_no, corp_name, targets 로 이루어집니다.

| 필드 | 설명(문서 요약) | 예시 값 |
|---|---|---|
| data.corp_reg_no | 검색에 쓴 법인등록번호 13자리. biz_no 요청이면 확인된 번호 | 1100000000001 |
| data.corp_name | 법인 이름. biz_no 로 요청했을 때만 채워지고 corp_reg_no 요청이면 빈 값 | 빈 문자열 |
| data.targets[] | 등기 대상 목록. 결과가 없으면 빈 배열이고 data.message 에 안내 문구 | 1건 |
| targets[].index | 열람·발급 접수에 넘길 행 번호 | 1 |
| targets[].name · corp_type · address | 상호, 법인 종류, 주소 | 예시 주식회사 · 주식회사 |
| targets[].registry_office · status | 관할 등기소, 상태 | 서울중앙지방법원 등기국 · 열람가능 |

법인 상호는 data.corp_name 이 아니라 targets[].name 을 쓰라고 문서가 안내합니다. 접수 단계의 index 파라미터는 1부터 20까지 받으므로, 대상 행이 여러 개일 수 있다는 점을 염두에 두고 접수 전에 이름과 주소로 맞는 행을 골라야 합니다. 결과가 비어 있으면 data.message 에 "법인 등기 검색 조건을 바꿔 다시 검색해 주세요" 같은 문구가 옵니다.

## 호출 예시와 items 일괄 조회

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 키는 YOUR_API_KEY 자리표시이고 번호는 문서 예시의 가상 값입니다. 먼저 법인등록번호로 찾는 단건 요청입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/registry_corporate_search' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'corp_reg_no=1100000000001'
```

사업자등록번호만 있을 때는 biz_no 를 보내며, 시간 제한을 180초 이상으로 잡으라는 문서 안내에 맞춰 curl 의 --max-time 을 둡니다.

```bash
curl --fail-with-body --max-time 200 --request POST 'https://apick.app/rest/registry_corporate_search' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'biz_no=1234567890'
```

여러 곳을 한 번에 조회하는 items 예시입니다. items 를 multipart 로 보내는 모양은 문서에 적혀 있지 않아, 본문 형식이 application/json 도 가능하다고 적힌 부분에 맞춰 JSON 본문으로 만들었습니다.

```python
import os
import requests

res = requests.post(
    "https://apick.app/rest/registry_corporate_search",
    headers={"Authorization": "Bearer " + os.environ["APICK_API_KEY"]},
    json={"items": [{"corp_reg_no": "1100000000001"},
                    {"biz_no": "1234567890"}]},      # 최대 50건
    timeout=300,                                      # 문서: 일괄은 300초 이상
)
body = res.json()
data = body.get("data", {})
if data.get("error"):
    print(data.get("error_code"), data["error"])      # 분기는 error_code
else:
    for row in data.get("items", []):
        print(row)                                    # 항목별 결과가 순서대로
print("차감:", body["api"]["cost"])                   # 항목 건수 x 40P
```

## 요금과 시간 제한 계산

검색 한 건당 40P 이고, 검색이 정상으로 끝났다면 결과가 없어도 차감됩니다. 검색에 실패하면 차감이 없습니다. items 일괄은 항목 건수만큼(40P × 건수) 차감되고, 결과가 없는 항목도 조회는 수행되었으므로 차감됩니다. 문서의 예는 5건이면 200P 입니다.

| 상황(기획 예시) | 건수 | 문서 단가 기준 포인트 |
|---|---|---|
| 법인등록번호 단건 검색 | 1건 | 40P |
| items 5건 일괄 | 5건 | 200P(문서 예) |
| items 50건 일괄(최대) | 50건 | 2,000P |
| 사업자번호 30곳을 biz_no 로 개별 검색 | 30회 | 1,200P |

시간 제한은 입력 방식에 따라 다릅니다. 법인등록번호 단건은 보통 1분 이내, 사업자등록번호는 법인등록번호 확인 시간이 더해져 최대 약 3분이라 요청 시간 제한을 180초 이상으로 잡고, items 일괄은 300초 이상으로 잡으라고 안내합니다. 문서의 응답 예시는 api.ms 가 31,800(약 31.8초)입니다.

![법인 등기 검색 API 알아둘 점, 법인등록번호 조회 요청 예제](images/g-registry-corporate-search-targets-items/03.png)

*스크롤한 화면에 40P 차감 안내와 응답 시간, items 배열 일괄 조회 설명이 보입니다.*

## error_code 분기와 복구

실패하면 data.error(안내 문구)와 data.error_code(오류 코드)가 오고 요금은 차감되지 않습니다. 문서는 분기는 data.error_code 로 하고 화면에는 data.error 를 보여 주라고 안내합니다.

| 상황 | HTTP | error_code | 해결(문서) |
|---|---|---|---|
| 번호가 둘 다 없거나 자릿수가 맞지 않음 | 400 | REGISTRY_BAD_REQUEST | 13자리 또는 10자리 번호 |
| 사업자번호로 법인을 확인하지 못함 | 422 | REGISTRY_CORP_NO_NOT_FOUND | 개인사업자이거나 미등록, 법인등록번호로 재요청 |
| 대상 없음 | 200 | 없음(targets 가 빈 배열) | 번호 재확인 |
| 등기 시스템 점검 중 | 503 | REGISTRY_MAINTENANCE | 몇 분 뒤 재검색, 점검 중에는 접수도 불가 |
| 처리 시간 초과 | 408 | REGISTRY_TIMEOUT | 잠시 후 같은 요청 |
| 서비스 일시 사용 불가 | 503 | REGISTRY_TEMPORARILY_UNAVAILABLE · REGISTRY_DISABLED | 잠시 후 재시도 |
| 그 밖의 일시 오류 | 422 | REGISTRY_UPSTREAM_ERROR · REGISTRY_LOGIN_FAILED 등 | 잠시 후 같은 요청 |

점검 중 응답에는 점검 시간이 알려져 있을 때 maintenance_window(예: 11월 19일(목) 21:00 ~ 11월 20일(금) 06:00)와 maintenance_start·maintenance_end(ISO 시각)가 오고, Retry-After 헤더는 점검 종료까지 남은 초입니다. 대상 없음은 오류가 아니라 HTTP 200 과 빈 targets 로 오며 검색이 정상 종료되었으므로 과금될 수 있다는 점을 코드에서 구분하세요. 그 밖에 인증키 오류(401), 허용되지 않은 IP(401), 포인트 부족(HTTP 200 이지만 result.error 가 있으면 실패), 무료 포인트 사용 불가 문구는 공통 오류로 적혀 있습니다.

## 법인 정보를 다룰 때의 주의

검색 결과에는 상호, 주소, 관할 등기소가 들어 있습니다. 법인 정보는 개인정보와 다르지만, 후속 열람·발급으로 이어지면 임원 성명 같은 개인과 연결되는 정보가 포함된 문서를 다루게 됩니다. 조회 목적 범위 안에서만 쓰고 결과 보관 기간을 정하며, 관련 법령 확인이 필요하면 전문가에게 문의하세요. 문서는 인증키를 서버 환경변수에 두고 브라우저·앱에 넣지 말라고 안내합니다.

## 문서에서 확인되지 않는 부분과 어긋나는 값

- 사용 예시는 본점·지점이 여러 행일 수 있으니 head_office 로 고르라고 하지만, 응답 예시의 targets 항목에는 head_office 필드가 없습니다. 실제 응답의 필드는 소량 호출로 확인하세요.
- 페이지 상단과 호출 개요는 요청 형식을 form-data 로 표시하고, 입력 규칙 표는 application/json 또는 multipart/form-data 라고 적습니다. items 는 파라미터 표에서 string 형식으로 표시되지만 설명은 배열입니다.
- 일괄 조회에서 일부 항목만 실패했을 때 응답 모양과 과금(실패 항목의 차감 여부)은 문서에 적혀 있지 않습니다. 항목별 오류가 data.items[] 안에 어떻게 담기는지도 예시가 없습니다.
- 응답 필드 18개 중 하위 필드 7개는 접힌 채 수집되어 이 글에 모두 싣지 못했습니다.
- 동시 호출 한도와 검색 결과의 갱신 시점은 적혀 있지 않습니다.

![법인 등기 검색 API 오류 코드 error_code 분기 정리](images/g-registry-corporate-search-targets-items/04.png)

*문서의 오류와 복구 표에서 주요 error_code 를 골라 처리 방법과 묶었습니다.*

## 법인 등기 검색 활용 장면(기획 예시)

실제 고객 사례가 아니라 문서의 사용처를 바탕으로 한 기획 예시입니다.

- 입점 법인 확인: 신청서의 사업자번호로 검색해 확인된 법인등록번호를 신청 기록에 저장하고, 상호와 주소를 신청 내용과 대조합니다.
- 대출 서류 준비: 심사 대상 법인 목록을 items 로 묶어 한 번에 검색하고, 대상 없음이나 점검 오류가 난 건만 재처리 목록에 올립니다.
- 거래처 정기 점검: 처음 한 번 biz_no 로 법인등록번호를 확인해 저장하고, 이후에는 corp_reg_no 로 직접 검색해 확인 시간을 줄입니다.

![법인 등기 검색 API 단가 40P와 일괄 조회 50건 정리](images/g-registry-corporate-search-targets-items/05.png)

*단가와 일괄 조회 한도, 권장 시간 제한을 숫자 카드로 정리했습니다.*

## 자주 묻는 질문

**Q. 사업자등록번호만 있어도 검색되나요?**
A. biz_no 로 요청할 수 있습니다. 법인등록번호를 먼저 확인한 뒤 검색하므로 시간이 더 걸리고, 확인하지 못하면 과금 없이 실패합니다.

**Q. 결과가 없으면 요금이 나가나요?**
A. 검색이 정상으로 끝났다면 결과가 없어도 40P 가 차감됩니다. 검색에 실패하면 차감되지 않습니다.

**Q. 한 번에 몇 곳까지 조회할 수 있나요?**
A. items 배열로 최대 50건입니다. 항목 건수만큼 40P 가 차감됩니다.

**Q. 점검 중이면 어떻게 하나요?**
A. 503 REGISTRY_MAINTENANCE 가 오고 Retry-After 는 점검 종료까지 남은 초입니다. 점검 중에는 열람·발급 접수도 받지 않습니다.

## 마무리와 공식 문서 링크

법인 등기 검색 API는 번호를 넣고 targets 의 index 를 얻는 짧은 단계지만, biz_no 요청의 긴 처리 시간, items 일괄 과금, error_code 분기를 미리 설계해 두면 열람·발급까지 이어지는 흐름이 안정적입니다. 위 내용은 2026-11-30 공개 화면 기준이므로 연동 전에 [법인 등기 검색 개발가이드](https://apick.app/dev_guide/registry_corporate_search)에서 단가와 오류 코드를 다시 확인하세요. 서비스 전체는 [에이픽 바로가기](https://apick.app)에서 볼 수 있습니다.

#에이픽 #apick #법인등기검색API #법인등록번호조회 #등기일괄조회 #error_code #사업자번호 #개발가이드
