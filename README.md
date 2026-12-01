# 에이픽(APICK) API 사용법·개발가이드·연동 가이드 모음

에이픽(https://apick.app)은 사업자 정보 조회, 신분증 진위확인, 계좌 예금주 조회, 간편인증 자료 조회, 구글 검색, 택배 배송조회, 파일 변환, AI(LLM·이미지·영상) 같은 기능을 하나의 API 키와 선불 포인트로 호출하는 REST API 플랫폼입니다. 이 저장소는 **에이픽 API 사용법과 개발가이드, 연동 방법(curl·Node.js·Python·MCP), 요금 구조**를 처음 접하는 개발자와 실무자가 바로 따라 할 수 있도록 공개 정보만 모아 정리한 문서 묶음입니다. 기준은 2026-11-30 공개 화면이며, 최신 사양과 가격은 apick.app 공식 페이지가 우선합니다.

![에이픽 API 첫 호출 요약](images/signup-01.png)

## 목차

| 문서 | 내용 |
|---|---|
| [docs/01-시작하기](docs/01-시작하기.md) | 가입, API 키 확인, 연결 확인, 첫 데이터 호출, 무료 테스트, 포인트 충전 |
| [docs/02-주요-기능](docs/02-주요-기능.md) | 상품 전체를 분류별로 정리한 표와 기능별 입력·출력·주의점 |
| [docs/03-API-개발가이드](docs/03-API-개발가이드.md) | 인증, 공통 요청·응답, 오류 코드, 재시도·멱등성, 요금 단위, 상품 색인 |
| [docs/03-1 ~ 03-12](docs/03-API-개발가이드.md#10-상품-색인) | 상품(엔드포인트) 290개 페이지별 요청 파라미터·응답 필드·샘플 JSON·오류·요금 조건 |
| [docs/04-연동-가이드](docs/04-연동-가이드.md) | curl·Node.js·Python 예제, 공식 Node.js SDK, MCP, 서브에이전트, 키 보관, 로컬 테스트 |
| [docs/05-요금과-결제](docs/05-요금과-결제.md) | 포인트 구조, 대표 단가, LLM 모델 단가, 충전·유효기간·환불 약관 요약 |
| [docs/06-자주-묻는-질문](docs/06-자주-묻는-질문.md) | 막히는 지점 위주 FAQ 29개 |
| [keywords.md](../keywords.md) | 핵심 검색 키워드 정리 |

## 빠른 시작

1. https://apick.app/join 에서 가입합니다(구글 계정 또는 이메일).
2. 마이페이지의 **시작하기** 탭에서 인증키를 확인하고 서버 환경변수에 저장합니다.
3. 아래 요청으로 연결을 확인합니다(무료, 포인트 차감 없음).

```bash
export APICK_API_KEY="YOUR_API_KEY"

printf '%s\r\n' '--apick-empty--' | curl --fail-with-body --request POST 'https://apick.app/rest/info' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header 'Content-Type: multipart/form-data; boundary=apick-empty' \
  --data-binary @-
```

4. 데이터를 받는 첫 호출은 사업자 정보 조회가 단순합니다(2026-11-30 공개 화면 기준 60P).

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/biz_detail' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'biz_no=1234567890'
```

`YOUR_API_KEY`와 `1234567890`은 자리표시자·가상 값입니다. 인증키는 브라우저·모바일 앱·공개 저장소에 넣지 말고 서버에서만 사용하세요.

## 기능 요약

| 분류 | 대표 기능 | 문서 |
|---|---|---|
| 사업자·기업 | 사업자 정보 조회, 통합 검색, 벤처·통신판매업, 기업 재무·공시 분석 | [03-3](docs/03-3-금융-사업자-기업-입찰-커머스.md) |
| 신분증·본인확인 | 주민등록증·운전면허증·여권·외국인등록증 진위확인, 실명확인, 개인정보 마스킹, OCR | [03-2](docs/03-2-진위확인-OCR-유효성검사.md) |
| 금융 | 계좌 예금주 조회, 1원 인증, 은행코드, 환율·금리·암호화폐 시세 | [03-3](docs/03-3-금융-사업자-기업-입찰-커머스.md) |
| 간편인증 자료 조회 | 국민연금·국세·지방세·운전면허·소득·민원서류 등 본인 자료(접수 후 폴링) | [03-8~03-12](docs/03-8-간편인증-자료조회-1.md) |
| 부동산·공간정보 | 실거래가, 건축물대장, 등기 검색·열람·발급, 주소 표준화·좌표 | [03-4](docs/03-4-부동산-정보조회-공간정보.md) |
| 웹·검색·SNS | 구글 검색(웹·이미지·뉴스·쇼핑·지도·순위), 택배 배송조회, 유튜브·인스타그램·X 공개 정보 | [03-5](docs/03-5-자동차-배송-도메인-사이트-구글-SNS.md) |
| AI | LLM 채팅(모델 30개), 요약·다듬기, 이미지·영상 생성, 음성 합성 | [03-6](docs/03-6-AI-LLM-이미지-영상-TTS.md) |
| 파일·문서 | PDF·DOCX·Excel 변환, 워터마크, 문서 작성·검토·서식 자동작성 | [03-7](docs/03-7-파일변환-추출-워터마크-문서.md) |

## 이런 경우에 쓰고, 이런 경우에는 맞지 않습니다

| 이런 경우에 맞습니다 | 이런 경우에는 맞지 않습니다 |
|---|---|
| 여러 조회 기능을 한 번의 가입과 하나의 포인트 지갑으로 쓰고 싶을 때 | 브라우저·앱에서 직접 호출해야 하는 구조(키 노출 위험) |
| 월 고정비 없이 쓴 만큼만 계산하는 종량제가 맞을 때 | 후불 정산·월 청구서가 필요할 때(이용요금은 충전 포인트 차감 방식) |
| 크롤링 유지보수 대신 정리된 JSON을 받고 싶을 때 | 대상 사이트의 약관·법적 검토를 API로 대신하고 싶을 때(어느 방식이든 운영자 책임) |
| AI 도구(MCP)에서 기능을 호출하게 하고 싶을 때 | 에이전트의 반복 호출을 코드로 엄격히 통제해야 할 때 |
| 간편인증으로 본인 동의를 받은 자료를 조회할 때 | 테스트 샌드박스가 꼭 필요할 때(간편인증 조회는 실제 승인·실제 과금) |

## API 개요

| 항목 | 내용 |
|---|---|
| 기본 주소 | `https://apick.app/rest/` |
| 인증 | `Authorization: Bearer 인증키`(권장), 기존 `CL_AUTH_KEY` 헤더도 지원 |
| 요청 | 본문이 있으면 `multipart/form-data`, 객체·배열은 `items[0][name]`처럼 분리 |
| 응답 | JSON 또는 파일. `data`(업무 결과)와 `api`(`success`, `cost`, `ms`, `pl_id`) |
| 판정 순서 | HTTP 상태 → `api.success` → `data` → `api.cost` |
| 과금 | 선불 포인트 건당 차감, 실패는 대부분 무과금, 실제 차감액은 `api.cost` |
| 테스트 | 주소 끝에 `/test`를 붙이면 차감 없는 고정 응답 |
| 명세 내보내기 | 각 상품 페이지에서 OpenAPI 3.0.3·Postman·Markdown 제공 |

![요청 항목과 응답 값 요약](images/bizinfo-03.png)

자세한 공통 규칙과 상품별 명세는 [03-API-개발가이드](docs/03-API-개발가이드.md)에 있습니다. 일반 사용자(회원)가 쓰는 기능은 REST 또는 MCP로 호출합니다. 웹훅·콜백 방식의 결과 전달은 간편인증 자료 조회형에서 제공하지 않고 폴링만 지원합니다.

## 연동 요약

| 방식 | 한 줄 요약 | 문서 |
|---|---|---|
| REST (curl·Node.js·Python) | `multipart/form-data`로 POST, 키는 서버 환경변수 | [04-연동-가이드](docs/04-연동-가이드.md) |
| 공식 Node.js SDK | `npm install apick-api`, 런타임 의존성 없음, 자동 재시도 없음 | [04-연동-가이드](docs/04-연동-가이드.md#5-공식-nodejs-sdk-apick-api) |
| MCP | `https://apick.app/mcp/all`, Claude Code·Desktop·Cursor·Windsurf·VS Code 설정 | [04-연동-가이드](docs/04-연동-가이드.md#6-mcp-연결ai-도구) |
| 서브에이전트 | 코딩 에이전트의 대량 읽기 위임, `apick-subagent` | [04-연동-가이드](docs/04-연동-가이드.md#7-서브에이전트apick-subagent) |

![연동 처리 흐름 예시](images/pricing-02.png)

## 자주 묻는 질문

**에이픽 API는 월 요금제인가요, 건당 과금인가요?**
포인트를 먼저 충전하고 호출한 만큼 차감하는 선불 종량제입니다. 상품마다 건당 단가가 공개돼 있고(예: 사업자 정보 조회 60P, 구글 키워드 검색 7P, 2026-11-30 공개 화면 값) 실제 차감액은 응답의 `api.cost`로 확인합니다.

**API 키는 어디서 확인하나요?**
로그인 후 마이페이지의 시작하기 탭에서 확인합니다. 서버 환경변수에만 저장하고 브라우저·앱에는 넣지 마세요.

**호출이 실패해도 포인트가 차감되나요?**
대부분의 상품은 정상 응답에만 차감하고 오류·시간 초과는 차감하지 않습니다. 접수형·간편인증형은 접수 단계에서 먼저 과금되는 경우가 있어 상품별 요금 조건을 확인해야 합니다.

**무료로 테스트할 수 있나요?**
호출 주소 끝에 `/test`를 붙이면 포인트 차감 없이 고정 응답을 받습니다. 가입 포인트로 OCR 3회, TTS 1회(300자 이하)를 체험할 수 있다고 안내합니다. 간편인증 자료 조회에는 샌드박스가 없습니다.

**요청 본문을 JSON으로 보내도 되나요?**
본문이 있는 요청은 `multipart/form-data`가 기본입니다. 기존 JSON 요청은 호환용으로만 유지됩니다.

**MCP로도 쓸 수 있나요?**
같은 인증키와 같은 요금으로 MCP 서버를 제공합니다. 공개 가이드는 2026-11-30 기준 도구 258개로 표기하며, 도구 목록 조회는 인증 없이 되고 실제 호출부터 키를 검사합니다.

**포인트 환불은 되나요?**
이용약관 기준으로 결제 후 7일 이내이고 한 번도 차감되지 않은 경우에 한해 환불(청약철회)이 가능하고, 포인트는 결제 시점부터 1년 유효합니다. 자세한 내용은 [05-요금과-결제](docs/05-요금과-결제.md)를 보세요.

더 많은 질문은 [docs/06-자주-묻는-질문](docs/06-자주-묻는-질문.md)에 있습니다.

## 관련 링크

- 에이픽: https://apick.app
- API 개발가이드: https://apick.app/dev_guide
- 전체 상품 목록: https://apick.app/all_products_list
- 요금 안내: https://apick.app/prepayment
- LLM 모델별 요금: https://apick.app/ai_llm_pricing
- MCP 연동 가이드: https://apick.app/dev_guide/mcp
- 이용약관: https://apick.app/terms · 개인정보 처리방침: https://apick.app/personal_policy
- npm: [`apick-api`](https://www.npmjs.com/package/apick-api) · [`apick-mcp`](https://www.npmjs.com/package/apick-mcp) · [`apick-subagent`](https://www.npmjs.com/package/apick-subagent)
- GitHub: https://github.com/lead788/apick-api · https://github.com/lead788/apick-mcp · https://github.com/lead788/apick-subagent

## 이 저장소를 읽을 때 주의할 점

- 모든 가격·한도·필드는 2026-11-30에 공개 화면에서 확인한 값입니다. 바뀔 수 있으니 호출 전 해당 상품 페이지에서 다시 확인하세요.
- 샘플 JSON의 값은 공개 문서에 실린 가상 예시입니다. 실제 개인정보가 아닙니다.
- 인증키 예시는 모두 `YOUR_API_KEY` 같은 자리표시자입니다.
- 이 문서는 법률·세무·투자 자문이 아닙니다. 개인정보 수집 근거, 제3자 제공 동의 같은 사항은 서비스 운영자가 직접 확인해야 합니다.

## 활용 글 모음

기능별 사용 순서와 연동 방법을 풀어 쓴 글 296편은 [posts 목록](posts/README.md)에서 볼 수 있습니다.

## 화면으로 보기

![에이픽 가입과 API 키 발급 순서](images/signup-02.png)

![신분증 진위확인 API 요청 항목 정리](images/idcheck-01.png)

![사업자 정보 조회 API 응답 값 정리](images/bizinfo-01.png)

![계좌 실명 확인 API 호출 흐름](images/settlement-01.png)

## 키워드

에이픽 API, 에이픽 개발가이드, 에이픽 API 사용법, 에이픽 API 키 발급, 에이픽 포인트 요금, 한국 API 플랫폼, REST API 연동 방법, multipart/form-data 요청, 사업자등록번호 조회 API, 휴폐업 조회 API, 신분증 진위확인 API, 계좌 예금주 조회 API, 1원 인증 API, 간편인증 자료 조회 API, 구글 검색 API 한국, 택배 배송조회 API, 등기부등본 API, OCR API, 에이픽 MCP, apick-api Node.js SDK, api.cost 정산, API 종량제 선불 포인트, 스크래핑 대신 조회 API.

#에이픽 #apick #에이픽API #REST API #사업자조회API #신분증진위확인 #간편인증 #MCP #개발가이드
