---
id: apick-20261130-g-linkedin-company-api
title: 링크드인 회사 조회 API, 규모·업종·임직원 수·최근 소식 30P #에이픽 #링크드인회사조회API #기업정보보강
labels: [링크드인 회사 조회 API, 링크드인 회사 정보 조회, 기업 정보 보강, 에이픽, 링크드인 임직원 수 조회, 기업 정보 보강 API, CRM 기업 정보 보강, B2B 영업 리드 정보, linkedin_company, apick]
status: ready
---
영업 대상 회사의 업종과 규모, 본사 위치를 하나씩 검색해 CRM에 붙여 넣다 보면 리드가 쌓이는 속도를 정리 속도가 따라가지 못합니다. 링크드인 회사 조회 API는 링크드인 회사 페이지 주소 하나로 회사명·소개·업종·규모·조직 형태·설립 연도·본사·지역·팔로워·임직원 수·전문 분야·최근 소식을 JSON으로 돌려주는 호출입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 개발가이드를 정리한 설명서로, 회사 주소 형식, 31개 응답 필드의 읽는 법, 30P 과금 기준과 이 API에만 있는 503 오류 처리를 설명합니다.

![링크드인 회사 조회 API 개발가이드, 기본 단가 30P](images/g-linkedin-company-api/01.png)

*개발가이드 위쪽에서 회사 페이지 주소로 회사 정보를 받는다는 소개와 POST 주소, 기본 단가 30P를 확인한 화면입니다.*

## 링크드인 회사 조회 API 호출 개요

개발가이드는 이 API를 "영업 대상 회사 정보 보강이나 회사 규모 비교에 쓰는" 기능으로 소개합니다. 전송 규칙은 문서의 "입력 조건·전송 규칙" 표에 정리돼 있습니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST `https://apick.app/rest/linkedin_company` |
| 인증 헤더 | `Authorization: Bearer` + 내 계정의 API 인증키 |
| 본문 형식 | multipart/form-data |
| 필수 파라미터 | `url` 1개 |
| 요금 | 기본 단가 30P, 성공한 조회 한 건당 |
| 응답 시간 | 보통 3~5초, 최대 15초. 요청 시간 제한 20초 이상 권장 |

## url 에 넣는 회사 주소

받는 주소는 회사 페이지 주소(`/company/아이디`)뿐입니다.

| 입력 | 처리 |
|---|---|
| `https://www.linkedin.com/company/microsoft` | 회사 단위로 조회 |
| `…/company/microsoft/about/` 처럼 하위 경로가 붙은 주소 | 회사 단위로 조회 |
| 쿼리스트링이 붙은 주소 | 회사 단위로 조회 |
| 사람 프로필(`/in/…`) | 입력 오류 → 링크드인 프로필 조회 사용 |
| 채용공고(`/jobs/view/…`) | 입력 오류 → 링크드인 채용공고 조회 사용 |

문서는 정보·채용 탭 주소처럼 뒤에 경로가 더 붙어 있어도 회사 단위로 조회한다고 설명합니다. 그래서 영업 담당자가 브라우저에서 복사한 주소를 정리 없이 그대로 보내도 됩니다. 채용공고는 [링크드인 채용공고 조회 개발가이드](https://apick.app/dev_guide/linkedin_job)에서 별도로 다룹니다.

![링크드인 회사 조회 API url 회사 주소 형식](images/g-linkedin-company-api/02.png)

*회사 주소와 하위 탭 주소는 받고 사람 프로필과 채용공고 주소는 받지 않는다는 점을 정리했습니다.*

## 응답 필드 31개 중 핵심

문서는 응답 필드를 31개로 세고, 표 아래에 "하위 필드 4개 더 보기"를 접어 두었습니다. 예시 응답에서 확인되는 필드는 다음과 같습니다.

| 필드 | 설명 |
|---|---|
| `company_id`, `name`, `url` | 회사 식별자(회사 페이지 URL의 값), 회사명, 회사 페이지 주소 |
| `about`, `description`, `slogan` | 소개글(등록된 그대로), 짧은 설명(최대 3,000자), 슬로건 |
| `website` | 공식 홈페이지 또는 프로필 링크 |
| `industries`, `specialties` | 산업, 전문 분야 |
| `company_size`, `employees_on_linkedin` | 규모 구간 문자열, 링크드인에 등록된 임직원 수(숫자) |
| `organization_type`, `founded` | 조직 형태(상장기업·비영리 등), 설립 연도 |
| `headquarters`, `locations` | 본사 위치, 사무소·지점 위치 목록 |
| `followers` | 팔로워 수 |
| `logo`, `image` | 로고, 대표 이미지 주소 |
| `funding` | 투자 유치 정보. 없으면 null |
| `updates[]` | 최근 소식 최대 10개(`title`, `link`, `date`, `text`) |
| `api.success`, `api.cost`, `api.ms`, `api.pl_id` | 처리 여부, 차감 포인트, 처리 시간, 차감 기록 ID |

값이 비었을 때의 규칙도 문서에 있습니다. 문자열 필드는 빈 문자열, 숫자 필드는 null, 목록 필드는 빈 배열입니다. `funding`처럼 하위 항목 구성이 회사마다 다를 수 있는 객체는 키가 있는지 확인한 뒤 읽으라고 안내합니다.

## 규모를 나타내는 두 필드의 차이

CRM에 규모 열을 만들 때 가장 헷갈리는 것이 `company_size`와 `employees_on_linkedin`입니다. 문서는 두 필드를 다음처럼 구분합니다.

| 필드 | 형태 | 용도 | 문서의 주의 |
|---|---|---|---|
| `company_size` | 문자열(예: `10,001+ employees`, `11-50 employees`) | 규모 구간 분류 | 정확한 직원 수가 아닌 구간 값 |
| `employees_on_linkedin` | 숫자(null 허용) | 숫자 비교·정렬 | 링크드인에 등록된 임직원 수이며 실제 재직자 수와 다를 수 있음 |

그래서 구간 필터에는 `company_size`를, 정렬에는 `employees_on_linkedin`을 쓰되 둘 다 실제 인원수의 확정치가 아니라는 점을 보고서에 밝혀 두는 것이 안전합니다.

## 호출 예시

문서의 최소 요청은 다음과 같습니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/linkedin_company' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'url=https://www.linkedin.com/company/microsoft'
```

하위 탭 주소도 같은 방식으로 보냅니다.

```bash
  --form-string 'url=https://www.linkedin.com/company/microsoft/about/'
```

다음은 응답 시간과 503 재시도를 고려해 이 글을 위해 구성한 Node.js(18 이상) 예시입니다. 문서의 Node.js 탭 원문이 아니므로 적용 전에 개발가이드와 대조해 주세요.

```javascript
const form = new FormData();
form.append('url', 'https://www.linkedin.com/company/microsoft');

const res = await fetch('https://apick.app/rest/linkedin_company', {
  method: 'POST',
  headers: { Authorization: `Bearer ${process.env.APICK_API_KEY}` },
  body: form,
  signal: AbortSignal.timeout(20000),   // 문서 권장 20초 이상
});
const body = await res.json();

if (res.status === 200 && !body.data.error) {
  const c = body.data;
  console.log(c.name, c.company_size, c.employees_on_linkedin, c.headquarters);
  console.log('차감 포인트:', body.api.cost);
} else if (res.status === 503) {
  console.warn('요청 몰림: 수십 초 뒤 다시 시도');   // 짧은 간격 반복 호출은 피함
} else {
  console.error(res.status, body.data.error);
}
```

![링크드인 회사 정보 조회 API 이용 전 확인과 과금 안내](images/g-linkedin-company-api/03.png)

*스크롤 화면에서 이용 전 확인 문구(성공한 조회 건당 30P, 실패 호출 무과금)와 요청 영역을 확인한 화면입니다.*

## 과금 기준: 다시 조회해도, 연결을 끊어도

성공한 조회는 한 건당 30P이고 실제 차감액은 `api.cost`로 확인합니다. 문서가 이용 전 확인으로 따로 적은 과금 규칙은 세 가지입니다.

- 입력 오류·회사 없음·시간 초과 같은 실패 호출은 `data.error`로 안내 문구가 오며 요금 차감이 없습니다(`api.cost` 0).
- 짧은 간격으로 다시 조회하면 직전 결과와 같은 값이 올 수 있으며, 다시 조회한 요청도 성공하면 다시 과금됩니다.
- 응답을 받기 전에 연결을 끊어도 조회가 끝나면 과금됩니다. 제한 시간 20초 이상 권장과 연결을 끊어도 과금된다는 두 안내를 함께 보면, 제한 시간을 짧게 잡아 중간에 끊을 경우 결과는 받지 못하고 비용만 나갈 수 있습니다.

![링크드인 회사 조회 API 임직원 수 company_size 비교](images/g-linkedin-company-api/04.png)

*company_size와 employees_on_linkedin의 형태와 용도, 주의점을 비교한 표입니다.*

## 실패 응답 표

| 상황 | HTTP | 문서의 해결 안내 |
|---|---|---|
| 입력 오류 | 400 | `url`이 없거나 링크드인 주소가 아니거나 `/company/아이디` 형식이 아님. 사람 프로필·채용공고 주소를 넣지 않았는지 확인 |
| 회사 없음 | 404 | 없는 회사 페이지이거나 공개되지 않은 페이지. 주소 확인 |
| 시간 초과 | 408 | 잠시 후 같은 요청 재전송 |
| 요청 몰림 | 503 | 일시적으로 요청이 많아 정보를 가져오지 못함. 수십 초 뒤 재전송 |
| 일시적 조회 실패 | 424 | 잠시 후 재요청 |

503은 이 문서에서 확인되는 오류 코드입니다. 일시적으로 요청이 몰렸을 때 오며 짧은 간격의 반복 호출을 쉬라고 안내하므로, 대량 처리 배치에는 호출 간격과 재시도 횟수의 상한을 두는 것이 좋습니다. 잘못된 키·허용되지 않은 IP(HTTP 401)와 포인트 부족(HTTP 200, `result.error`)은 모든 에이픽 API 공통이며 과금되지 않습니다.

## 활용 장면 (기획 예시)

아래는 문서의 값으로 계산한 기획 예시이며 실제 이용 사례가 아닙니다. 영업팀이 CRM에 쌓인 리드 200개 회사의 업종과 규모를 채운다고 가정합니다. 회사당 1회 호출이 모두 성공하면 30P × 200건 = 6,000P입니다. 같은 회사를 반복 조회하면 매번 과금되므로 `company_id`를 키로 결과를 저장해 두고 갱신 주기를 정하는 편이 비용을 통제하기 쉽습니다. `updates[]`의 최근 소식은 영업 접촉 시점을 가늠하는 참고 자료로, `industries`·`company_size`는 타깃 분류 열로, `headquarters`는 담당 지역 배정 기준으로 쓰는 식의 구성이 가능합니다.

## 회사 정보를 쓸 때 확인할 점

이 API는 공개 회사 페이지에 표시된 정보만 제공한다고 문서에 적혀 있습니다. 응답은 회사 단위 정보이며 개인 프로필은 별도의 링크드인 프로필 조회가 담당합니다. 다만 회사 정보를 바탕으로 영업 연락을 할 때는 연락처 확보 경로와 수신 동의, 수신거부 안내 같은 별도 법령 요건이 따를 수 있습니다. 링크드인 이용약관과 개인정보·정보통신망 관련 법령은 이 문서에 정리돼 있지 않으므로 서비스 기획 단계에서 직접 확인하고, 해석이나 법률 판단은 전문가와 상의하세요. 인증키는 공개 저장소나 웹페이지가 아닌 서버 환경변수에만 보관하라는 것이 문서의 안내입니다.

![링크드인 회사 조회 API 과금과 503 재시도 점검 목록](images/g-linkedin-company-api/05.png)

*재조회 과금, 연결 끊김, 503 재시도를 포함한 다섯 가지 점검 항목입니다.*

## 자주 묻는 질문

**회사 주소 대신 회사명으로 조회할 수 있나요?**
문서에는 회사명 파라미터가 없습니다. 입력은 `url` 하나이고 `/company/아이디` 형식의 회사 페이지 주소만 받습니다.

**임직원 수는 정확한가요?**
`employees_on_linkedin`은 링크드인에 등록된 임직원 수이며 실제 재직자 수와 다를 수 있다고 문서가 밝힙니다. `company_size`는 구간 값입니다.

**투자 정보는 항상 오나요?**
`funding`은 투자 정보가 없으면 null입니다. 하위 항목 구성은 회사마다 다를 수 있으니 키가 있는지 확인한 뒤 읽으세요.

**최근 소식은 몇 개까지 오나요?**
`updates[]`는 최대 10개이며 각 항목에 `title`, `link`, `date`, `text`가 들어 있습니다.

## 정리와 공식 문서 링크

링크드인 회사 조회 API는 회사 페이지 주소 하나로 업종·규모·본사·최근 소식을 30P에 받는 호출이며, 규모 필드 두 가지의 차이와 재조회 과금, 503 처리를 알아 두면 CRM 보강 작업의 비용을 관리하기 쉽습니다. 최신 명세는 [링크드인 회사 조회 개발가이드](https://apick.app/dev_guide/linkedin_company)에서, 인증키 발급은 [시작하기 가이드](https://apick.app/dev_guide/start)에서 확인하세요. 서비스 소개는 [에이픽 바로가기](https://apick.app)에 있습니다. 가격과 필드는 2026-11-30 공개 문서 기준입니다.

#에이픽 #apick #링크드인회사조회API #링크드인회사정보 #기업정보보강 #CRM정보보강 #linkedin_company #B2B영업리드
