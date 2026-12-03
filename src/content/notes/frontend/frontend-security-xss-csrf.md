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

{% flow title="XSS 흐름" caption="스크립트가 내 출처에서 실행되기 때문에 브라우저는 정상 코드와 구분하지 못한다." %}
{% box title="공격자" desc="댓글·URL·localStorage에 스크립트 삽입" tone="amber" /%}
{% box title="내 페이지" desc="입력을 HTML로 그대로 렌더링" arrow="저장 / 반사 / DOM" /%}
{% box title="피해자 브라우저" desc="토큰 탈취, 대신 요청, 화면 변조" tone="amber" arrow="실행" /%}
{% /flow %}

| 유형 | 스크립트가 들어오는 경로 | 영향 범위 |
| --- | --- | --- |
| 저장형 (Stored) | 서버 DB에 저장된 댓글·게시글 | 그 페이지를 여는 모든 사용자 |
| 반사형 (Reflected) | URL 파라미터가 응답에 그대로 포함 | 조작된 링크를 누른 사용자 |
| DOM 기반 | 클라이언트 JS가 `location`, `localStorage` 값을 DOM에 삽입 | 서버 응답과 무관, 브라우저 안에서만 발생 |

### React가 막아 주는 것

JSX 안의 값은 React가 **문자열로 이스케이프**해서 넣는다. 그래서 아래 코드는 안전하다.

```jsx
const comment = '<img src=x onerror="alert(1)">';

return <p>{comment}</p>; // 태그가 아니라 글자 그대로 보인다
```

### React가 못 막는 것

| 코드 | 왜 위험한가 |
| --- | --- |
| `<div dangerouslySetInnerHTML={{ __html: html }} />` | 이름 그대로 이스케이프를 끈다 |
| `<a href={userUrl}>` | `javascript:alert(1)` 같은 URL이 들어올 수 있다. React 19는 차단하지만 이전 버전은 경고만 한다 |
| `ref.current.innerHTML = value` | React를 거치지 않고 DOM에 직접 넣는다 |
| `eval`, `new Function`, `setTimeout(문자열)` | 문자열을 코드로 실행한다 |

HTML을 꼭 렌더링해야 하면(에디터 본문, 마크다운 결과 등) **sanitize를 거친 뒤** 넣는다.

```jsx
import DOMPurify from 'dompurify';

<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />
```

링크는 프로토콜을 직접 확인한다.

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
