---
id: apick-20261130-g-iros-monitor-cost-routes-api
title: 등기 변동 모니터링 API, 50P+60P×일수 비용 계산과 5개 경로 #에이픽 #등기변동모니터링API #등기신청사건
labels: [등기 변동 모니터링 API, 등기 변동 감지, 부동산 API, 에이픽, 등기신청사건 처리현황, 등기 변동 감지 비용 계산, 법인 등기 변동 모니터링, 부동산 등기 알림 API, iros_monitor, 등기 감시 기간 요금]
status: ready
---
담보로 잡은 부동산이나 거래 중인 법인의 등기에 새 신청이 접수되었는지를 매일 열람해서 확인하는 일은 사람이 하기엔 번거롭고, 매번 등기부를 떼면 비용도 쌓입니다. 에이픽의 등기 변동 모니터링 API는 부동산·법인의 등기신청사건 처리현황을 매일 확인해 새로 접수된 사건이나 진행 상태 변화를 감지하면 알려 주는 API입니다. 이 글은 등록 때 한 번에 차감되는 비용을 계산하는 방법, 5개 경로의 역할, 중간에 멈출 수 없다는 규칙을 개발가이드 기준으로 정리합니다.

![등기 변동 모니터링 API 개발가이드 화면, 등록 50P 매일 확인 60P](images/g-iros-monitor-cost-routes-api/01.png)

*개발가이드 맨 위에 POST 주소와 5개 경로, 요금 칸이 보입니다.*

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 직접 호출한 결과가 아니라 개발가이드에 적힌 내용과 문서 공식으로 계산한 값만 담았습니다. 부동산·등기 정보는 거래·투자 판단을 대신하지 않으며, 등기신청사건의 접수나 진행 상태 변화는 권리관계의 변동 가능성을 알리는 신호일 뿐 그 자체가 결론은 아닙니다. 판단은 전문가와 함께 하세요.

## 등기 변동 모니터링 API 5개 경로

모든 경로는 POST이고, 인증은 Authorization: Bearer 키, 요청 형식은 multipart/form-data, 응답은 JSON입니다.

| 경로 | 기능 | 요금 | 성공 결과 |
|---|---|---|---|
| /rest/iros_monitor | 대상 등록 | 50P + 60P × 기간을 한 번에 차감 | target_id, status "monitoring", total_price |
| /rest/iros_monitor/status | 대상 1건 상태·변동 조회 | 무료 | status, 변동 내역 changed |
| /rest/iros_monitor/changed | 변동 감지된 대상 묶음 조회 | 무료 | targets 목록 |
| /rest/iros_monitor/list | 내 전체 대상 목록 | 무료 | targets 목록(변동 정보 없음) |
| /rest/iros_monitor/terminate | 종료 요청 | 기간 중 중단 불가 | 오류 응답 IROS_MONITOR_NOT_CANCELABLE |

![등기 변동 모니터링 API 5개 경로와 요금 비교, 등록 상태 목록](images/g-iros-monitor-cost-routes-api/02.png)

*다섯 경로의 역할과 요금을 표로 비교했습니다.*

등록 한 번이 감시 기간 전체의 계약입니다. 등록 직후 1회 변동 검사를 수행해 최초 기록을 남기고(status "monitoring"), 이후 이 기준 기록과 비교해 매일 1회 새로 접수된 사건이나 진행 상태 변화가 있는지 확인한다고 문서가 설명합니다.

## 등록 파라미터

| 이름 | 필수 | 설명 |
|---|---|---|
| target_type | 필수 | realestate(부동산) 또는 corporation(법인) |
| duration_days | 선택 | 변동감지 기간(일). 1~1000, 생략하면 30일 |
| lot_no | 조건부 | 부동산일 때 필수. 부동산 고유번호 19자리(숫자만) |
| corp_biz_no | 조건부 | 법인일 때 corp_reg_no와 둘 중 하나 이상. 사업자등록번호 10자리 |
| corp_reg_no | 조건부 | 법인일 때 corp_biz_no와 둘 중 하나 이상. 법인등록번호 13자리 |
| notify_email | 선택 | 메일 알림 여부 Y 또는 N. 생략하면 Y |
| notify_channel | 선택 | Y(메일), S(문자), B(메일+문자), N(받지 않음). 생략하면 Y |
| idempotency_key | 선택 | 중복 등록·과금 방지 키, 최대 64자 |

문서는 화면의 주소 검색이 lot_no를 찾는 용도라고 설명합니다. 상태 조회에 필요한 값은 target_id 하나입니다(등록 응답으로 받은 대상 ID).

## 비용 계산: 50P + 60P × 일수

문서의 과금 규칙은 등록비 50P와 하루 60P × 변동감지 기간을 등록할 때 전액 선결제하는 방식입니다. 기준 확인 1회와 기간 중 매일 자동 확인이 모두 포함되고, 기간 중 추가 차감은 없다고 합니다.

| 기간 | 계산 | 차감 |
|---|---|---|
| 7일 | 50 + 60 × 7 | 470P (문서 공식으로 계산) |
| 30일 | 50 + 60 × 30 | 1,850P (문서 예시) |
| 60일 | 50 + 60 × 60 | 3,650P (문서 예시) |
| 90일 | 50 + 60 × 90 | 5,450P (문서 예시) |
| 365일 | 50 + 60 × 365 | 21,950P (문서 예시) |
| 1000일(상한) | 50 + 60 × 1000 | 60,050P (문서 공식으로 계산) |

기획 예시로 담보 부동산 20건을 90일 동안 감시한다면 건당 5,450P이므로 합계는 20 × 5,450 = 109,000P입니다. 이 값은 문서 공식에 가정한 건수를 곱한 계산이며, 실제 차감은 응답의 total_price와 charged로 확인해야 합니다.

변동 알림은 별도로 계산합니다. 문서는 알림을 켠 대상에 변동이 감지될 때마다 채널별로 한 번 보내며(기간 중 3번 변동이면 3회), 메일 10P, 문자 20P, 메일+문자 30P라고 설명합니다. 잔액이 모자라면 알림을 보내지 않습니다. 예를 들어 30일 감시에 메일+문자 알림을 켜고 변동이 3번 감지되었다고 가정하면 1,850 + 30 × 3 = 1,940P입니다(알림 비용을 문서 단가로 더한 가정 계산).

![등기 변동 모니터링 API 50P 등록비와 60P 하루 이용료, 30일 1,850P](images/g-iros-monitor-cost-routes-api/03.png)

*등록비와 일일 요금, 대표 기간의 합계를 큰 숫자 네 칸으로 정리했습니다.*

## 호출 예시

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다.

```bash
# 1) 대상 등록 (부동산, 30일)
curl --fail-with-body --request POST 'https://apick.app/rest/iros_monitor' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'target_type=realestate' \
  --form-string 'lot_no=1111010100100000001' \
  --form-string 'duration_days=30' \
  --form-string 'idempotency_key=monitor-collateral-0001'

# 2) 상태 조회 (무료)
curl --fail-with-body --request POST 'https://apick.app/rest/iros_monitor/status' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'target_id=TARGET_ID'
```

```python
import os, requests

BASE = "https://apick.app/rest/iros_monitor"
H = {"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"}  # 예: YOUR_API_KEY

def post(path: str, **fields):
    form = {k: (None, str(v)) for k, v in fields.items()}
    return requests.post(BASE + path, headers=H, files=form, timeout=35).json()

reg = post("", target_type="realestate", lot_no="1111010100100000001",
           duration_days=30, idempotency_key="monitor-collateral-0001")
data = reg.get("data", {})
if data.get("error_code"):
    print(data["error_code"], data.get("error"))      # 오류 표 참고
else:
    st = post("/status", target_id=data["target_id"])  # 무료 조회
    print(st["data"].get("status"), st["data"].get("change_count"))
```

문서의 예시 응답은 모두 오류 형식으로만 실려 있어서, 성공 응답의 필드는 본문 설명(target_id, status, duration_days, total_price, charged)을 기준으로 정리했습니다. idempotency_key 값은 이 글에서 임의로 정한 예입니다.

## 상태와 변동 응답 읽기

| 상황 | 응답 |
|---|---|
| 등록 성공 | data.target_id, data.status "monitoring", data.duration_days, data.total_price, data.charged |
| 모니터링 중 | status "monitoring", check_count, last_check_at, next_check_at, charged_point |
| 변동 감지 | status는 "monitoring" 그대로, data.changed(감지 시각·새로 접수된 사건·진행 상태 변화), changed_at, change_count |
| 기간 만료 | data.status "expired" |

변동이 감지되어도 상태가 바뀌지 않는다는 점이 중요합니다. 변동 여부는 status가 아니라 changed와 change_count로 판단하고, 변동 뒤에도 감시가 이어지므로 같은 대상이 changed 묶음 조회 목록에 계속 남습니다. 기간이 끝나 expired가 된 대상은 다시 시작할 수 없고, 계속 감시하려면 같은 대상으로 새로 등록해야 합니다.

![등기 변동 모니터링 API 지원 API 요약과 과금 환불 표 화면](images/g-iros-monitor-cost-routes-api/04.png)

*스크롤한 화면에는 지원 API 요약 표와 과금·환불 표가 보입니다.*

## 중단할 수 없다는 규칙

문서가 반복해서 강조하는 규칙은 결제한 기간 동안 중단과 환불이 없다는 점입니다. terminate 경로가 있지만 호출하면 IROS_MONITOR_NOT_CANCELABLE(409)이 와서 기간은 결제한 날까지 자동으로 이어진다고 안내합니다. 그러므로 등록 전에 기간을 신중히 정해야 합니다. 처음에는 짧은 기간으로 등록해 알림 흐름을 점검한 뒤 기간을 늘리는 방식이 비용 면에서 안전하다는 것은 이 글의 제안입니다. 문서가 권하는 것은 아니며, 짧게 등록하면 등록비 50P가 매번 붙는다는 점도 감안해야 합니다.

## 오류 코드

오류는 data.error(안내 문구)와 data.error_code로 옵니다.

| error_code | HTTP | 대처 |
|---|---|---|
| IROS_MONITOR_TARGET_TYPE_INVALID | 400 | target_type 값 확인 |
| IROS_MONITOR_TARGET_REQUIRED | 400 | 부동산 19자리, 법인 10자리 또는 13자리 확인 |
| IROS_MONITOR_DURATION_OUT_OF_RANGE | 400 | duration_days를 1~1000으로 |
| IROS_MONITOR_IDEMPOTENCY_CONFLICT | 409 | 같은 키로 다른 내용 요청. 새 요청에는 새 키 |
| IROS_MONITOR_LIMIT_EXCEEDED | 409 | 대상 수 한도 초과. 기간이 끝난 대상 정리 후 등록 |
| IROS_MONITOR_POINTS_INSUFFICIENT | 402 | 전액(50P + 60P × 기간)이 있어야 등록, 충전 후 재등록 |
| IROS_MONITOR_TARGET_NOT_FOUND | 404 | target_id 확인 |
| IROS_MONITOR_NOT_CANCELABLE | 409 | 기간 중 중단 불가 |
| IROS_MONITOR_ALREADY_ENDED | 409 | 끝난 대상. 같은 대상으로 새로 등록 |
| IROS_MONITOR_TEMPORARILY_UNAVAILABLE | 503 | 잠시 후 다시 시도 |

모니터링 대상 수 한도가 몇 개인지는 문서에 숫자가 적혀 있지 않습니다. 포인트 부족은 전액이 있어야 등록된다고만 하며, 부분 등록은 없습니다.

## 개인정보와 이용 조건

모니터링 대상은 부동산 고유번호나 법인의 사업자등록번호·법인등록번호이며, 문자 알림은 회원 정보에 등록한 휴대폰 번호로 보냅니다. 문서는 번호를 새로 넣거나 바꾸면 인증번호 발송과 확인을 마쳐야 저장되고(유효 5분, 확인 5회), 인증을 마치지 않은 번호로는 문자를 받을 수 없다고 안내합니다. 이 경우 메일 알림을 함께 켜 두기를 권합니다. 법인이나 개인과 관련된 등기 변동을 감시하는 목적은 정당한 이용 목적과 관련 법령 안에서 정해야 하며, 알림 메일과 감지 내용을 사내에서 공유하는 범위도 정해 두어야 합니다. 법령상의 기준은 관련 법령 확인이 필요합니다.

## 문서에서 어긋나거나 적혀 있지 않은 부분

- 5개 경로의 파라미터 표가 모두 같은 8개 항목으로 반복됩니다. 실제로 상태·종료 조회에 필요한 값은 target_id라고 서비스 조건 설명에 따로 적혀 있으며, 묶음 조회와 목록은 target_type이 예제에 쓰입니다.
- 응답 예시가 다섯 경로 모두 오류 형식(입력값을 확인해 주세요)으로만 실려 있어 성공 응답의 전체 구조는 본문 설명으로만 알 수 있습니다.
- 종료 경로가 표에 있으나 기간 중 중단이 불가능하다고 안내하므로, 종료가 성공하는 조건은 문서에 적혀 있지 않습니다.
- 기간 중 추가 차감이 없다는 설명과 별도로 알림 비용이 감지 때마다 붙는다는 설명이 있어, 감시 비용과 알림 비용을 분리해 계산해야 합니다.
- 부동산 고유번호가 이 문서에서는 19자리이고, 등기 검색 문서의 pin은 14자리입니다. 두 값의 변환 방법은 적혀 있지 않습니다.
- 감시 대상 수 한도와 매일 확인이 이뤄지는 시각은 문서에 적혀 있지 않습니다(next_check_at 필드로 다음 확인 시각을 알 수 있다고만 설명).

## 자주 묻는 질문

**Q. 등록하면 바로 변동 여부를 알 수 있나요?**
A. 등록 직후 1회 변동 검사를 수행해 최초 기록을 남깁니다. 이후 매일 이 기록과 비교해 변동을 확인합니다.

**Q. 상태 조회에도 요금이 드나요?**
A. 대상별 상태 조회, 변동 감지 대상 묶음 조회, 전체 목록은 모두 무료(0P)라고 문서가 설명합니다.

**Q. 중간에 환불받을 수 있나요?**
A. 결제한 기간 중에는 중단과 환불이 없습니다. 변동이 감지되어도 감시는 기간이 끝날 때까지 계속됩니다.

**Q. 기간이 끝나면 어떻게 하나요?**
A. status가 expired가 되며 다시 시작할 수 없습니다. 같은 대상으로 새로 등록하면 됩니다.

**Q. 같은 요청을 두 번 보내면 두 번 과금되나요?**
A. idempotency_key를 같은 값으로 다시 보내면 추가 과금 없이 기존 대상을 돌려준다고 합니다. 같은 키로 다른 내용을 보내면 409 오류가 납니다.

## 정리와 공식 문서

등기 변동 모니터링 API는 등록 한 번에 비용이 확정되고 중단할 수 없다는 점이 설계의 핵심입니다. 비용은 50 + 60 × 일수에 알림 비용을 따로 더하고, 변동 여부는 changed와 change_count로 읽으면 됩니다. 원문은 [등기 변동 모니터링 개발가이드](https://apick.app/dev_guide/iros_monitor)에서 확인하고, 서비스 소개는 [에이픽 바로가기](https://apick.app)에 있습니다. 가격과 조건은 2026-11-30 공개 문서 기준입니다.

![등기 변동 모니터링 API 진행 순서, 등록 기준검사 변동 알림 만료](images/g-iros-monitor-cost-routes-api/05.png)

*등록부터 만료까지의 진행 순서를 다섯 단계로 정리했습니다.*

#에이픽 #apick #등기변동모니터링API #등기신청사건 #변동감지비용 #법인등기 #idempotency #개발가이드
