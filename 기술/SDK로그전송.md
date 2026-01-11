# SDK 로그 전송

## 기본 정보

- **작성자**: 이용우

---

## WS vs HTTP

### WebSocket

- **장점**: 양방향 실시간 통신, 연결 유지 시 오버헤드 적음
- **단점**: 연결 관리 복잡, 클라이언트가 페이지 벗어나면 연결 끊김

### HTTP

- **장점**: 구현이 단순하고 안정적, 방화벽/프록시 문제 없음, 로드밸런싱 쉬움
- **단점**: 요청마다 헤더 오버헤드 존재

### 최종 선택: HTTP

- 로그 전송은 단방향이고 주기적으로 발생하기 때문에 실시간 양방향 통신이 필요하지 않음.
- HTTP가 구현도 간단하고 인프라 구성에서도 유리하다고 판단.

---

## 안정적인 로그 전송

### 페이지 이탈 시 데이터 손실 문제

- 사용자가 페이지를 벗어날 때 (새로고침, 탭 닫기, 페이지 이동 등)으로 인해 이벤트 큐에 저장되어 있는 로그를 전송해야함.
- 이 과정에서 요청이 취소되어 로그가 유실될 위험이 존재.

### 해결 방안

**초기 방안: `navigator.sendBeacon()`**
- 페이지 종료 시에도 안정적으로 전송 보장
- 문제점: POST body만 전송 가능하기에, 커스텀 헤더를 사용하지 못하는 문제점이 존재.

**최종 선택: `fetch()` + `keepalive: true`**
```javascript
fetch(url, {
  method: 'POST',
  body: data,
  keepalive: true,  // 페이지 종료 후에도 전송 보장
  headers: {
    'Content-Type': 'application/gzip',
    'Content-Encoding': 'gzip',
    'X-Session-Id': ids.sessionId, // 커스텀 헤더 사용 가능
    'X-Mission-Id': ids.missionId,
  }
});
```

- 헤더에 미션 ID, 세션 ID 등의 메타데이터를 함께 전송해야 하므로 fetch의 keepalive 플래그 사용.

---

## 네트워크 최적화

### HTTP Keep-Alive

주기적으로 로그를 전송하는데 매번 TCP 연결을 새로 맺으면 비효율적.

- **서버 설정**: Keep-Alive timeout을 로그 전송 주기보다 살짝 길게 설정
- **효과**: TCP 3-way handshake 오버헤드 제거, 연결 재사용

### Gzip 압축

세션 리플레이 이벤트는 JSON 형태라 압축률이 높음.

```javascript
fetch(url, {
  headers: {
    'Content-Type': 'application/gzip',
    'Content-Encoding': 'gzip'
  },
  body: compressedData  // gzip 압축된 데이터
});
```

압축 시 평균 70~80% 데이터 크기 감소, 전송 시간 단축.

---

## JSONL (Newline Delimited JSON)

### 문제: 일반 JSON 배열의 한계

로그를 주기적으로 받아서 한 파일에 계속 추가해야 하는데, 일반 JSON 배열로 저장하면:

```json
[
  {"event": "click"},
  // 여기에 새 데이터를 추가하려면 파일 전체를 읽고 다시 써야 함
]
```

파일 전체를 읽고 이를 처리 한 후 다시 쓰는 과정이 비효율.

### 해결: JSONL 형식

각 줄이 독립적인 JSON 객체. 파일 끝에 append만 하면 됨.

```jsonl
{"type": 3, "timestamp": 1234567890, "data": {...}}
{"type": 3, "timestamp": 1234567891, "data": {...}}
{"type": 2, "timestamp": 1234567892, "data": {...}}
```

- 파일 끝에 새 줄만 추가하면 되므로 이어쓰기 간단
- 파일을 한 줄씩 읽으면서 스트리밍 처리 가능
- 파일 일부가 손상되어도 나머지 줄은 정상 파싱 가능

---

## 로그 파일 관리

### 전체 흐름

1. SDK에서 주기적으로 로그 전송
2. 서버는 JSONL 형식으로 임시 파일에 저장
3. 테스트 종료 시 파일을 압축하여 S3에 업로드

### 메모리 문제

한 테스트가 10~30분 진행되면 로그가 수 MB~수십 MB가 될 수 있음. 모든 로그를 메모리에 쌓아두면 동시 테스트가 많아질 때 OOM 발생 가능.

### 해결: 파일 스트림

```javascript
import fs from 'fs'

const writeStream = fs.createWriteStream(filePath, { flags: 'a' });
content.pipe(writeStream);
```

- 로그를 즉시 파일에 쓰기 때문에 메모리 사용량 최소화
- 테스트 종료 시 한 번만 S3로 업로드
- 서버가 재시작되어도 임시 파일에서 복구 가능