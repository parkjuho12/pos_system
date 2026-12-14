# KBU 식당 POS 시스템 (pos_system)

경복대학교 QR 출입·식당 결제 시스템의 식당용 POS 앱(Flutter)과 결제 서버(Node.js)입니다.
**2025 KBU 캡스톤디자인(공모형) 대상** 수상작인 팀 SEAHAWK 프로젝트의 일부입니다.

> 프로젝트 기간(2025년 5~6월) 동안 Naver Cloud 서버에서 운영했고, 지금은 서버를 반납해 실제로 접속되지는 않습니다. 동작 모습은 시연 영상에서 볼 수 있습니다.

- 시연 영상: https://www.youtube.com/watch?v=3AHIrqs3Gv0
- 보안 진단: Qualys SSL Labs **A+** 등급 (TLS 1.3)

## 전체 시스템 구성

| 저장소 | 역할 | 기술 |
| --- | --- | --- |
| [qrsystem](https://github.com/parkjuho12/qrsystem) | 사용자 앱: 출입 QR, 포인트 충전·환불, 결제 QR | Flutter |
| **pos_system** (현재 저장소) | 식당 POS 앱 + 결제 서버 | Flutter, Node.js |
| [admin-page](https://github.com/parkjuho12/admin-page) | 관리자 웹: 충전·환불·식권 결제 내역 | HTML/JS, Node.js |

전체 구성도는 [qrsystem README](https://github.com/parkjuho12/qrsystem#전체-시스템-구성)에 있습니다.

## 주요 기능

- **POS 로그인**: 식당별 계정으로 로그인하면 JWT(8시간)가 발급되고, 토큰에 식당 정보가 담깁니다.
- **QR 결제**: 사용자 앱의 결제 QR을 카메라로 스캔해 식권 수량만큼 포인트를 차감합니다.
- **카드·현금 결제**: 실제 PG 연동 없이 결제 흐름을 시뮬레이션하고 내역을 기록합니다.
- **식당별 가격**: 아질리아 4,800원, 피오니 5,000원.

## QR 결제 처리 흐름

```mermaid
sequenceDiagram
    participant U as 사용자 앱
    participant P as POS 앱
    participant S as POS 서버 (app.js)
    participant D as MySQL
    U->>P: 결제 QR 제시
    P->>S: POST /pay (QR 토큰, 식권 수량)
    S->>S: POS 토큰 확인, QR 형식·발급 시각(1분 이내) 검증
    S->>D: 발급된 QR 토큰인지 대조
    S->>D: 트랜잭션: 포인트 차감 + 결제 기록
    S-->>P: 결제 결과
```

- QR 문자열은 `사용자ID|SHA-256 해시|날짜#발급시각` 형식입니다.
- 발급 후 1분이 지난 QR은 거부하고, 만료된 토큰은 5분마다 정리합니다.
- 포인트가 부족하면 결제하지 않고 롤백합니다.

## 구조

| 경로 | 내용 |
| --- | --- |
| `lib/pages/login_page.dart` | POS 로그인 화면 |
| `lib/pages/payment_page.dart` | 수량 선택, QR 스캔, 카드·현금 결제 화면 |
| `app.js` | 결제 서버 (Express) |

## API (app.js)

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| POST | `/login` | POS 계정 로그인, JWT 발급 |
| POST | `/pay` | QR 결제 (POS 토큰 필요) |
| POST | `/manual_pay` | 카드·현금 결제 기록 |

## 실행 방법

결제 서버:

```bash
npm install
cp .env.example .env   # 값 채우기
node app.js            # 기본 포트 3636
```

| 변수 | 설명 |
| --- | --- |
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | MySQL 접속 정보 |
| `POS_LOGIN_SECRET` | POS 로그인 JWT 서명 키 (긴 무작위 문자열) |
| `PORT` | 서버 포트 (선택, 기본 3636) |

POS 앱:

```bash
flutter pub get
flutter run
```

앱이 호출하는 서버 주소는 `lib/pages/login_page.dart`, `lib/pages/payment_page.dart`에 있습니다.

## 기술 스택

- 앱: Flutter, mobile_scanner(QR 스캔)
- 서버: Node.js, Express 5, mysql2, jsonwebtoken, bcryptjs
- 운영 환경: Rocky Linux, Nginx(HTTPS), MySQL

## 팀 SEAHAWK

| 이름 | 역할 |
| --- | --- |
| 박주호 (팀장) | 백엔드 / DB / 서버 보안 |
| 신태빈 | 서버 보안 / 시스템 관리 |
| 박진성 | 프론트엔드 / UI·UX |
