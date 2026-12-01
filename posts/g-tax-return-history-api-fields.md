---
id: apick-20261130-g-tax-return-history-api-fields
title: 국세 신고내역조회 API, 신고서 목록과 합계 필드 읽는 법 #에이픽 #국세신고내역조회API #국세API
labels: [국세 신고내역조회 API, 국세 신고내역 조회, 에이픽 개발가이드, 에이픽, req_tax_return_history, 세금 신고내역 조회 API, 국세 신고서 목록 조회, 신고내역 합계 필드, 간편인증 국세 조회, years 기간 배수]
status: ready
---
사업 이력을 확인하려고 세금 신고 서류를 받아 대조하는 일은 시간이 오래 걸립니다. 에이픽의 국세 신고내역조회 API(`req_tax_return_history`, `get_tax_return_history`)는 본인이 간편인증으로 동의하면 제출된 신고서 목록을 `신고내역` 배열과 `합계`로 돌려주고, 인증 요청 20P에 결과 60P(기본 기간)가 든다고 개발가이드에 적혀 있습니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 응답 필드가 어떤 형식으로 오는지, 날짜와 금액을 어떻게 다뤄야 화면에 안전하게 올릴 수 있는지에 초점을 맞춰 설명합니다.

![국세 신고내역조회 API 개발가이드 상단, 인증 20P 결과 60P](images/g-tax-return-history-api-fields/01.png)

*개발가이드 상단에는 API 이름, POST 주소, 2개 경로와 인증 20P·결과 60P 단가가 표기되어 있습니다.*

## 국세 신고내역조회 API 호출 개요

| 항목 | 개발가이드 표기 |
|---|---|
| 1단계 · 인증 요청 | POST `https://apick.app/rest/req_tax_return_history` · 20P · 인증요청 5분 유효 |
| 2단계 · 결과 조회 | POST `https://apick.app/rest/get_tax_return_history` · 60P(기본 기간) × 기간 배수 · 결과 24시간 보관 |
| 인증·형식 | Bearer 키, form-data 요청, JSON 응답 |
| 경로·파라미터 | 2개 경로, 인증 요청 12개(필수 4), 결과 조회 1개(필수 1) |

설명문은 "조회기간: 신고내역 조회 구간. 합계: 조회 구간 전체 합계. 신고내역: 제출된 신고서 목록. 신고가 없으면 빈 배열이다"로 구조를 요약합니다. 사용처로는 소상공인 대출의 사업 실적 확인, 세무 플랫폼의 기장 고객 온보딩, 세금 신고 대행 사전 점검이 적혀 있습니다. 간편인증 두 단계 흐름은 [에이픽 간편인증 공통 가이드](https://apick.app/dev_guide/data)에, 이 API의 원문은 [국세 신고내역조회 개발가이드](https://apick.app/dev_guide/data_tax_return_history)에 있습니다.

## 입력: 본인 확인 4개와 기간 1개

| 구분 | 파라미터 | 문서 설명 |
|---|---|---|
| 본인 확인(필수 4) | `name`, `birthDate`, `phone`, `authProvider` | 이름, 생년월일 8자리, 본인 명의 휴대전화(숫자만), 간편인증 수단(`kakao`, `naver`, `toss`, `pass`, `samsung`, `kb`, `shinhan`, `hana`, `woori`, `ibk`, `nh`, `kakaobank`, `banksalad`) |
| 조건부 | `telco` | `pass`일 때 필수, `S`·`K`·`L`·`SA`·`KA`·`LA` |
| 인증서(선택) | `business_type`, `auth_type`, `certificate_id`, `cert_file`, `key_file`, `cert_password` | 법인은 공동인증서 필수, 개인은 간편인증·공동인증서 모두 가능 |
| 기간(선택) | `years` | 이번 달부터 몇 년치를 거슬러 조회할지, 1~10 정수, 생략 시 1년. 늘리면 응답 크기와 처리 시간이 늘어남 |

승인 유효시간은 5분(300초)입니다. 같은 계정·같은 상품으로 진행 중이거나 30초 안에 접수한 요청이 있으면 인증을 다시 보내지 않고 기존 `transactionId`를 돌려주며 과금하지 않습니다.

## 호출 예시

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 개인정보는 자리표시입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/req_tax_return_history' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'name=<이름>' \
  --form-string 'birthDate=<생년월일 8자리>' \
  --form-string 'phone=<휴대전화번호 숫자만>' \
  --form-string 'authProvider=kakao' \
  --form-string 'years=3'
```

응답은 접수 결과(`status=AUTH_REQUESTED`, `resultAvailable=false`)와 `transactionId`입니다. 사용자가 승인하면 같은 `transactionId`로 결과를 조회합니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/get_tax_return_history' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'transactionId=<인증 요청 응답의 transactionId>'
```

![국세 신고내역조회 API 조회기간 합계 신고내역 응답 구조](images/g-tax-return-history-api-fields/02.png)

*결과가 조회기간, 합계, 신고내역 세 영역으로 이루어진 구조를 카드로 정리했습니다.*

## 응답 필드: 조회기간·합계·신고내역

결과 규격(`result.taxReturnHistory`)의 항목은 모두 값 존재 열이 `O`입니다.

| 영역 | 필드 | 타입 | 문서 설명 |
|---|---|---|---|
| `조회기간` | `시작`, `끝` | String(YYYYMMDD) | 조회 구간 시작·끝 8자리 |
| `합계` | `건수` | Integer | 신고서 건수 |
| `합계` | `납부금액` | Integer | 납부금액 합계(원) |
| `합계` | `고지금액` | Integer | 고지금액 합계(원) |
| `신고내역[]` | `신고일` | String | 신고서 제출일 원문. 예 `YYYYMMDD`, 구분 기호는 자료에 따라 다르다 |
| `신고내역[]` | `과세기간` | String | 신고서에 적힌 과세기간 (예시 `2024-01-01 ~ 2024-12-31`) |
| `신고내역[]` | `신고서`, `신고구분`, `신고상세`, `세목`, `작성방법` | String | 신고서 종류, 정기·수정 등 구분, 상세 구분, 세목, 작성 방법 (예시 `종합소득세`, `정기신고`, `일반`, `소득세`, `전자신고`) |
| `신고내역[]` | `납부년월` | String | 납부 연월 원문, 예 `YYYYMM`. 납부 내역이 없으면 빈 값 |
| `신고내역[]` | `납부금액`, `고지금액` | Integer | 납부금액(원), 고지금액(원) |

신고가 없으면 `신고내역`은 빈 배열입니다. 응답 구조의 다른 부분(`data.status` 아홉 가지, `sources`, `resultExpiresAt`, `errorCode` 다섯 가지)은 다른 간편인증 조회와 같고, 결과를 받은 뒤 24시간 안의 재조회는 무료입니다.

## 날짜와 금액을 화면에 올리기 전에 정리하기

문서가 `신고일`을 "원문"이라고 부르고 "구분 기호는 자료에 따라 다르다"고 적은 것은 값마다 `20250531`처럼 올 수도, 구분 기호가 들어 있을 수도 있다는 뜻입니다. `납부년월`도 원문이며 비어 있을 수 있고, `과세기간`은 두 날짜가 하나의 문자열에 들어 있습니다. 아래는 이 세 가지를 정리해 연도별로 묶는 기획 예시입니다.

```python
# 문서의 필드로 만든 예시이며 에이픽 제공 코드가 아님
import re
from collections import defaultdict

def digits(s):
    return re.sub(r"\D", "", s or "")

def norm_date(s):
    d = digits(s)
    return f"{d[0:4]}-{d[4:6]}-{d[6:8]}" if len(d) >= 8 else None

def period_start_year(s):
    m = re.findall(r"\d{4}-\d{2}-\d{2}", s or "")
    return m[0][:4] if m else None

def group_by_year(result: dict):
    out = defaultdict(list)
    for row in result.get("신고내역", []):
        out[period_start_year(row.get("과세기간")) or "미상"].append({
            "신고일": norm_date(row.get("신고일")),
            "신고서": row.get("신고서"),
            "납부": row.get("납부금액", 0),
            "고지": row.get("고지금액", 0),
            "납부년월": digits(row.get("납부년월")) or None,
        })
    return dict(out)
```

원문을 버리지 말고 정규화한 값과 함께 저장하면, 형식이 예상과 다를 때 원인을 찾기 쉽습니다. 금액은 문서상 원 단위 정수이므로 소수 변환 없이 정수로 다룹니다.

![국세 신고내역조회 API 인증 요청 결과 조회 두 단계 안내 화면](images/g-tax-return-history-api-fields/03.png)

*스크롤 화면에는 인증 요청·승인·결과 준비·결과 조회 4칸과 단계별 단가 안내가 보입니다.*

## 요금: 60P 기본 단위와 기간 배수

문서는 결과 단가를 "60P × 데이터셋 수(1) × 기간 배수(기간 `years`, 기본 1년)"로 풀이하고, 기간 배수는 상품의 기간 입력 조건에 따라 적용된다고 적습니다.

| 구성 | 문서 값 |
|---|---|
| 인증 요청 | 20P (사용자에게 발송될 때) |
| 결과 단가(기본 기간) | 60P (60P × 1 × 1) |
| 기간 확장 | 60P × 기간 배수 |
| 재조회 | 결과 수령 후 24시간 안 무료(`charged=false`) |
| 이용 조건 | 최소 1회 결제 후 충전 포인트 (무료 포인트 제외) |

같은 계열의 납부·환급·체납조회는 같은 식에서 데이터셋 수가 4(결과 240P)로 적혀 있어, 두 문서의 60P가 같은 기본 단위라는 점은 확인됩니다. `years`를 늘렸을 때 배수가 정확히 어떻게 계산되는지는 표로 제공되지 않습니다. 문서 예시의 `years=3` 금액은 알 수 없으니 소량 호출 뒤 `api.cost`로 확인하세요. 신고·납부를 함께 받는 묶음은 결과 210P이고([문서](https://apick.app/dev_guide/data_tax_bundle)), 여러 조회를 골라 받는 개인 국세 통합조회는 고른 단가의 합으로 과금한다고 안내합니다.

## 오류 처리

| 상황 | HTTP | 문서의 안내 |
|---|---|---|
| 이름·생년월일·휴대전화 누락·형식 오류 | 400 | 값을 고쳐 다시 요청, 발송 전이라 차감 없음 |
| `authProvider` 허용값 아님, `telco` 누락 | 400 | 방식 표의 값, 통신사 코드 보냄 |
| 인증서 종류와 `business_type` 불일치 | 400 | 인증서에 맞게 요청, 차감 없음 |
| 앞선 요청 처리 중 | 429 | 인증 요청을 다시 보내지 말고 `transactionId`로 조회 |
| 결과 청구 시점 포인트 부족 | 402 | 충전 후 같은 `transactionId`로 재조회 |
| 없는 `transactionId`·다른 상품 경로 | 404 | `/rest/get_tax_return_history`로 조회 |
| 승인 거부·5분 미승인 | 200 | `AUTH_REJECTED`·`AUTH_EXPIRED`, 인증 요청부터 다시 |
| 조회하지 못함·기관 점검 | 200 | `FAILED`, `COLLECT_FAILED`·`SERVICE_MAINTENANCE`, 결과 단가 없음 |
| 24시간이 지난 재조회 | 200 | `errorCode=RESULT_EXPIRED`, 인증 요청부터 다시 |

`COLLECT_FAILED`의 `data.message`에는 기관 서비스 점검·중지, 사업자 세적정보를 확인하지 못함, 휴업·폐업 사업자, 로그인한 계정과 사업자 구분이 다름 같은 원인이 올 수 있다고 적혀 있습니다. 결과 대기는 5→10→20→30초 이후 30초 유지가 클라이언트 권장값이고, 폴링 루프에서 인증 요청을 다시 보내지 말라고 안내합니다.

## 개인정보·세무 정보 유의

신고내역에는 개인의 소득 신고 이력과 납부 금액이 담길 수 있습니다. 이 API는 본인 간편인증 승인을 전제로 하므로, 동의 화면에서 어떤 자료를 왜 받는지 알리고 이름·생년월일·휴대전화·결과를 로그와 분석 도구에 남기지 마세요. 호출은 서버에서만 하고 인증키는 서버 환경변수에 두며, 보관 기간과 접근 권한은 서비스 내부 기준과 관련 법령을 확인해 정합니다. 신고 이력으로 사업의 지속성을 판단하거나 세금을 계산하는 일은 세무 전문가와 심사 담당자의 영역입니다. 문서도 조회 결과가 심사·진단·거래 안전을 보장하지 않는다고 적고 있습니다.

![국세 신고내역조회 API 신고일 과세기간 납부년월 필드 형식 비교](images/g-tax-return-history-api-fields/04.png)

*신고일, 과세기간, 납부년월, 금액 필드의 문서 형식과 주의점을 표로 비교했습니다.*

## 문서에서 확인되지 않는 부분

- 결과 규격 제목은 `result.taxReturnHistory`이지만 응답 예시의 `result`에는 `조회기간`, `합계`가 바로 들어 있습니다.
- 예시의 `합계.건수`는 12이지만 `신고내역`에는 한 건만 보입니다. 예시는 가상 값이며 목록을 줄여 보여 준 것으로 읽힙니다.
- `신고구분`, `신고상세`, `작성방법`이 가질 수 있는 값의 목록은 없습니다.
- `years`에 따른 결과 단가 계산 표가 없습니다.

## 활용 장면 (기획 예시)

아래는 기획 예시이며 실제 고객 사례가 아닙니다.

- 기장 고객 온보딩: 고객이 동의하면 연도별로 묶은 신고서 종류를 보여 주고, 담당 세무사가 어떤 신고가 있었는지 먼저 확인하는 화면.
- 상담 사전 준비: `신고내역`이 빈 배열이면 "신고 이력 없음"이 아니라 "조회 구간 안에 제출된 신고서가 없음"으로 표시해 해석 범위를 좁히는 문구.
- 연수 선택 화면: `years` 선택지와 함께 실제 차감액은 `api.cost`로 확인한 값만 안내.

![국세 신고내역조회 API 20P 60P years 숫자 도해](images/g-tax-return-history-api-fields/05.png)

*인증 20P, 결과 60P, 60P×1 공식, years 1~10 범위를 숫자로 정리했습니다.*

## 자주 묻는 질문

**신고내역조회에서 어떤 자료를 받나요?**
조회기간, 합계(건수·납부금액·고지금액), 신고내역(신고일, 과세기간, 신고서, 신고구분, 신고상세, 세목, 작성방법, 납부년월, 납부금액, 고지금액)입니다.

**조회 비용은 어떻게 확인하나요?**
인증 요청이 발송될 때 20P, 결과가 처음 반환될 때 60P(기본 기간)가 차감됩니다. `api.cost`와 `data.charged`가 이번 호출의 실제 비용입니다.

**자료가 비어 있으면 어떻게 처리하나요?**
신고가 없으면 `신고내역`은 빈 배열입니다. 조회가 안 된 경우는 `FAILED`로 오고 결과 단가가 없으며 `data.message`를 확인하세요.

**신고일 형식은 하나로 고정인가요?**
문서는 `YYYYMMDD` 예를 들면서도 구분 기호는 자료에 따라 다르다고 적었습니다. 위 예시처럼 숫자만 뽑아 정규화하세요.

## 마무리와 공식 문서

국세 신고내역조회 API는 필드 수가 많지 않지만 `신고일`, `과세기간`, `납부년월`이 원문 문자열이라 정규화 단계가 중요합니다. 2026-11-30 공개 문서 기준이며, 기간 배수 계산은 응답으로 확인하세요. 최신 내용은 [에이픽 바로가기](https://apick.app)와 [공식 개발가이드](https://apick.app/dev_guide/data_tax_return_history)에서 확인하세요.

#에이픽 #apick #국세신고내역조회API #req_tax_return_history #신고내역 #간편인증 #years #개발가이드
