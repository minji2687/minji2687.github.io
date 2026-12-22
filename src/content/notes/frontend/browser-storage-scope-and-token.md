---
title: "쿠키·localStorage·sessionStorage — 어디까지 공유되고, 토큰은 어디에 두나"
description: "쿠키·localStorage·sessionStorage가 탭·창·시크릿 창·다른 브라우저·포트 사이에서 공유되는지 한 장으로 정리하고, 새 탭에서도 로그인이 유지되면서 XSS에도 덜 취약한 '메모리 + refresh 쿠키' 방식까지 이어서 본다."
date: "2026-12-03"
tags: ["Cookie", "localStorage", "sessionStorage", "Browser", "인증"]
---

> 초안. CSRF를 정리하다가 "쿠키는 창마다 다르던가?"에서 막혔다. 탭·창·브라우저 사이에서 무엇이 공유되는지 헷갈려서 따로 정리한 노트.

## 1. 한 장 정리

| | 공유 | 따로 |
| --- | --- | --- |
| **쿠키** | 새 탭·새 창, 다른 포트 (`:3000` ↔ `:5173`, 포트 무시) | 시크릿 창, 다른 브라우저 앱·프로필 |
| **localStorage** | 새 탭·새 창 | 다른 포트, 시크릿 창, 다른 브라우저 앱·프로필 |
| **sessionStorage** | 없음 (지금 탭 하나만) | 전부 |

외울 건 세 줄이다.

1. **탭과 창은 같은 것이다.** 같은 브라우저 안에서 화면만 하나 더 띄운 거라 결과가 똑같다.
2. **시크릿 창, 다른 브라우저 앱(크롬 ↔ 사파리), 다른 프로필은 전부 따로다.** 저장소 자체가 다르다. 크롬 창을 하나 더 띄우는 건 "새 창"이지 다른 브라우저가 아니다.
3. **sessionStorage만 탭 하나에 묶여 있다.** 나머지 둘은 브라우저 전체가 같이 쓴다.

{% callout type="info" title="Chrome 동기화는 쿠키를 옮기지 않는다" %}
북마크·비밀번호는 동기화되지만 쿠키는 기기마다 따로다. 다른 기기에서 자동으로 로그인된 것처럼 보이는 건 대개 저장된 비밀번호를 자동 입력해 **새로 로그인**한 것이다. 휴대폰에서 카카오톡 같은 앱의 인앱 브라우저도 Chrome·Safari와 저장소가 따로다.
{% /callout %}

## 2. 각각의 기준

| | 어느 범위에 사나 | 무엇으로 구분하나 | 언제 사라지나 |
| --- | --- | --- | --- |
| 쿠키 | 브라우저(프로필) | **도메인** (+ path) | 만료 시간, 만료가 없으면 브라우저 종료 |
| localStorage | 브라우저(프로필) | **출처** (프로토콜 + 도메인 + 포트) | 직접 지울 때까지 |
| sessionStorage | **탭** | 출처 + 탭 | 탭을 닫을 때 |

### 도메인과 출처

**도메인**은 주소의 이름 부분 하나이고, **출처(origin)**는 프로토콜 + 도메인 + 포트를 합친 것이다. 경로는 출처에 들어가지 않는다.

```
https://api.example.com:8080/users
└─┬─┘   └──────┬──────┘ └┬─┘
프로토콜     도메인      포트
└──────────── 출처 ───────────┘
```

출처가 같으려면 셋이 **전부** 같아야 한다.

| 비교 | 도메인 | 출처 |
| --- | --- | --- |
| `http://localhost:3000` ↔ `http://localhost:5173` | 같음 | **다름** (포트) |
| `http://example.com` ↔ `https://example.com` | 같음 | **다름** (프로토콜) |
| `https://example.com/a` ↔ `https://example.com/b` | 같음 | 같음 (경로는 안 봄) |
| `https://example.com` ↔ `https://example.com:443` | 같음 | 같음 (아래 참고) |
| `https://example.com` ↔ `https://api.example.com` | **다름** | **다름** |

`localhost:3000`과 `localhost:5173`은 "같은 출처인데 포트만 다른" 게 아니다. 포트가 출처에 들어가니까 그냥 **다른 출처**다. 이름(`localhost`)이 같아서 헷갈리는데, 이름이 같은 건 도메인이 같은 것이다.

{% callout type="info" title="포트를 안 적으면 기본 포트가 붙는다" %}
`https://`는 443, `http://`는 80이 생략된 것이다. 그래서 `https://example.com`과 `https://example.com:443`은 포트가 다른 게 아니라 **둘 다 443**이고, 같은 출처다. 평소 보는 `https://naver.com`에 포트가 안 보이는 것도 443이 숨어 있어서다.
{% /callout %}

정리하면 이름(도메인)만 같으면 **쿠키**가 공유되고, 프로토콜·이름·포트(출처)까지 다 같아야 **localStorage**도 공유된다.

### 쿠키

- 도메인만 본다. 그래서 `localhost:3000`과 `localhost:8080`이 쿠키를 같이 쓴다. 로컬에 프로젝트 두 개를 띄우면 같은 이름의 쿠키(`session`, `token`)끼리 덮어쓴다.
- `Domain` 속성을 안 주면 쿠키를 만든 호스트에서만 쓰인다. `Domain=example.com`을 주면 `app.example.com`, `api.example.com` 같은 서브도메인끼리 공유된다.
- `localhost`와 `127.0.0.1`은 같은 컴퓨터를 가리켜도 다른 도메인이다.

### localStorage

- 출처 단위라서 포트가 다르면 다른 저장소다. `localhost:3000`에 넣은 값은 `localhost:5173`에서 안 보인다.
- 다른 탭에서 값을 바꾸면 나머지 탭에 `storage` 이벤트가 온다. 탭 간 로그아웃 동기화에 쓸 수 있다(4번).

### sessionStorage

탭마다 따로여야 하는 상태(탭별 검색 조건, 작성 중인 폼 단계)에 맞고, 모든 탭이 같이 봐야 하는 값(다크모드, 언어 설정)은 localStorage에 둔다.

## 3. 토큰은 어디에 두나

공유 범위만 보면 이렇게 갈린다.

| 저장 위치 | 새 탭을 열면 | XSS가 터지면 | CSRF |
| --- | --- | --- | --- |
| sessionStorage | 토큰이 없어서 **로그아웃 상태** | 토큰을 읽어 간다 | 해당 없음 |
| localStorage | 바로 로그인 상태 | 토큰을 읽어 간다 | 해당 없음 |
| HttpOnly 쿠키 | 바로 로그인 상태 | 못 읽는다 (대신 요청은 가능) | **대상이 된다** → SameSite 필요 |

sessionStorage는 보안을 떠나서 **불편하다**. 링크를 새 탭으로 열 때마다 다시 로그인해야 한다. 일부 금융·관리자 사이트처럼 일부러 탭마다 따로 로그인하게 만들 때나 쓴다.

### 메모리 + refresh 쿠키

새 탭에서도 로그인이 유지되면서 XSS에도 덜 취약하게 만드는 조합이다.

| 토큰 | 저장 위치 | 수명 |
| --- | --- | --- |
| access 토큰 | **메모리** (JS 변수, 상태 관리) | 짧게 (5~15분) |
| refresh 토큰 | **HttpOnly 쿠키** | 길게 (며칠~몇 주) |

{% steps %}
{% step title="앱 시작 (새 탭, 새로고침 포함)" %}
메모리는 비어 있다. `credentials: 'include'`로 `/auth/refresh`를 호출한다. 쿠키는 탭끼리 공유되니 refresh 쿠키가 자동으로 붙는다.
{% /step %}
{% step title="access 토큰 받기" %}
서버가 refresh 쿠키를 확인하고 새 access 토큰을 응답 본문으로 준다. 프론트는 이걸 **변수에만** 저장한다.
{% /step %}
{% step title="API 호출" %}
`Authorization: Bearer <access 토큰>` 헤더로 보낸다. 쿠키가 아니라 헤더라서 이 요청들은 CSRF 대상이 아니다.
{% /step %}
{% step title="만료되면" %}
401이 오면 `/auth/refresh`를 다시 호출해서 새 access 토큰을 받고 원래 요청을 재시도한다.
{% /step %}
{% /steps %}

```js
let accessToken = null;

export async function refresh() {
  const res = await fetch('/auth/refresh', { method: 'POST', credentials: 'include' });
  if (!res.ok) throw new Error('로그인 필요');
  ({ accessToken } = await res.json());
}

export async function api(url, options = {}) {
  if (!accessToken) await refresh();

  const send = () =>
    fetch(url, {
      ...options,
      headers: { ...options.headers, Authorization: `Bearer ${accessToken}` },
    });

  let res = await send();
  if (res.status === 401) {
    await refresh();
    res = await send();
  }
  return res;
}
```

```js
// 서버: refresh 쿠키 (Express)
res.cookie('refresh', refreshToken, {
  httpOnly: true,
  secure: true,
  sameSite: 'strict',
  path: '/auth/refresh', // 이 경로로 가는 요청에만 붙인다
  maxAge: 14 * 24 * 60 * 60 * 1000,
});
```

이렇게 하면:

- **새 탭**: 쿠키가 공유되니 시작할 때 refresh 한 번으로 로그인 상태가 된다.
- **XSS**: refresh 토큰은 HttpOnly라 못 읽는다. access 토큰은 메모리에 있어 읽힐 수 있지만 수명이 짧다.
- **CSRF**: refresh 쿠키만 자동으로 붙는데, `SameSite`와 `path`로 범위를 좁혔다. 또 refresh 응답(access 토큰)은 다른 사이트가 SOP 때문에 읽을 수 없다.

## 4. 여러 탭에서 생기는 문제

### 로그아웃 동기화

탭 A에서 로그아웃해도 탭 B의 메모리에는 access 토큰이 남아 있다. 만료될 때까지 탭 B는 로그인 상태처럼 보인다. 다른 탭에 알려 줘야 한다.

```js
const channel = new BroadcastChannel('auth');

// 로그아웃한 탭
await fetch('/auth/logout', { method: 'POST', credentials: 'include' }); // 서버가 쿠키 삭제
accessToken = null;
channel.postMessage('logout');

// 나머지 탭
channel.onmessage = (e) => {
  if (e.data === 'logout') {
    accessToken = null;
    location.href = '/login';
  }
};
```

`BroadcastChannel`은 같은 출처의 탭끼리 메시지를 주고받는다. localStorage에 값을 쓰고 `storage` 이벤트를 듣는 방식으로도 같은 일을 할 수 있다.

### refresh 경쟁 (rotation을 쓸 때)

refresh할 때마다 refresh 토큰도 새로 바꿔 주는 **rotation**을 쓰면, 탭 두 개가 동시에 refresh를 호출할 때 문제가 생긴다.

1. 탭 A와 탭 B가 같은 refresh 토큰 `R1`으로 동시에 요청한다.
2. 탭 A 요청이 먼저 처리되고, 서버가 `R1`을 폐기하고 `R2`를 쿠키로 내려준다.
3. 탭 B 요청이 `R1`으로 도착한다. 이미 폐기된 토큰이라 실패하고, 서버에 따라서는 토큰 재사용으로 보고 **세션 전체를 끊는다**.

대응 방법:

- 서버에서 직전 refresh 토큰을 몇 초 동안은 같이 인정한다(grace period).
- 프론트에서 한 탭만 refresh하게 막는다. `navigator.locks.request('refresh', ...)`로 탭 간 잠금을 걸 수 있다.

## 관련 노트

- [프론트엔드 보안 — XSS·CSRF](/notes/frontend/frontend-security-xss-csrf)
- [Cognito에서 JWT로 — React 앱 인증 레이어 직접 만들기](/articles/frontend/cognito-to-jwt-auth)

## Reference

- [MDN — Web Storage API](https://developer.mozilla.org/ko/docs/Web/API/Web_Storage_API)
- [MDN — HTTP 쿠키](https://developer.mozilla.org/ko/docs/Web/HTTP/Cookies)
- [MDN — BroadcastChannel](https://developer.mozilla.org/ko/docs/Web/API/BroadcastChannel)
- [MDN — Web Locks API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Locks_API)
- [OWASP — JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)
