---
title: "브라우저 WebSocket API 정리 — 속성·메서드·이벤트, 그리고 STOMP.js와의 경계"
description: "브라우저 순수 WebSocket API가 제공하는 속성 6개, 메서드 2개, 이벤트 4개를 정리하고, active·connected·activate·subscribe·자동 재연결처럼 STOMP.js가 얹어 주는 기능과 구분한다."
date: "2026-12-02"
tags: ["WebSocket", "STOMP", "Browser API"]
---


## 1. 한 줄 요약

순수 WebSocket API는 생각보다 단순하다. **연결하고(`new WebSocket`), 보내고(`send`), 받고(`onmessage`), 닫는(`close`)** 게 전부다. 구독, 자동 재연결, heartbeat 같은 건 그 위에 얹는 STOMP·MQTT 같은 프로토콜/라이브러리 몫이다.

## 2. 속성 (Properties)

| 속성 | 설명 |
| --- | --- |
| `readyState` | 현재 연결 상태 (0~3) |
| `url` | 연결한 WebSocket 서버 주소 |
| `bufferedAmount` | `send()` 했지만 아직 네트워크로 안 나가고 대기 중인 데이터 크기(bytes) |
| `binaryType` | 바이너리 수신 타입 (`'blob'` 기본값, `'arraybuffer'`) |
| `protocol` | 서버와 협상된 서브프로토콜 (예: STOMP면 `v12.stomp`) |
| `extensions` | 서버와 협상된 확장 (예: `permessage-deflate`) |

```js
const ws = new WebSocket(url);

ws.readyState;
ws.url;
ws.bufferedAmount;
ws.binaryType;
ws.protocol;
ws.extensions;
```

`readyState` 값은 상수로도 있다.

| 값 | 상수 | 의미 |
| --- | --- | --- |
| 0 | `WebSocket.CONNECTING` | 연결 중 |
| 1 | `WebSocket.OPEN` | 연결됨 — 이때만 `send()` 가능 |
| 2 | `WebSocket.CLOSING` | 닫는 중 |
| 3 | `WebSocket.CLOSED` | 닫힘 (다시 열 수 없음) |

## 3. 메서드 (Methods)

WebSocket 전용 메서드는 **두 개뿐**이다.

| 메서드 | 설명 |
| --- | --- |
| `send(data)` | 서버로 데이터 전송 (문자열, Blob, ArrayBuffer 등) |
| `close(code?, reason?)` | 연결 종료 |

```js
ws.send(JSON.stringify({ type: 'update' }));

ws.close();
```

{% callout type="warning" title="connect()·reconnect()는 없다" %}
최초 연결은 `new WebSocket()` 자체가 시작이다. 한 번 `CLOSED`가 된 객체는 다시 못 여니까, 재연결하려면 **새 WebSocket 객체를 만드는 코드를 직접** 짜야 한다.
{% /callout %}

## 4. 이벤트 (Events)

| 이벤트 | 발생 시점 |
| --- | --- |
| `open` | 연결 성공 |
| `message` | 서버로부터 메시지 수신 (`event.data`) |
| `error` | 통신 오류 발생 |
| `close` | 연결 종료 (`event.code`, `event.reason`) |

```js
ws.onopen = () => {
  console.log('연결 성공');
};

ws.onmessage = (event) => {
  console.log(event.data);
};

ws.onerror = (event) => {
  console.log('오류 발생', event);
};

ws.onclose = (event) => {
  console.log('연결 종료', event.code);
};
```

- `onxxx` 대신 `ws.addEventListener('message', ...)`로 써도 된다.
- `error` 이벤트에는 **원인 정보가 거의 없다**(보안상 일부러). 실제로는 바로 뒤에 오는 `close` 이벤트의 `code`를 보는 게 낫다.

## 5. WebSocket 자체 vs STOMP.js

STOMP.js(`@stomp/stompjs`)의 `Client`는 내부에서 WebSocket을 만들어 쓰고, 그 위에 기능을 얹는다. 그래서 `client.connected`, `client.active`는 WebSocket 속성이 아니다.

| 기능 | WebSocket 자체 | STOMP.js |
| --- | --- | --- |
| `readyState` | O | |
| `send()` | O | |
| `close()` | O | |
| `onmessage` | O | |
| `active` | | O |
| `connected` | | O |
| `activate()` | | O |
| `deactivate()` | | O |
| `subscribe()` | | O |
| `publish()` | | O |
| 자동 재연결 | X (직접 구현) | O (`reconnectDelay`) |
| 프로토콜 수준 heartbeat | 브라우저 API로는 ping/pong 제어 불가 | O (`heartbeatIncoming/Outgoing`) |

- `active`: `activate()` 이후 "연결을 유지하려는 상태"인지 — 끊겨서 재연결 대기 중이어도 `true`
- `connected`: 지금 실제로 STOMP `CONNECTED`까지 받은 상태인지

{% flow title="계층 구조" caption="STOMP는 WebSocket이라는 통로 위에 '구독/발행' 규칙을 얹은 것." %}
{% box title="앱 코드" desc="subscribe('/topic/...'), publish(...)" /%}
{% box title="STOMP.js" desc="구독 관리 · 재연결 · heartbeat" tone="blue" arrow="사용" /%}
{% box title="WebSocket API" desc="send · close · onmessage" tone="green" arrow="내부에서" /%}
{% /flow %}

{% callout type="success" title="배운 점" %}
- 순수 WebSocket은 **연결·전송·수신·종료**만 한다. 메서드는 `send`, `close` 두 개.
- `connected`, `active`, `subscribe`, 자동 재연결은 STOMP.js 기능이다.
- 순수 WebSocket으로 재연결하려면 `onclose`에서 새 객체를 만드는 로직을 직접 짜야 한다.
{% /callout %}
