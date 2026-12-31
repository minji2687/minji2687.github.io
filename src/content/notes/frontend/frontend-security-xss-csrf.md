---
title: "프론트엔드 보안 — XSS·CSRF"
description: "XSS와 CSRF가 각각 무엇을 노리는지, React가 막아 주는 것과 못 막는 것, SameSite 쿠키와 CSRF 토큰, 토큰 저장 위치(localStorage vs HttpOnly 쿠키)까지 프론트엔드 입장에서 정리한다."
date: "2026-12-03"
tags: ["Security", "XSS", "CSRF", "CSP", "Cookie"]
draft: true
---

> 초안. 프론트엔드 개발자가 알아야 할 보안 위협을 "누가 무엇을 막나" 기준으로 다시 정리한 노트.

## 1. 한눈에 보기

| 위협 | 공격자가 노리는 것 | 브라우저 기본 방어 | 프론트가 할 일 | 서버·인프라가 할 일 |
| --- | --- | --- | --- | --- |
| **XSS** | 내 페이지에서 **공격자 코드 실행** | 없음 (내 출처의 코드로 취급) | 사용자 입력을 HTML로 넣지 않기, sanitize | CSP 헤더, HttpOnly 쿠키 |
| **CSRF** | 공격자 페이지에서 **내 권한으로 요청** | SameSite 쿠키 (Chrome 기본 `Lax`) | 상태 변경은 GET으로 만들지 않기, 토큰·커스텀 헤더 첨부 | CSRF 토큰 검증, `Origin` 검사 |

두 공격의 차이를 한 줄로 줄이면:

- **XSS**: 공격자 코드가 **내 사이트 안에서** 돈다. 내 사이트가 할 수 있는 건 전부 할 수 있다.
- **CSRF**: 공격자 코드는 **자기 사이트에서** 돈다. 브라우저가 쿠키를 자동으로 붙여 주는 점을 이용해 요청만 대신 보낸다. 응답은 읽지 못한다.

## 2. XSS — 내 페이지에서 남의 코드가 실행된다

> 댓글 칸에 글 대신 **코드**를 써넣었는데, 사이트가 그걸 글자가 아니라 코드로 취급해서, 그 댓글을 본 **다른 사람의 브라우저**에서 실행되는 것.

- **이름**: Cross-Site Scripting. 줄이면 CSS인데 스타일시트와 겹쳐서 C를 X로 바꿨다.
- **당하는 쪽**: 서버가 아니라 그 페이지를 여는 **사용자**다. 서버는 스크립트를 실어 나를 뿐이다.
- **실제 공격은 조용하다**: 실습에서 띄우는 `alert`은 "실행된다"는 증명일 뿐이다. 진짜 공격자는 그 자리에 "이 토큰을 내 서버로 보내라"를 적는다. 화면에는 아무 일도 없어 보인다.
- **지금도 흔하다**: MITRE의 2024년 "가장 위험한 소프트웨어 약점" 목록 1위.

{% flow title="XSS 흐름" caption="스크립트가 내 출처에서 실행되기 때문에 브라우저는 정상 코드와 구분하지 못한다." %}
{% box title="공격자" desc="댓글·URL·localStorage에 스크립트 삽입" tone="amber" /%}
{% box title="내 페이지" desc="입력을 HTML로 그대로 렌더링" arrow="저장 / 반사 / DOM" /%}
{% box title="피해자 브라우저" desc="토큰 탈취, 대신 요청, 화면 변조" tone="amber" arrow="실행" /%}
{% /flow %}

### 핵심 — 문자열은 죄가 없다

`<script>…</script>`라는 문자열은 저장돼도, 전송돼도, 화면에 글자로 찍혀도 아무 일도 일어나지 않는다. 위험한 순간은 그 문자열이 **HTML이나 코드로 해석될 때** 하나뿐이다.

| 출력 방식 | 결과 |
| --- | --- |
| 글자로 출력 — `{comment}` | 안전. 태그가 글자 그대로 보인다 |
| HTML로 출력 — `dangerouslySetInnerHTML`, `innerHTML` | 위험. 태그가 진짜 태그가 된다 |

그래서 XSS는 입력이 아니라 **출력하는 쪽**에서 막는다.

- 서버 입력 검증만으로는 못 막는다. `<script>`가 들어간 글도 정상적인 글일 수 있고(개발 블로그), 서버는 그 값이 나중에 어디에 어떻게 출력될지 모른다.
- 프론트 화면에서 입력을 막는 것도 소용없다. 공격자는 화면을 쓰지 않고 API를 직접 호출한다. hidden 필드, 헤더, 쿠키도 전부 바꿔서 보낼 수 있다.

### 세 가지 유형

실행되는 곳은 셋 다 피해자의 브라우저다. 다른 건 **스크립트가 어디에 들어 있다가 나오느냐**다.

| 유형 | 스크립트가 있는 곳 | 예 | 당하는 사람 |
| --- | --- | --- | --- |
| DOM 기반 | **브라우저** | 페이지의 JS가 주소의 `#` 뒷부분을 `innerHTML`에 넣는다. 서버는 이 값을 보지도 못한다 | 조작된 링크를 누른 사람 |
| 반사형 (Reflected) | **웹 서버의 응답** | 서버가 `?q=` 값을 응답 HTML에 그대로 넣는다. 저장은 안 한다 | 조작된 링크를 누른 사람 |
| 저장형 (Stored) | **DB** | 스크립트가 든 댓글·게시글이 저장돼 있다 | 그 글을 여는 모든 사람 |

### 피해자는 열기만 한다

피해자는 스크립트를 입력한 적이 없다. 공격자가 미리 넣어 둔 것을 **열었을 뿐**이다.

- **조작된 링크**는 공격자의 사이트가 아니라 **진짜 사이트 주소**다. 검색어는 주소의 일부라서, `https://shop.example/search?q=고양이`에서 "고양이" 자리만 스크립트로 바꿔 쓰면 된다. 사이트를 건드릴 필요가 없다.
- 링크를 열면 브라우저가 그 값을 서버로 보내고, 서버가 응답에 그대로 넣으면 진짜 사이트 안에서 실행된다.
- 반사형은 서버가 **받은 값을 화면에 다시 보여 주는 곳**에서 생긴다. 검색 결과("'고양이' 검색 결과"), 오류 문구, 실패한 폼을 다시 채워 주는 화면, hidden 필드에 상태를 다시 넣는 경우 등이다.
- 모르는 링크를 안 누르면 반사형·DOM 기반은 피할 수 있다. 하지만 저장형은 평소 쓰던 사이트의 평범한 글에 들어 있어서 조심해도 못 피한다. 그래서 XSS는 사용자가 아니라 **사이트를 만든 쪽이 막아야 하는 문제**다.
- 주소에 스크립트가 붙는 것 자체는 못 막는다. 그 값을 **글자로만 출력하면** 실행되지 않는다. 세 유형 모두 방어는 이것 하나다.

### 요즘 방식(React + JSON API)에서는

예전(PHP)에는 서버가 HTML을 만들었다. 지금은 서버가 JSON만 주고 프론트가 화면을 만든다. 문자열이 HTML로 바뀌는 지점이 프론트로 넘어왔으니 **XSS의 책임도 프론트로 넘어왔다.**

- 반사형은 거의 사라진다. 링크를 열면 프론트가 주소에서 값을 읽어 API를 호출하고, 서버는 JSON으로 답한다. 서버가 그 값을 HTML에 넣는 단계가 없다.
- Next.js처럼 서버에서 렌더링해도 React가 값을 글자로 출력하니 `{q}`로 쓰는 한 안전하다.
- 반사형이 남아 있는 곳은 PHP·JSP처럼 문자열을 이어 붙여 HTML을 만드는 예전 방식의 사이트, 그리고 템플릿의 "그대로 출력" 문법(EJS `<%- %>`, Thymeleaf `th:utext`)을 쓴 곳이다.
- 저장형·DOM 기반은 남는다. 스크립트가 JSON에 글자로 실려 오고, 프론트가 그걸 어떻게 넣느냐에 달려 있다.

React는 JSX 안의 값을 **기본으로 글자로 출력**한다. 그래서 위험한 곳은 그 기본을 벗어나는 몇 군데로 좁혀진다.

| 살펴볼 곳 | 예 | 대응 |
| --- | --- | --- |
| HTML로 넣는 곳 | 에디터 본문, 마크다운 결과, 검색어 하이라이트 | sanitize |
| 주소로 넣는 곳 | `<a href={url}>`, `?redirect=`로 이동 | `http:`·`https:`만 허용 |
| React를 거치지 않는 곳 | `ref.current.innerHTML`, 차트·툴팁 라이브러리의 HTML 옵션 | 글자로 넣는 API 사용 |
| 문자열을 코드로 실행 | `eval`, `new Function`, `setTimeout(문자열)` | 쓰지 않는다 |
| 남의 코드 | 분석·광고 스크립트, npm 패키지 | 필요한 것만, CSP로 제한 |

코드에서 `dangerouslySetInnerHTML`, `innerHTML`, 변수가 들어가는 `href={`를 검색해서, 그 값이 사용자나 서버에서 오는지 확인하면 된다.

### 가장 흔한 자리 — 에디터 본문

서식(굵게, 색, 링크)을 그대로 보여 주려면 HTML로 출력할 수밖에 없다. 방법은 둘이다.

- **출력 직전에 sanitize**: 서식 태그는 남기고 `<script>`, `onerror`, `javascript:` 주소처럼 실행되는 것만 걷어 낸다. 저장할 때만 하면 옛 데이터가 그대로 통과하니 **출력 직전에** 한다.
- **HTML이 아닌 형식으로 저장**: Tiptap·Lexical 같은 에디터의 JSON이나 마크다운으로 저장하고 React 컴포넌트로 그린다. `dangerouslySetInnerHTML`이 아예 필요 없다.

```jsx
import DOMPurify from 'dompurify';

<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />
```

링크는 프로토콜을 직접 확인한다. React 19는 `javascript:` 주소를 차단하지만 이전 버전은 경고만 한다.

```js
const safeUrl = (url) => {
  try {
    const { protocol } = new URL(url, window.location.origin);
    return ['http:', 'https:', 'mailto:'].includes(protocol) ? url : '#';
  } catch {
    return '#';
  }
};
```

### CSP — 마지막 방어선

Content Security Policy는 "이 페이지에서 실행해도 되는 스크립트"를 서버가 응답 헤더로 알려 주는 장치다. 위의 실수로 스크립트가 삽입돼도 **실행 단계에서** 막는다.

요즘 권장하는 방식은 도메인 허용 목록이 아니라 **nonce**다. 응답마다 무작위 값을 만들어 헤더와 `<script>` 태그에 같이 넣고, 값이 맞는 스크립트만 실행시킨다.

```http
Content-Security-Policy:
  script-src 'nonce-r4nd0m' 'strict-dynamic';
  object-src 'none';
  base-uri 'none';
```

```html
<script nonce="r4nd0m" src="/main.js"></script>
```

- `strict-dynamic`: nonce가 맞는 스크립트가 불러오는 스크립트까지 허용한다. 번들러가 청크를 동적으로 불러와도 깨지지 않는다.
- nonce는 **응답마다 달라야** 하니 서버 렌더링(또는 엣지에서 헤더 주입)이 필요하다. 정적 호스팅 SPA라면 해시(`'sha256-...'`) 방식을 쓴다.

{% callout type="warning" title="<meta> CSP는 일부만 된다" %}
`<meta http-equiv="Content-Security-Policy">`로도 설정할 수 있지만 `frame-ancestors`, `report-uri`, `sandbox`는 meta에서 동작하지 않는다. 가능하면 응답 헤더로 설정한다.
{% /callout %}

## 3. CSRF — 남의 페이지에서 내 권한으로 요청한다

{% flow title="CSRF 흐름" caption="공격자는 쿠키를 훔치지 않는다. 브라우저가 알아서 붙여 줄 뿐이다." %}
{% box title="피해자" desc="bank.example.com에 로그인된 상태" /%}
{% box title="공격자 사이트" desc="자동 제출되는 숨은 form" tone="amber" arrow="방문" /%}
{% box title="bank.example.com" desc="쿠키가 붙어 있으니 정상 요청으로 처리" tone="amber" arrow="POST /transfer + 쿠키" /%}
{% /flow %}

```html
<!-- 공격자 사이트 -->
<form action="https://bank.example.com/transfer" method="POST" id="f">
  <input type="hidden" name="to" value="attacker" />
  <input type="hidden" name="amount" value="10000" />
</form>
<script>document.getElementById('f').submit();</script>
```

{% callout type="info" title="쿠키는 창을 타지 않는다" %}
쿠키는 탭·창별이 아니라 **브라우저 전체가 도메인별로** 보관한다. A 탭에서 은행에 로그인해 두고 B 탭에서 공격자 사이트를 열어도, B 탭에서 `bank.example.com`으로 가는 요청에는 은행 쿠키가 붙는다.

브라우저는 쿠키를 붙일 때 요청이 **어디서 시작됐는지(evil.com)가 아니라 어디로 가는지(bank.example.com)** 를 본다. 은행 쿠키는 로그인할 때 브라우저 저장소에 "bank.example.com용"으로 저장돼 있고, 목적지가 bank면 그걸 꺼내 붙인다.

그래서 evil.com은 은행 쿠키를 **가지고 있지도, 읽을 수도 없다**. `document.cookie`로는 자기 도메인 쿠키만 보이고, 은행의 응답도 SOP 때문에 못 읽는다. 공격자가 할 수 있는 건 은행으로 가는 요청을 **출발시키는 것**뿐이다. 그래도 송금처럼 요청이 처리되는 것만으로 목적을 이루니 응답은 필요 없다.

이게 **예전** 동작이다. 지금은 쿠키의 SameSite 설정에 따라 브라우저가 **출발지도 같이 본다**. Chrome은 SameSite를 지정하지 않은 쿠키를 `Lax`로 취급하므로, evil.com에서 bank로 보내는 form POST·fetch·img 요청에는 쿠키가 붙지 않는다. 자세한 건 아래 SameSite 표 참고.

예외는 시크릿 창이다. 일반 창과 쿠키 저장소가 따로라서 일반 창에서 로그인한 쿠키가 붙지 않는다.
{% /callout %}

{% callout type="warning" title="localhost에서 헷갈리는 저장소 범위" %}
- **쿠키**: 탭끼리 공유, **도메인** 기준이라 포트를 무시한다. `localhost:3000`과 `localhost:8080`이 쿠키를 같이 써서, 로컬에 프로젝트 두 개를 띄우면 같은 이름의 쿠키(`session`, `token`)끼리 덮어쓴다.
- **localStorage**: 탭끼리 공유, **출처**(프로토콜 + 도메인 + 포트) 기준이라 `localhost:3000`의 값이 `localhost:5173`에서는 안 보인다.
- **sessionStorage**: **탭마다 따로**다. "창마다 다르다"고 느꼈다면 대개 이것이다.
- `localhost`와 `127.0.0.1`은 같은 컴퓨터를 가리켜도 **다른 도메인**으로 취급된다.
- `localhost:3000`과 `localhost:8080`은 SameSite 기준으로도 같은 사이트다. 그래서 로컬에서는 멀쩡하다가 실제 도메인으로 배포한 뒤에 SameSite에 막히는 경우가 있다.
{% /callout %}

### 쿠키 인증일 때만 문제다

CSRF는 **브라우저가 자동으로 붙이는 인증 정보**(쿠키, HTTP Basic)를 이용한다. 토큰을 JS로 꺼내서 `Authorization` 헤더에 넣는 방식이라면 공격자 사이트에서는 그 토큰을 읽을 수 없으니 CSRF 대상이 아니다. 대신 2번의 XSS에 더 취약해진다. 이 교환 관계가 4번의 주제다.

### SameSite 쿠키

| 값 | 다른 사이트에서 온 요청에 쿠키를 붙이나 | 비고 |
| --- | --- | --- |
| `Strict` | 안 붙인다 | 외부 링크로 들어와도 처음엔 로그아웃 상태로 보인다 |
| `Lax` | **최상위 이동 GET**에만 붙인다 | 링크 클릭은 되고, form POST·fetch·iframe은 막힌다 |
| `None` | 항상 붙인다 | `Secure` 필수. 다른 사이트에 임베드되는 위젯 등에 사용 |

- Chrome은 2020년부터 SameSite를 지정하지 않은 쿠키를 `Lax`로 취급한다. 하지만 브라우저마다 기본값이 다르니 **항상 명시**한다.
- SameSite의 "site"는 출처(origin)가 아니라 **등록 도메인** 단위다. `evil.example.com`과 `app.example.com`은 같은 사이트라서 서브도메인 하나가 뚫리면 SameSite로는 못 막는다.
- `Lax`라도 **GET으로 상태를 바꾸는 API**가 있으면 링크 하나로 공격이 된다. 상태 변경은 POST/PUT/DELETE로 만든다.

```js
// 서버 (Express)
res.cookie('session', token, {
  httpOnly: true,
  secure: true,
  sameSite: 'lax',
  maxAge: 60 * 60 * 1000,
});
```

### SameSite 위에 한 겹 더

| 방법 | 원리 | 프론트에서 할 일 |
| --- | --- | --- |
| **CSRF 토큰** | 서버가 준 값을 요청에 같이 보내야 통과. 공격자 사이트는 이 값을 읽을 수 없다 | 토큰을 받아 헤더나 form 필드에 넣기 |
| **커스텀 헤더** | `X-Requested-With` 같은 헤더를 붙이면 다른 출처 요청은 preflight가 필요해지고, CORS가 허용하지 않으면 본 요청이 아예 안 나간다. HTML form은 커스텀 헤더를 못 붙인다 | axios 기본 헤더 설정 |
| **Origin 검사** | 서버가 `Origin` 헤더가 허용 목록과 정확히 일치하는지 확인 | 없음 |

```js
// 토큰을 헤더로 보내는 axios 설정
const { data } = await axios.get('/api/csrf-token');
axios.defaults.headers.common['X-CSRF-Token'] = data.csrfToken;
```

{% callout type="error" title="문자열 앞부분만 비교하지 않는다" %}
`referer.startsWith('https://yourapp.com')`는 `https://yourapp.com.evil.com`도 통과시킨다. `new URL(value).origin`으로 출처를 뽑아서 **정확히 같은지** 비교한다.
{% /callout %}

## 4. 핵심: 토큰을 어디에 저장할까

XSS와 CSRF는 따로 노는 주제가 아니라 **토큰 저장 위치**에서 만난다. 한쪽을 막으면 다른 쪽 부담이 생긴다.

| 저장 위치 | XSS가 터지면 | CSRF | 구현 부담 |
| --- | --- | --- | --- |
| `localStorage` | 토큰을 **읽어서 외부로 가져간다** | 해당 없음 (자동 첨부가 아니라서) | 가장 쉬움 |
| HttpOnly 쿠키 | 토큰은 못 읽는다. 하지만 페이지 안에서 **대신 요청**은 보낼 수 있다 | **대상이 된다** → SameSite + 토큰/헤더 필요 | 서버 설정, CORS `credentials` 필요 |
| 메모리(변수) + refresh 토큰은 HttpOnly 쿠키 | access 토큰을 읽을 수 있지만 수명이 짧다 | refresh 엔드포인트만 보호하면 됨 | 새로고침마다 재발급 로직 필요 |

```js
// HttpOnly 쿠키 방식: 프론트는 토큰을 만지지 않고 쿠키만 실어 보낸다
await fetch('/api/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(credentials),
  credentials: 'include',
});
```

{% callout type="info" title="결론" %}
XSS가 뚫리면 어느 저장소도 완전하지 않다. HttpOnly는 토큰 **탈취**를 막아 줄 뿐, 공격자가 페이지 안에서 **대신 요청**하는 것까지 막지는 못한다. 그래서 저장 위치보다 **XSS를 안 만드는 것**(2번)이 먼저고, 저장 위치는 "뚫렸을 때 피해를 얼마나 줄이나"의 문제다.
{% /callout %}


## Reference

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP — Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP — CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [MDN — Content Security Policy](https://developer.mozilla.org/ko/docs/Web/HTTP/CSP)
- [MDN — SameSite 쿠키](https://developer.mozilla.org/ko/docs/Web/HTTP/Headers/Set-Cookie#samesitesamesite-value)
- [web.dev — Strict CSP](https://web.dev/articles/strict-csp)
- [KISA — JavaScript 시큐어코딩 가이드 (2022)](https://www.isac.or.kr/upload/JavaScript_%EC%8B%9C%ED%81%90%EC%96%B4%EC%BD%94%EB%94%A9_%EA%B0%80%EC%9D%B4%EB%93%9C2022%EB%85%84.pdf)
