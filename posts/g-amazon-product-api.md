---
id: apick-20261130-g-amazon-product-api
title: 아마존 상품 정보 조회 API 사용법, ASIN·주소로 가격·재고 확인 #에이픽 #아마존상품조회API #ASIN조회
labels: [아마존 상품 정보 조회 API, 아마존 ASIN 조회, 해외 상품 가격 추적, 에이픽, 아마존 상품 조회 API, 아마존 가격 모니터링, amazon product API, amazon_product, apick, 역직구 가격 비교]
status: ready
---
해외 마켓의 경쟁 상품이나 소싱 후보를 매일 열어 가격과 재고를 확인하다 보면 변화는 늘 한발 늦게 눈에 들어옵니다. 아마존 상품 정보 조회 API는 상품 주소 또는 ASIN 한 가지만 보내면 상품명·브랜드·판매가·정가·통화·평점·리뷰 수·재고·판매자·카테고리·특징·고객 리뷰 요약·이미지를 JSON 한 덩어리로 돌려주는 호출입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 개발가이드를 정리한 설명서로, 주소와 ASIN을 고르는 기준, 국가별 조회 방법, 응답 필드, 20P 요금, 시간 제한, 그리고 문서 안에서 서로 어긋나 보이는 부분까지 함께 다룹니다.

![아마존 상품 정보 조회 API 개발가이드, POST 주소와 기본 단가 20P](images/g-amazon-product-api/01.png)

*개발가이드 위쪽에서 아마존 상품 주소 또는 ASIN 조회 소개와 POST 주소, 기본 단가 20P를 확인한 화면입니다.*

## 아마존 상품 정보 조회 API가 돌려주는 것

문서의 설명은 "아마존 상품 주소 또는 ASIN으로 상품명·가격·평점·리뷰 수·재고·판매자·특징·이미지를 조회합니다"입니다. 상품 한 건을 조회하는 API이며 검색 결과나 카테고리 목록을 훑는 용도가 아닙니다. 문서가 소개하는 이용 장면은 역직구·구매대행 셀러의 가격 추적, 해외 소싱 상품의 경쟁력 분석, 브랜드의 해외 판매 리뷰 모니터링 세 가지입니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST `https://apick.app/rest/amazon_product` |
| 인증 | Authorization 헤더의 Bearer 키 |
| 요청 형식 | multipart/form-data |
| 응답 | JSON (`data`와 `api` 두 묶음) |
| 요금 | 기본 단가 20P, 건당 |
| 응답 시간 | 보통 5~10초, 최대 15초 (클라이언트 제한 시간은 20초 이상 권장) |
| 실패 요금 | 입력 오류·상품 없음·시간 초과 등 실패한 호출은 차감 없음 |

## url과 asin, 어느 쪽을 보낼까

요청 파라미터는 `url`과 `asin` 두 개이며 둘 중 하나만 보내면 됩니다. 둘 다 보내면 `url`을 사용합니다. 선택에 따라 조회되는 국가가 달라지는 점이 이 API에서 가장 놓치기 쉬운 부분입니다.

| 보내는 값 | 조회 기준 | 문서의 설명 |
|---|---|---|
| `asin`만 | 미국 아마존(amazon.com) | ASIN은 10자리, 상품 페이지 주소의 `/dp/` 뒤 값 |
| `url` | 그 주소의 나라 | `/dp/ASIN`, `/gp/product/ASIN` 형식을 받음 |
| 둘 다 | `url` 사용 | `asin`은 무시됨 |
| 검색 결과·카테고리 주소 | 받지 않음 | 상품 상세 주소만 가능 |

상품명이 들어간 긴 주소나 `?th=1` 같은 쿼리스트링이 붙은 주소도 그대로 보낼 수 있습니다. 응답의 `data.url`에는 `/dp/ASIN` 형식으로 정리된 주소가 돌아오므로, 저장할 때는 이 값을 쓰면 같은 상품을 같은 키로 모을 수 있습니다.

![아마존 상품 정보 조회 API url과 asin 비교, 미국 기준과 국가별 주소](images/g-amazon-product-api/02.png)

*asin만 보낼 때와 url을 보낼 때 조회 기준이 달라지는 점을 정리한 도해입니다.*

## 조회할 수 있는 아마존 도메인 19곳

미국 외 아마존 상품은 해당 나라의 상품 주소를 `url`로 보내야 합니다. 문서가 밝힌 지원 도메인은 다음 19개입니다.

| 지역 | 도메인 |
|---|---|
| 북미·중남미 | amazon.com, amazon.ca, amazon.com.mx, amazon.com.br |
| 유럽 | amazon.co.uk, amazon.de, amazon.fr, amazon.it, amazon.es, amazon.nl, amazon.se, amazon.pl, amazon.com.tr |
| 아시아·태평양 | amazon.co.jp, amazon.com.au, amazon.in, amazon.sg |
| 중동 | amazon.ae, amazon.sa |

나라가 달라지면 `data.currency`도 그 나라 통화로 옵니다. 문서는 가격을 비교할 때 통화를 함께 저장하라고 안내합니다. 같은 ASIN이 모든 나라에 존재한다는 보장은 문서에 없으며, 없는 상품은 HTTP 404로 끝나고 과금되지 않습니다.

## 호출 예시

문서의 세 가지 사용 예시를 그대로 옮겼습니다. 각각 ASIN만 보내는 경우, 긴 상품 주소를 보내는 경우, 일본 아마존 주소를 보내는 경우입니다.

```bash
# 1) ASIN으로 조회 (미국 아마존 기준)
curl --fail-with-body --request POST 'https://apick.app/rest/amazon_product' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'asin=B0BDHWDR12'

# 2) 상품 주소로 조회 (쿼리스트링이 붙어도 됨)
curl --fail-with-body --request POST 'https://apick.app/rest/amazon_product' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'url=https://www.amazon.com/Echo-Dot-5th-Gen/dp/B0BDHWDR12?th=1'

# 3) 다른 나라 상품은 그 나라 주소로
curl --fail-with-body --request POST 'https://apick.app/rest/amazon_product' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'url=https://www.amazon.co.jp/dp/B0BDHWDR12'
```

## 응답 필드: data 안의 20개

문서의 응답 예시(정적 연동 예시이며 실제 계정을 조회한 값이 아닙니다)는 AirPods Pro 상품 한 건의 형태를 보여 줍니다. 필드를 용도별로 묶었습니다.

| 묶음 | 필드 | 설명 |
|---|---|---|
| 식별 | `asin`, `url`, `model_number`, `date_first_available` | 상품 고유 번호, 정리된 주소, 제조사 모델 번호, 처음 판매를 시작한 날짜(상품 페이지 표기 그대로) |
| 이름 | `title`, `brand`, `categories` | 상품명, 브랜드, 카테고리 목록 |
| 가격 | `price`, `original_price`, `currency` | 판매가, 할인 전 정가(없으면 null), 통화 코드 |
| 평판 | `rating`, `reviews_count`, `bought_past_month`, `customers_say` | 평점, 리뷰 수, 지난달 구매 수 표기값(없으면 null), 고객 리뷰 요약 문구 |
| 재고·판매 | `availability`, `is_available`, `seller_name` | 사람이 읽는 재고 문구, 구매 가능 여부, 판매자 이름 |
| 설명·이미지 | `features`, `image_url`, `image_urls` | 상품 특징 목록(최대 20개), 대표 이미지, 이미지 목록 |

`api` 묶음에는 `success`, `cost`, `pl_id`, `ms`가 있습니다. 문서는 정산 기준이 화면의 표시 단가가 아니라 `api.cost`라고 안내합니다.

## 가격과 재고를 읽는 방법

문서의 응답 처리 안내를 요약하면 다음과 같습니다. HTTP 200이고 `data.error`가 없으면 성공이며, 실패하면 `data.error`에 안내 문구가 담기고 `api.cost`는 0입니다. `price`와 `original_price`는 숫자이고 단위는 `currency`입니다. 할인율은 두 값으로 직접 계산하라고 되어 있고, 가격이 표시되지 않은 상품은 null입니다. `is_available`이 false면 현재 구매할 수 없는 상품이고, 사람이 읽는 재고 문구는 `availability`에 있습니다.

아래는 이 글을 위해 문서의 필드 이름으로 만든 Python 예시이며 에이픽 제공 코드가 아닙니다. null을 0으로 해석하지 않도록 먼저 값을 확인합니다.

```python
data = res.json()["data"]
if "error" in data:
    raise RuntimeError(data["error"])       # 실패 문구를 그대로 기록
price, orig = data.get("price"), data.get("original_price")
discount = round((orig - price) / orig * 100, 1) if price is not None and orig else None
row = (data["asin"], data["currency"], price, orig, discount, data["is_available"])
```

문서 예시에서는 판매가와 정가가 모두 263.86이라 계산하면 할인율은 0.0입니다. 이처럼 정가가 판매가와 같은 경우도 응답에 나올 수 있습니다.

![아마존 상품 정보 조회 API 요청 예제와 응답 필드, 가격 재고 평점](images/g-amazon-product-api/03.png)

*스크롤 화면에서 요청 예제와 응답 예시, 가격·재고·평점 필드를 확인한 화면입니다.*

## 시간 제한과 재조회 주의

응답까지 보통 5~10초가 걸리고 최대 15초이므로 클라이언트 제한 시간은 20초 이상으로 두라고 문서가 안내합니다. 또 같은 상품을 10분 안에 다시 조회하면 앞선 결과와 같은 값이 올 수 있습니다. 가격 변동을 보려는 목적이라면 조회 간격을 10분보다 길게 잡는 것이 합리적입니다. 이 간격 해석은 문서 문장을 바탕으로 한 제안이고, 이런 응답이 과금되는지는 문서에 따로 적혀 있지 않습니다.

실패 응답의 HTTP 상태는 네 가지입니다.

| HTTP | 상황 | 문서의 안내 |
|---|---|---|
| 400 | 입력 오류 | `url`과 `asin`이 모두 없거나 ASIN이 10자리가 아니거나 도메인·주소 형식이 맞지 않음. 요금 차감 없음 |
| 404 | 상품 없음 | 상품 페이지 주소를 확인. 요금 차감 없음 |
| 408 | 시간 초과 | 잠시 후 다시 요청. 요금 차감 없음 |
| 424 | 조회 실패 | 잠시 후 다시 요청. 요금 차감 없음 |

408과 424는 잠시 후 한 번만 다시 시도하고, 같은 입력으로 짧은 간격의 자동 반복은 하지 말라는 것이 문서의 안내입니다. 잘못된 키와 허용되지 않은 IP(HTTP 401), 포인트 부족(HTTP 200의 `result.error`)은 모든 에이픽 API에 공통이며 과금되지 않습니다.

## 활용 장면 (기획 예시)

아래는 문서의 값으로 만든 기획 예시이며 실제 이용 사례나 성과가 아닙니다. 구매대행 셀러가 해외 소싱 후보 30개를 하루 두 번 확인한다고 가정합니다. 하루 60건이므로 60 × 20P = 1,200P입니다. 각 호출에서 `price`·`currency`·`is_available`만 저장해 두면 전날과 비교해 가격이 바뀐 후보만 걸러 볼 수 있습니다. 브랜드 담당자라면 `rating`과 `reviews_count`, `customers_say`를 나라별 주소로 조회해 해외 판매 평판을 비교하는 표를 만들 수 있습니다. 나라마다 통화가 다르므로 가격 열에는 반드시 통화 열을 함께 둡니다.

![아마존 상품 정보 조회 API 요금과 지원 도메인 19곳](images/g-amazon-product-api/04.png)

*건당 요금, 지원 도메인 수, ASIN 길이, 응답 최대 시간을 숫자로 요약한 도해입니다.*

## 문서 안에서 어긋나 보이는 부분

해석하지 않고 그대로 병기합니다. 첫째, 문서 본문은 응답이 보통 5~10초, 최대 15초라고 하는데 정적 응답 예시의 `api.ms`는 21,240(약 21초)입니다. 둘째, 응답 필드 표는 `categories`를 "카테고리 이름과 페이지 주소가 들어 있다"고 설명하지만 응답 예시는 `["Electronics"]`처럼 문자열 배열이고, 응답 처리 안내는 "상위 분류부터 최대 10개"라고 합니다. 셋째, `rating`의 만점 기준은 "같은 문서의 설명을 확인하라"고만 되어 있고 숫자 범위가 따로 적혀 있지 않습니다. 구현 전에 실제 응답을 한 번 받아 형태를 확인하고, 실제 차감 포인트는 `api.cost`로 대조하세요. 아마존의 이용약관이나 데이터 이용 조건은 이 문서에 없으므로 서비스에 쓰기 전에 직접 확인하고, 법률 판단은 전문가와 상의하세요.

![아마존 상품 정보 조회 API 응답 저장 전 점검 목록](images/g-amazon-product-api/05.png)

*응답을 저장하기 전에 확인할 다섯 가지 항목입니다.*

## 자주 묻는 질문

**한국 아마존이나 다른 나라 상품도 되나요?**
지원 도메인 19곳의 상품 주소를 `url`로 보내면 됩니다. `asin`만 보내면 미국 기준입니다.

**검색 결과 주소를 넣으면 목록을 받을 수 있나요?**
받을 수 없습니다. 검색 결과·카테고리 주소는 받지 않으며 상품 한 건의 상세 주소만 조회합니다.

**상품이 없으면 요금이 나가나요?**
HTTP 404와 함께 실패로 끝나며 요금은 차감되지 않습니다.

**가격 변동을 놓치지 않으려면 몇 분마다 호출하나요?**
문서는 같은 상품을 10분 안에 다시 조회하면 같은 값이 올 수 있다고만 적고 있습니다. 적절한 주기는 이용하는 쪽이 정합니다.

## 정리와 공식 문서 링크

아마존 상품 정보 조회 API는 `url` 또는 `asin` 하나로 상품 한 건의 가격·재고·평판 정보를 건당 20P에 받는 호출입니다. 국가는 주소가 정하고, 가격은 통화와 함께 저장하며, 실패한 호출은 과금되지 않습니다. 최신 명세는 [아마존 상품 정보 조회 개발가이드](https://apick.app/dev_guide/amazon_product)에서, 인증키와 공통 오류는 [시작하기 가이드](https://apick.app/dev_guide/start)에서 확인하세요. 서비스 소개는 [에이픽 바로가기](https://apick.app)에 있으며, 가격과 조건은 2026-11-30 공개 문서 기준입니다.

#에이픽 #apick #아마존상품정보조회API #아마존ASIN조회 #해외가격모니터링 #amazonproductapi #역직구가격추적 #해외소싱분석
