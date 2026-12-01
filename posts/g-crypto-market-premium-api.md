---
id: apick-20261130-g-crypto-market-premium-api
title: 암호화폐 통합 시세 API, 김치프리미엄 premium_percent 읽는 법 #에이픽 #암호화폐시세API #김치프리미엄
labels: [암호화폐 통합 시세 API, 김치프리미엄 API, 코인 시세 API, 에이픽, 김치프리미엄 계산, 거래소 시세 비교 API, crypto_market, premium_percent, apick, 국내외 코인 시세]
status: ready
---
거래소마다 코인 시세가 조금씩 달라서 국내 가격과 해외 가격을 직접 비교하려면 호출 시점이 어긋나기 쉽습니다. 이 글은 에이픽 개발가이드의 암호화폐 통합 시세 API 가 코인 심볼을 받아 국내 원화 시세, 국외 USDT 시세, 원화 환산 기준가, 김치프리미엄(premium_percent)을 한 번에 돌려주는 방식과, 응답 값을 읽는 규칙을 문서 기준으로 정리합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했으며, 투자 판단이나 매매 추천이 아니라 API 사용법 안내입니다.

![암호화폐 통합 시세 API 개발가이드 첫 화면, 에이픽 apick 김치프리미엄](images/g-crypto-market-premium-api/01.png)

*문서 첫 화면에 통합 시세·김치프리미엄 소개와 POST 주소, 기본 단가 30P가 보입니다.*

## 암호화폐 통합 시세 API 한눈에 보기

문서의 소개는 "국내외 주요 거래소의 실시간 시세를 한 번에 모아 주고, 원화 환산 기준가와 한국 시장 프리미엄(김치프리미엄)을 함께 계산합니다"입니다. 심볼을 쉼표로 구분해 보내면 국내 거래소의 원화 시세와 국외 거래소의 USDT 시세를 한 번에 돌려줍니다.

| 항목 | 값 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/crypto_market |
| 인증 | Bearer 키 |
| 요청 형식 | form-data (multipart/form-data) |
| 응답 | JSON |
| 기본 단가 | 30P, 건당 |
| 이용 조건 | 최소 1회 결제 후 충전 포인트로 이용(무료 포인트 제외) |

문서가 꼽는 도입 효과는 거래소별 시세를 한 번에, 가격 차이를 같은 시점으로 비교, 시세 표 갱신 자동화입니다. 사용처로는 거래소 간 가격 비교, 시세 알림 서비스, 포트폴리오 가치 계산을 듭니다.

## 요청 파라미터와 호출 예시

파라미터는 symbols 하나이고 선택입니다. 심볼을 쉼표로 구분해 보내며(예: BTC,ETH,XRP) 생략하면 BTC,ETH,XRP,SOL,DOGE 가 기본값입니다. 오류표에 따르면 심볼은 2~10자 영문·숫자의 대문자로 쓰고, 한 번에 20개까지 조회할 수 있습니다.

아래는 문서의 사용 예시에서 키 자리만 YOUR_API_KEY 로 바꾼 호출입니다. 문서의 파라미터로 만든 예시이며 에이픽이 제공한 코드를 그대로 옮긴 것은 아닙니다.

```bash
# 예시 1: 주요 코인 시세와 프리미엄 한 번에 보기
curl --fail-with-body --request POST 'https://apick.app/rest/crypto_market' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'symbols=BTC,ETH,XRP,SOL'

# 예시 2: 여러 코인을 받아 프리미엄이 큰 순서로 정렬해 볼 때
curl --fail-with-body --request POST 'https://apick.app/rest/crypto_market' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'symbols=BTC,ETH,XRP,SOL,DOGE,ADA,TRX,AVAX'
```

![암호화폐 통합 시세 API 호출 순서, 에이픽 apick](images/g-crypto-market-premium-api/02.png)

*심볼 전송부터 부분 실패 점검까지 네 단계로 정리했습니다.*

## 응답 구조, 국내·국외 시세와 김치프리미엄

문서의 응답 예시는 아래와 같습니다. 정적 연동 예시이며 실제 시세가 아닙니다. 값이 길어 BTC 한 종목만 옮겼습니다.

```json
{
  "data": {
    "as_of": "2026-11-01T07:21:04.512Z",
    "fx": { "usdt_krw": 1385.2 },
    "assets": [
      {
        "symbol": "BTC",
        "domestic": [
          { "market": "upbit", "currency": "KRW", "price_krw": 132450000,
            "change_percent_24h": 1.24, "volume_24h_krw": 81234567890,
            "high_krw": 133100000, "low_krw": 130200000 }
        ],
        "global": [
          { "market": "binance", "pair": "BTCUSDT", "price_usdt": 95120.4,
            "change_percent_24h": 1.08, "volume_24h_usdt": 2851234567,
            "high_usdt": 95800.2, "low_usdt": 93810.5 }
        ],
        "reference_price_krw": 131761829.28,
        "premium_percent": 0.52,
        "premium_source": { "domestic_market": "upbit", "global_market": "binance" }
      }
    ],
    "summary": { "requested": 3, "domestic_markets": 2, "premium_computed": 3 },
    "partial": false,
    "warnings": [],
    "success": 1
  },
  "api": { "success": true, "cost": 30, "ms": 812, "pl_id": 50231 }
}
```

문서의 응답 필드 표에서 설명이 확인되는 항목은 아래와 같습니다. 표는 40개 필드를 안내하지만 26개 하위 필드는 접혀 있어 수집 본문에 없습니다. 그 하위 필드의 이름은 위 응답 예시에서 확인한 것입니다.

| 필드 | 문서의 설명(요약) |
|---|---|
| data.as_of | 시세를 모은 시각. 초 단위까지 포함한 국제표준시 표기 |
| data.fx.usdt_krw | 국내에서 거래되는 USDT 의 원화 시세. 확인하지 못하면 null |
| data.assets | 요청한 심볼 순서대로 담긴 결과. 심볼마다 국내 시세(domestic)·국외 시세(global)·프리미엄 |
| data.partial | 일부 심볼이나 거래소의 시세가 빠졌으면 true |
| data.warnings | 빠진 값에 대한 안내 문구. 모두 정상이면 빈 배열 |
| data.success | 1 정상, 0 실패 |
| api.cost | 실제 차감 포인트 |

예시 응답에서 읽히는 항목은 국내 시세의 market·currency·price_krw·change_percent_24h·volume_24h_krw·high_krw·low_krw, 국외 시세의 market·pair·price_usdt 와 같은 24시간 지표, 환산 기준가 reference_price_krw, 프리미엄 premium_percent, 계산에 쓴 거래소를 알려 주는 premium_source 입니다.

## premium_percent 읽는 법

문서의 설명은 명확합니다. premium_percent 가 양수면 국내 시세가 더 높고, 2.5 라면 국내 시세가 환산 기준가보다 2.5% 높다는 뜻입니다. 음수면 국내 시세가 더 낮습니다. 환산 기준가를 계산하지 못한 코인은 premium_percent 가 null 이므로 비교에서 빼야 하고, data.summary.premium_computed 로 계산된 코인 수를 확인합니다.

문서의 예시 값으로 직접 계산해 보면 이 설명과 맞습니다. 국내 시세 132,450,000원을 환산 기준가 131,761,829.28원으로 나누고 1을 빼면 약 0.52% 이고, 예시의 premium_percent 0.52 와 같습니다. 국외 USDT 시세에 USDT 원화 시세를 곱한 값과 환산 기준가의 관계도 따져 볼 수 있습니다. 95,120.4 × 1,385.2 는 약 131,760,778원으로, 예시의 reference_price_krw 와 천 원 안팎에서 차이가 납니다. 예시의 usdt_krw 가 반올림된 값일 수도 있지만 환산 기준가를 구하는 식은 문서에 명시되어 있지 않으므로, 검증이 필요하면 직접 계산하기보다 응답의 reference_price_krw 를 그대로 쓰세요.

as_of 는 국제표준시이므로 한국 시각으로 보여 줄 때는 9시간을 더해야 합니다. 예시의 2026-11-01T07:21:04.512Z 는 한국 시각으로 같은 날 16시 21분입니다. 같은 요청 안의 값은 같은 시점에 모은 값이라는 점이 이 API 가 내세우는 특징입니다.

![암호화폐 통합 시세 API premium_percent 해석표](images/g-crypto-market-premium-api/03.png)

*프리미엄 값의 부호와 null 처리를 표로 정리했습니다.*

## 응답 정렬과 부분 실패 처리 예시

아래 Python 은 이미 받은 data 를 읽어 프리미엄이 큰 순서로 정렬하고 부분 실패를 점검하는 이 글의 예시입니다. 에이픽 제공 코드가 아니며 문서의 필드 이름만 따랐습니다.

```python
def rank_premium(data):
    if data.get("partial"):
        print("일부 시세 누락:", data.get("warnings"))
    rows = [a for a in data["assets"] if a.get("premium_percent") is not None]
    rows.sort(key=lambda a: a["premium_percent"], reverse=True)
    for a in rows:
        print(a["symbol"], a["premium_percent"])
    print("계산된 코인 수:", data["summary"]["premium_computed"], "/ 요청:", data["summary"]["requested"])
```

premium_percent 가 null 인 항목은 정렬에서 빼고, partial 이 true 면 warnings 를 사용자에게 함께 보여 주는 것이 문서의 안내와 맞습니다. 이 값은 시세 정보일 뿐이며 이 글이 매수·매도 시점을 권하는 것은 아닙니다. 투자 판단은 이용자가 직접 해야 합니다.

## 오류와 요금

업무 실패는 data.error 와 data.success 0 으로 오고 api.cost 는 0 입니다. 이 API 의 서비스 오류는 세 가지입니다.

| HTTP | data.error | 원인·조치 |
|---|---|---|
| 400 | 코인 심볼이 올바르지 않습니다. 쉼표로 구분해 2~10자 영문·숫자로 보내 주세요. | 대문자 영문·숫자만 쓰고 빈 값만 보내지 않기 |
| 400 | 심볼은 한 번에 20개까지 조회할 수 있습니다. | 20개를 넘겼으니 나눠서 호출 |
| 424 | 시세를 가져오지 못했습니다. 잠시 후 다시 시도해 주세요. | 모든 거래소에서 시세를 받지 못함, 잠시 후 재요청 |

인증·포인트 오류는 result.error 로 오고 유효하지 않은 API키(401), 허용되지 않은 IP(401), 비활성화된 계정(401), 포인트 부족(200), 무료 포인트로 사용할 수 없는 서비스(200), 인증 정보 확인 실패(424)가 있습니다. 단가는 건당 30P 이고 응답 예시는 3개 심볼 요청에 cost 30 입니다. 심볼 수에 따라 단가가 달라지는지는 문서에 적혀 있지 않으므로 응답의 api.cost 로 확인하세요. 예를 들어 5분마다 한 번씩 하루 288회 호출한다고 가정하면 288 × 30P = 8,640P 입니다. 이 계산은 가정한 숫자이며, 호출 주기는 서비스가 정합니다.

![암호화폐 통합 시세 API 요청 예제와 응답 예시, 에이픽 apick](images/g-crypto-market-premium-api/04.png)

*스크롤한 화면에 symbols 요청 예제와 응답 예시가 보입니다.*

## 활용 장면(기획 예시)

실제 고객 사례가 아니라 문서의 사용처를 바탕으로 한 기획 예시입니다.

- 거래소 간 가격 비교 화면: 보유 코인 심볼을 모아 한 번에 호출하고, 국내 원화가와 국외 USDT 가를 나란히 보여 줍니다. 값마다 as_of 를 함께 표시해 같은 시점의 비교임을 알립니다.
- 시세 알림: 정해 둔 기준을 넘는 premium_percent 가 보이면 알림을 보냅니다. 기준값은 서비스가 정하며 문서에 기준값은 없습니다.
- 포트폴리오 가치 계산: 보유 수량에 국내 원화 시세를 곱하는 계산에 쓰되, 어느 거래소 값을 기준으로 삼을지는 domestic 배열의 market 으로 정합니다.

## 문서에서 확인되지 않거나 어긋나 보이는 부분

- data.summary 의 설명이 "공고의 짧은 요약입니다. 본문 전체는 description_html 에서 확인하세요"로 적혀 있는데, 응답 예시의 summary 는 requested·domestic_markets·premium_computed 입니다. 다른 API 의 설명이 섞인 것으로 보이므로 예시를 기준으로 읽되 실제 응답으로 확인하세요.
- 지원 거래소의 전체 목록, 시세 갱신 주기, 호출 한도는 문서에 없습니다. 예시의 market 값 upbit 과 binance 는 예시일 뿐입니다.
- 응답 필드 40개 중 26개 하위 필드의 설명은 접혀 있어 이 글에서 다루지 못했습니다.
- reference_price_krw 를 구하는 식과 premium_source 의 선택 기준은 문서에 적혀 있지 않습니다.
- 응답 예시의 domestic_markets 는 2 인데 BTC 의 domestic 배열에는 한 항목만 보입니다. 지면을 줄이려고 예시를 줄였을 가능성이 있습니다.

## 자주 묻는 질문

**Q. symbols 를 생략하면 어떻게 되나요?**
A. 문서에 따르면 BTC,ETH,XRP,SOL,DOGE 가 기본값으로 조회됩니다.

**Q. premium_percent 가 음수면 무슨 뜻인가요?**
A. 국내 시세가 환산 기준가보다 낮다는 뜻입니다. 양수는 국내 시세가 더 높다는 뜻입니다.

**Q. premium_percent 가 null 이면 어떻게 하나요?**
A. 환산 기준가를 계산하지 못한 것이므로 비교에서 빼고, data.summary.premium_computed 로 계산된 코인 수를 확인합니다.

**Q. 한 번에 몇 개까지 조회되나요?**
A. 심볼은 한 번에 20개까지입니다. 넘기면 400 오류가 오고 과금되지 않으니 나눠서 호출하세요.

**Q. 무료 포인트로 써 볼 수 있나요?**
A. 아니요. 최소 1회 결제 후 충전 포인트로 이용할 수 있고, 무료 포인트만 있으면 오류 문구가 옵니다.

## 마무리와 공식 문서 링크

암호화폐 통합 시세 API 는 심볼 목록을 한 번 보내 국내·국외 시세와 김치프리미엄을 같은 시점의 값으로 받는 구조이고, 읽는 핵심은 premium_percent 의 부호와 null, partial·warnings 입니다. 2026-11-30 공개 화면 기준이므로 연동 전에 [암호화폐 통합 시세·김치프리미엄 개발가이드](https://apick.app/dev_guide/crypto_market)에서 단가와 오류 문구를 다시 확인하세요. 서비스 전체는 [에이픽 바로가기](https://apick.app)에서 볼 수 있습니다.

![암호화폐 통합 시세 API 단가와 심볼 개수 숫자 정리](images/g-crypto-market-premium-api/05.png)

*단가와 심볼 한도, 기본 심볼 수를 숫자 카드로 정리했습니다.*

#에이픽 #apick #암호화폐통합시세API #김치프리미엄API #코인시세API #거래소시세비교 #premium_percent #개발가이드
