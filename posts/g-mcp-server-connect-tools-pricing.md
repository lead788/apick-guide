---
id: apick-20261130-g-mcp-server-connect-tools-pricing
title: MCP 서버 연동 가이드, 에이픽 258개 Tool을 AI 도구에 연결 #에이픽 #MCP서버연동 #MCP설정
labels: [MCP 서버 연동, MCP 서버 연결 방법, AI 에이전트 API, 에이픽, 에이픽 MCP, Claude Code MCP 설정, Cursor MCP 설정, MCP Streamable HTTP, AI 에이전트 API 연동, tools/list]
status: ready
---
MCP 서버 연동을 처음 하는 개발자나 운영 담당자는 "서버 주소는 무엇이고, 인증키는 어디에 넣고, 어떤 기능을 AI가 부를 수 있는가"부터 막힙니다. 에이픽 개발가이드의 MCP 연동 문서는 AI 도구에 서버 주소와 인증키만 등록하면 258개 기능을 대화 중에 호출할 수 있다고 안내합니다. 이 글은 그 문서를 서버 구성, 인증, 클라이언트별 설정, 대기 시간, 요금 순서로 정리합니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리한 설명서입니다. 직접 연동해 본 후기가 아니며, 문서에 없는 동작은 "문서에 적혀 있지 않다"고 밝혔습니다. 원문은 [에이픽 MCP 연동 가이드](https://apick.app/dev_guide/mcp)에서 볼 수 있습니다.

![MCP 서버 연동 가이드 문서 첫 화면](images/g-mcp-server-connect-tools-pricing/01.png)

*개발가이드 첫 화면에서 MCP 연동 개요와 제공 기능 수를 확인할 수 있어요.*

## MCP 서버 연동이 직접 연동과 다른 점

문서는 기능마다 직접 연동하는 방식과 에이픽 MCP를 아래처럼 비교합니다.

| 구분 | 기능마다 직접 연동 | 에이픽 MCP |
|---|---|---|
| 시작까지 | 문서 읽고 코드 작성·시험·배포 | 주소와 키 등록, 몇 분 |
| 기능 추가 | 기능마다 다시 개발 | AI가 목록을 다시 읽어 자동 발견 |
| 여러 기능 조합 | 호출 순서·데이터 변환 코드 작성 | 말로 요청하면 AI가 조합 |
| 계정·결제 | 업체마다 가입·계약·충전 | 인증키 하나, 포인트 지갑 하나 |
| 실패한 호출 | 업체마다 과금 기준이 다름 | 과금 없음 |

같은 문서에서 "REST API와 뭐가 다른가요?"라는 질문에는 같은 기능·같은 요금이라고 답합니다. 직접 연동 개발에는 REST를, AI 도구에서 바로 쓰려면 MCP를 고르면 됩니다.

## 서버는 기능군 8개와 통합 1개

문서의 본문은 "기능군별 서버 8개와 전체 통합 서버 1개"를 제공한다고 적습니다. 상단 요약 숫자 영역에도 "9개, 기능군별 서버 + 통합 서버"로 표시됩니다. 필요한 기능군만 연결하면 AI의 도구 선택이 더 정확해지고, 전부 필요하면 통합 서버 하나로 충분하다는 설명입니다.

| 서버 | 주소 | Tool 수 | 문서의 설명 |
|---|---|---|---|
| 전체 통합 | https://apick.app/mcp/all | 258 | 모든 Tool |
| Finance | https://apick.app/mcp/finance | 7 | 계좌 실명조회·1원 인증 등 금융 확인 |
| Identity | https://apick.app/mcp/identity | 16 | 신분증 진위확인·실명확인·마스킹 |
| OCR | https://apick.app/mcp/ocr | 8 | 이미지 텍스트 추출·신분증 OCR |
| Business | https://apick.app/mcp/business | 110 | 사업자·기업정보·택배·간편인증 기반 조회 |
| Web | https://apick.app/mcp/web | 35 | 도메인·IP 조회, 웹페이지 조회, 검색 |
| Convert | https://apick.app/mcp/convert | 57 | 문서·음성·이미지 파일 변환과 워터마크 |
| Vision | https://apick.app/mcp/vision | 8 | 이미지·영상 분석과 물체 인식 |
| AI | https://apick.app/mcp/ai | 17 | LLM 챗·텍스트 도구·이미지 생성·영상 생성 |

기능군별 Tool 수를 더하면 7+16+8+110+35+57+8+17=258이어서 통합 서버의 258개와 맞습니다. 에이픽 MCP 서버는 공식 MCP Registry에 app.apick/* 이름으로 등록되어 있다고도 적혀 있습니다.

![MCP 서버 연동 핵심 숫자 258개 Tool과 서버 구성](images/g-mcp-server-connect-tools-pricing/02.png)

*문서의 Tool 수와 서버 구성, 무료 포인트, 실패 시 과금 규칙을 네 칸으로 줄였어요.*

## 인증은 헤더 하나, 무인증은 목록 조회까지

REST API와 같은 인증키 하나를 쓰며 별도 토큰 발급 절차가 없습니다. AI 도구의 서버 설정에 아래 헤더 중 하나를 넣으면 매 호출에 자동으로 붙습니다.

| 헤더 | 형식 | 비고 |
|---|---|---|
| Authorization | Bearer 인증키 | 권장. 대부분의 MCP 클라이언트가 기본 지원 |
| X-API-Key | 인증키 | Bearer 형식을 받지 않는 도구용 |

무인증으로 되는 범위는 서버 연결과 Tool 목록·설명 조회(tools/list)까지입니다. Tool 실행(tools/call)부터 인증키가 필요합니다. 키가 없거나 틀리면 실행 결과로 안내 메시지가 돌아오고, AI가 그 메시지를 읽어 사용자에게 키 설정을 안내한다고 합니다. 마이페이지의 허용 IP가 공란이면 제한이 없고, 제한하려면 공인 IPv4를 한 줄에 하나씩 적으며 단일 IP와 CIDR을 지원합니다. 저장하면 바로 반영됩니다. 인증키는 비밀번호와 같으니 공개 저장소·화면 공유·대화 로그에 노출하지 말고, 노출이 의심되면 마이페이지에서 재발급하라고 문서가 권합니다. 재발급하면 기존 키는 바로 무효가 됩니다.

## 클라이언트별 연결 설정 비교

문서는 다섯 가지 설정 예를 보여 줍니다. 모두 같은 주소 https://apick.app/mcp/all 을 쓰고, 달라지는 것은 파일 위치와 키 이름입니다.

| 클라이언트 | 설정 위치 | 주소 키 | 최상위 키 |
|---|---|---|---|
| Claude Code (CLI) | 명령어로 등록 | --transport http | 해당 없음 |
| Claude Desktop | claude_desktop_config.json | url (type: http) | mcpServers |
| Cursor | ~/.cursor/mcp.json | url | mcpServers |
| Windsurf | ~/.codeium/windsurf/mcp_config.json | serverUrl | mcpServers |
| VS Code | .vscode/mcp.json | url (type: http) | servers |

아래는 문서의 설정을 옮긴 예시입니다. 키 자리에는 YOUR_API_KEY를 적었습니다.

```bash
claude mcp add --transport http apick https://apick.app/mcp/all \
  --header "Authorization: Bearer YOUR_API_KEY"
```

```json
{
  "mcpServers": {
    "apick": {
      "url": "https://apick.app/mcp/all",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

특정 기능군만 쓰려면 URL의 /mcp/all을 /mcp/business 같은 그룹 주소로 바꾸면 된다고 합니다. 설정 파일에는 키가 평문으로 들어가므로 파일을 저장소에 올리지 않도록 주의하세요.

![MCP 서버 연동 클라이언트별 설정 키 비교](images/g-mcp-server-connect-tools-pricing/03.png)

*Claude Desktop, Cursor, Windsurf, VS Code가 쓰는 키 이름을 비교했어요.*

## 연결 확인은 tools/list 한 번으로

문서의 기술 상세는 전송 방식을 Streamable HTTP로 설명합니다. 서버당 단일 엔드포인트에 HTTPS POST로 JSON-RPC 2.0 메시지를 보내며, 별도 세션이나 핸드셰이크 없이 요청 단위로 동작합니다(stateless). 프로토콜 버전은 MCP 2026-07-28이 기본이고 이전 규격(2025-06-18 등) 클라이언트도 자동 호환됩니다.

연결 확인용으로 문서가 제시한 호출은 두 가지입니다. 첫째는 인증 없이 Tool 목록을 받는 호출입니다.

```bash
curl -X POST "https://apick.app/mcp/business" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

둘째는 택배 배송조회 Tool을 실행하는 호출입니다. 문서의 파라미터(carrier, trackingNumber)로 만든 예시이며 에이픽이 제공한 코드가 아닙니다.

```bash
curl -X POST "https://apick.app/mcp/business" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"parcel_tracking","arguments":{"carrier":"cj","trackingNumber":"123456789012"}}}'
```

성공하면 구조화된 JSON 데이터와 함께 응답 메타데이터(차감 포인트·처리 시간·결제 로그 ID)가 담깁니다. 결과는 텍스트(JSON)와 구조화 데이터(structuredContent)를 함께 돌려주고, 이미지는 이미지 콘텐츠로, 파일은 base64로 반환합니다. 업무 오류는 Tool 결과의 isError 플래그로 전달되어 AI가 원인을 읽고 대처하며, 실패한 호출은 요금이 차감되지 않는다고 적혀 있습니다. 한 가지 주의점이 있습니다. 문서의 FAQ는 tools/list가 성공해도 키나 허용 IP 검증은 끝난 것이 아니라고 말합니다. 목록 조회는 인증 없이 되기 때문입니다.

## 도구 대기 시간을 먼저 늘려 두세요

대부분의 Tool은 2분 안에 끝나지만 음성 받아쓰기, 긴 대화, 그림 생성, 등기 발급처럼 몇 분이 걸리는 Tool도 있습니다. AI 도구의 MCP 대기 시간이 짧으면 결과가 오기 전에 호출이 끊깁니다.

| 상황 | 문서의 권장 대기 시간 |
|---|---|
| 일반 Tool | 최소 120초 |
| 오래 걸리는 Tool 사용 | 11분(660초) 이상 |
| Claude Code | 서버 설정에 "timeout": 660000(밀리초) 또는 환경 변수 MCP_TOOL_TIMEOUT=660000 |

다른 도구는 각 도구의 MCP 설정 안내를 확인하라고만 적혀 있어, 도구별 설정 이름은 이 문서에 없습니다. FAQ에는 호출이 1분쯤에서 끊길 때의 대처가 있습니다. 응답이 오기 전에 같은 요청을 거듭 보내지 말고, 대기 시간을 늘린 다음 한 번만 다시 보내라는 내용입니다. 같은 요청을 겹쳐 보내면 오래 걸리는 작업이 중복될 수 있다는 점을 생각하면 합리적인 안내입니다.

## 요금과 대표 Tool 단가

MCP 호출 요금은 REST API와 같고, 같은 포인트 지갑에서 쓴 만큼만 차감됩니다. 월 구독료는 없고 상품별 호출당 기본요금은 각 개발가이드를 보라고 합니다. 회원가입하면 무료 1,000포인트가 지급된다고 적혀 있습니다. Tool 표에서 몇 가지를 골라 보면 아래와 같습니다.

| Tool | 기능 | 이용 요금(P) |
|---|---|---|
| nslookup | 도메인으로 IP 조회 | 1 |
| search_juso | 도로명주소 조회 | 2 |
| pdf_merge | PDF 파일 합치기 | 2 |
| holiday_info | 공휴일 조회 | 3 |
| llm_chat | LLM 채팅 | 5 |
| parcel_tracking | 택배 배송조회 | 10 |
| ocr | 이미지 텍스트 추출 | 12 |
| linkedin_job | 링크드인 채용공고 조회 | 30 |
| biz_detail | 사업자 정보 조회 | 60 |
| text_summary | 텍스트 요약 AI | 100 |

llm_models(LLM 모델 카탈로그)나 tts_quote(TTS 예상 요금)처럼 무료로 표시된 Tool도 있습니다. 다만 llm_chat 같은 LLM 계열은 개별 개발가이드에서 토큰 사용량 기준으로 정산한다고 설명하므로, 표의 5P는 최소 기본요금으로 읽어야 합니다. 같은 사이트의 LLM 채팅 문서에는 무료 포인트로 쓸 수 없고 최소 1회 결제 후 충전 포인트로 이용한다는 문구도 있습니다. MCP 문서의 "가입하면 무료 1,000포인트"와 함께 놓고 보면 Tool마다 조건이 다를 수 있으니, 쓰려는 Tool의 개발가이드를 먼저 확인하세요.

## 파일을 받는 Tool은 https 주소로

OCR이나 파일 변환처럼 파일을 받는 Tool은 image_url, file_url 형태의 파라미터로 파일의 https 주소를 받습니다. 로그인 없이 누구나 열 수 있는 주소여야 하며, AI에게 그 주소를 알려 주면 됩니다. Tool별 허용 형식과 최대 크기는 각 Tool의 파라미터 설명에 표시됩니다. 결과가 파일이면 8MB까지 응답에 직접 담아 반환합니다. 문서에는 업로드 경로 설명이 따로 없으니, 비공개 파일은 먼저 공개 주소를 만들어야 하는지 이용 전에 확인이 필요합니다.

![에이픽 MCP 서버 연동 요청 연동 화면](images/g-mcp-server-connect-tools-pricing/04.png)

*스크롤한 아래쪽 화면에서 서버별 Tool 표와 연동 설명이 이어져요.*

## 활용 장면 (기획 예시)

아래는 문서의 요청 예시를 바탕으로 한 기획 예시입니다. 실제 성과를 말하는 것이 아닙니다.

- 영업·구매 담당: "거래처 사업자번호 목록, 휴폐업 걸러서 엑셀로 줘"처럼 말하면 biz_detail에 이어 json_to_excel을 부르는 흐름을 문서가 예로 듭니다.
- 쇼핑몰 CS: 문의 들어온 송장들의 위치를 parcel_tracking_auto로 정리합니다.
- 문서 업무: 계약서 PDF 세 개를 pdf_merge로 합친 뒤 draw_watermark_pdf로 워터마크를 넣습니다.
- 개발자: 기능군 서버 하나(예: /mcp/web)만 등록해 AI가 고를 Tool 수를 35개로 줄입니다.

개인정보가 포함되는 간편인증 조회 Tool(req_·get_ 쌍)이나 신분증 Tool은 본인 또는 위임받은 이용자의 동의를 전제로 써야 합니다. 이용 조건과 보관·마스킹 안내는 각 개발가이드를 확인하고, 관련 법령도 함께 확인하세요.

## 문서에서 확인되지 않은 부분

- 서버 수는 본문에 "8개 + 통합 1개", 요약 숫자 영역에 "9개"로 나오지만 둘은 같은 구성(8+1)으로 읽힙니다.
- 동시 호출 수 한도, 분당 호출 한도는 문서에 적혀 있지 않습니다.
- 클라이언트별 대기 시간 설정 이름은 Claude Code만 적혀 있습니다.
- Tool별 허용 파일 형식·최대 크기는 이 문서가 아니라 각 Tool 설명에 있습니다.

![MCP 서버 연동 점검표](images/g-mcp-server-connect-tools-pricing/05.png)

*주소, 인증 헤더, 연결 확인, 대기 시간, 키 보관을 한 번에 점검해 보세요.*

## 자주 묻는 질문

**Q. "유효하지 않은 API키" 오류가 나면?**
A. 마이페이지의 인증키를 다시 확인하고, Authorization 값이 "Bearer " 접두사 뒤에 키가 오는 형식인지 봅니다. 허용 IP를 설정했다면 호출 IP가 목록에 있어야 합니다.

**Q. "허용되지 않은 IP주소" 오류는?**
A. 허용 IP를 공란으로 저장하면 제한이 풀립니다. 제한을 유지하려면 MCP 요청이 에이픽에 도착할 때의 공인 IPv4 또는 CIDR을 등록하세요. 별도 동기화 대기시간은 없다고 합니다.

**Q. "포인트가 부족합니다"가 나오면?**
A. 충전 페이지에서 포인트를 충전하라고 안내합니다.

**Q. 어떤 AI 도구를 지원하나요?**
A. MCP Streamable HTTP를 지원하는 모든 클라이언트라고 적혀 있습니다. 문서에 직접 설정 예가 있는 곳은 Claude Code, Claude Desktop, Cursor, Windsurf, VS Code입니다.

**Q. 요금은 2026-11-30 기준으로 어떻게 확인하나요?**
A. Tool 표의 이용 요금(P)과 각 개발가이드를 확인합니다. 실제 차감 포인트는 응답 메타데이터에 담깁니다.

## 마무리

MCP 서버 연동의 핵심은 서버 주소 선택(/mcp/all 또는 기능군), 인증 헤더 한 줄, 대기 시간 늘리기 세 가지입니다. 설정이 끝나면 tools/list로 연결을 보고, 키 검증은 실제 Tool 한 번 실행으로 확인하세요. 원문과 최신 Tool 표는 [에이픽 MCP 연동 가이드](https://apick.app/dev_guide/mcp)에서 확인할 수 있습니다.

#에이픽 #apick #MCP서버연동 #MCP설정 #ClaudeCode #Cursor #AI에이전트 #개발가이드 #StreamableHTTP
