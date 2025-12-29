# POS 시스템 실제 결제 연동 가이드

## 목차
1. [개요](#개요)
2. [현재 시스템 구조](#현재-시스템-구조)
3. [실제 결제 연동 방법](#실제-결제-연동-방법)
4. [PG사 연동](#pg사-연동)
5. [카드 단말기 연동](#카드-단말기-연동)
6. [현금 영수증 발행](#현금-영수증-발행)
7. [보안 고려사항](#보안-고려사항)
8. [테스트 환경](#테스트-환경)

---

## 개요

이 문서는 경복대 학식 POS 시스템에 실제 결제 기능을 연동하는 방법을 설명합니다.

### 현재 지원하는 결제 방식
- **QR 결제**: 학생 앱의 QR 코드 스캔으로 가상 포인트 차감
- **카드 결제**: 신용/체크카드 결제 (현재는 임시 구현)
- **현금 결제**: 현금 수령 및 기록 (현재는 임시 구현)

---

## 현재 시스템 구조

### 프론트엔드 (Flutter)
- **파일**: `lib/pages/payment_page.dart`
- **주요 기능**:
  - 수량 조절 UI
  - 결제 방식 선택 (QR/카드/현금)
  - 결제 결과 표시

### 백엔드 (Node.js)
- **파일**: `app.js`
- **주요 API**:
  - `POST /pay`: QR 결제 처리
  - `POST /manual_pay`: 카드/현금 결제 처리
  - `POST /login`: POS 운영자 로그인

### 데이터베이스 테이블
```sql
-- QR 결제 내역
CREATE TABLE pos_payments (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT,
  menu_name VARCHAR(255),
  amount INT,
  payment_time DATETIME,
  status VARCHAR(50),
  restaurant VARCHAR(100)
);

-- 카드/현금 결제 내역
CREATE TABLE manual_payments (
  id INT AUTO_INCREMENT PRIMARY KEY,
  menu_name VARCHAR(255),
  amount INT,
  payment_time DATETIME,
  payment_method VARCHAR(50),
  card_number VARCHAR(16),
  restaurant VARCHAR(100)
);
```

---

## 실제 결제 연동 방법

## PG사 연동

### 1. 추천 PG사
한국에서 많이 사용되는 PG사들:

#### 토스페이먼츠 (Toss Payments)
- **장점**: 개발자 친화적, 문서화 우수, 수수료 경쟁력
- **수수료**: 약 2.5~3.5%
- **홈페이지**: https://www.tosspayments.com/

#### 나이스페이먼츠 (NICE Payments)
- **장점**: 안정성, 다양한 결제 수단
- **수수료**: 약 3.0~3.5%
- **홈페이지**: https://www.nicepay.co.kr/

#### KG이니시스
- **장점**: 오래된 업체, 높은 신뢰도
- **수수료**: 약 3.0~4.0%
- **홈페이지**: https://www.inicis.com/

### 2. 토스페이먼츠 연동 예시

#### 2.1 사전 준비
1. 토스페이먼츠 회원가입 및 가맹점 등록
2. 테스트용 Client Key와 Secret Key 발급받기
3. NPM 패키지 설치:

```bash
npm install @tosspayments/payment-sdk
npm install axios
```

#### 2.2 백엔드 구현 (app.js 수정)

```javascript
// 토스페이먼츠 관련 추가
const axios = require('axios');

// .env 파일에 추가
// TOSS_CLIENT_KEY=test_ck_xxxxxxxxxxxxx
// TOSS_SECRET_KEY=test_sk_xxxxxxxxxxxxx

// 카드 결제 API 수정
app.post('/manual_pay', async (req, res) => {
  const { menuName, amount, method, cardNumber } = req.body;
  
  if (method === 'card') {
    try {
      // 토스페이먼츠 결제 승인 요청
      const tossResponse = await axios.post(
        'https://api.tosspayments.com/v1/payments/confirm',
        {
          paymentKey: req.body.paymentKey,
          orderId: req.body.orderId,
          amount: amount
        },
        {
          headers: {
            'Authorization': `Basic ${Buffer.from(process.env.TOSS_SECRET_KEY + ':').toString('base64')}`,
            'Content-Type': 'application/json'
          }
        }
      );

      // 결제 성공시 DB 저장
      if (tossResponse.data.status === 'DONE') {
        const restaurant = getRestaurant(menuName, amount);
        
        await pool.query(
          `INSERT INTO manual_payments 
           (menu_name, amount, payment_time, payment_method, card_number, restaurant, pg_transaction_id) 
           VALUES (?, ?, NOW(), ?, ?, ?, ?)`,
          [
            menuName, 
            amount, 
            'card', 
            tossResponse.data.card?.number || null,
            restaurant,
            tossResponse.data.paymentKey
          ]
        );

        return res.json({ 
          success: true, 
          message: '카드 결제 완료',
          transactionId: tossResponse.data.paymentKey
        });
      }
    } catch (error) {
      console.error('토스페이먼츠 결제 오류:', error.response?.data || error.message);
      return res.status(400).json({ 
        success: false, 
        message: '카드 결제 실패: ' + (error.response?.data?.message || error.message)
      });
    }
  }
  
  // 현금 결제는 기존 로직 유지
  // ...
});
```

#### 2.3 프론트엔드 구현 (payment_page.dart 수정)

```dart
// pubspec.yaml에 추가
// dependencies:
//   webview_flutter: ^4.0.0
//   uuid: ^4.0.0

import 'package:uuid/uuid.dart';

Future<void> _onPaymentPressed(PaymentMethod method) async {
  if (method == PaymentMethod.card) {
    // 주문 ID 생성
    final orderId = Uuid().v4();
    
    // 토스페이먼츠 결제 위젯 호출
    final paymentResult = await Navigator.push(
      context,
      MaterialPageRoute(
        builder: (context) => TossPaymentWidget(
          clientKey: 'test_ck_xxxxxxxxxxxxx',
          orderId: orderId,
          amount: widget.price * _quantity,
          orderName: '${widget.restaurant} 식권 $_quantity개',
        ),
      ),
    );

    if (paymentResult != null && paymentResult['success']) {
      // 백엔드에 결제 승인 요청
      final response = await http.post(
        Uri.parse('https://qr.pjhpjh.kr/pos_node/manual_pay'),
        headers: {
          'Content-Type': 'application/json',
          'Authorization': 'Bearer ${widget.token}',
        },
        body: jsonEncode({
          'menuName': '${widget.restaurant} 식권 $_quantity개',
          'amount': widget.price * _quantity,
          'method': 'card',
          'paymentKey': paymentResult['paymentKey'],
          'orderId': orderId,
        }),
      );

      // 결과 처리
      final data = jsonDecode(response.body);
      setState(() {
        _isLastPaymentSuccessful = response.statusCode == 200;
        _resultMessage = data['message'];
        _showResultOverlay = true;
      });
    }
  }
}
```

---

## 카드 단말기 연동

### 1. VAN사 선택

#### KICC (한국정보통신)
- **홈페이지**: https://www.kicc.co.kr/
- **특징**: 다양한 단말기 지원

#### KSNET
- **홈페이지**: https://www.ksnet.co.kr/
- **특징**: 안정적인 서비스

### 2. 카드 단말기 연동 방식

#### 2.1 시리얼 통신 방식
카드 단말기를 POS 시스템과 USB/시리얼 케이블로 연결

```javascript
// Node.js 시리얼 포트 연동 예시
const SerialPort = require('serialport');
const Readline = require('@serialport/parser-readline');

const port = new SerialPort('/dev/ttyUSB0', { baudRate: 9600 });
const parser = port.pipe(new Readline({ delimiter: '\r\n' }));

// 카드 결제 요청 함수
function requestCardPayment(amount, orderId) {
  return new Promise((resolve, reject) => {
    // VAN사별 프로토콜에 맞춰 전문 생성
    const requestMessage = buildVanMessage({
      type: 'APPROVAL',
      amount: amount,
      orderId: orderId
    });

    port.write(requestMessage);

    parser.once('data', (response) => {
      const result = parseVanResponse(response);
      if (result.success) {
        resolve(result);
      } else {
        reject(new Error(result.message));
      }
    });

    // 타임아웃 처리
    setTimeout(() => reject(new Error('결제 응답 시간 초과')), 30000);
  });
}

// app.js에서 사용
app.post('/manual_pay', async (req, res) => {
  if (req.body.method === 'card') {
    try {
      const result = await requestCardPayment(
        req.body.amount,
        generateOrderId()
      );
      
      // DB 저장
      await pool.query(
        `INSERT INTO manual_payments 
         (menu_name, amount, payment_method, card_number, restaurant, approval_number) 
         VALUES (?, ?, 'card', ?, ?, ?)`,
        [
          req.body.menuName,
          req.body.amount,
          result.cardNumber,
          req.body.restaurant,
          result.approvalNumber
        ]
      );

      res.json({ success: true, message: '카드 결제 승인' });
    } catch (error) {
      res.status(400).json({ success: false, message: error.message });
    }
  }
});
```

#### 2.2 네트워크 통신 방식
카드 단말기를 LAN/Wi-Fi로 연결

```javascript
const net = require('net');

function requestCardPaymentTCP(amount, terminalIp, terminalPort) {
  return new Promise((resolve, reject) => {
    const client = new net.Socket();
    
    client.connect(terminalPort, terminalIp, () => {
      const requestData = buildVanMessage({
        type: 'APPROVAL',
        amount: amount
      });
      client.write(requestData);
    });

    client.on('data', (data) => {
      const result = parseVanResponse(data.toString());
      client.destroy();
      resolve(result);
    });

    client.on('error', (error) => {
      reject(error);
    });

    setTimeout(() => {
      client.destroy();
      reject(new Error('연결 시간 초과'));
    }, 30000);
  });
}
```

### 3. 데이터베이스 스키마 확장

```sql
-- manual_payments 테이블에 컬럼 추가
ALTER TABLE manual_payments 
ADD COLUMN approval_number VARCHAR(50),
ADD COLUMN pg_transaction_id VARCHAR(100),
ADD COLUMN card_company VARCHAR(50),
ADD COLUMN installment_month INT DEFAULT 0,
ADD COLUMN receipt_url TEXT;
```

---

## 현금 영수증 발행

### 1. 현금영수증 발행 의무
- 거래 금액이 10만원 이상인 경우 의무 발행
- 학식의 경우 대부분 10만원 미만이지만, 소비자 요청 시 발행 권장

### 2. 국세청 현금영수증 연동

#### 2.1 홈택스 가맹점 가입
1. 홈택스(https://www.hometax.go.kr/) 접속
2. 현금영수증 가맹점 신청
3. 가맹점 번호 발급받기

#### 2.2 ASP 업체 이용
- **더존**: https://www.douzone.com/
- **나이스정보통신**: https://www.nicebizm.co.kr/

#### 2.3 API 연동 예시

```javascript
const axios = require('axios');

async function issueCashReceipt(amount, phoneNumber, type = 'DEDUCTION') {
  try {
    // ASP 업체 API 호출
    const response = await axios.post(
      'https://api.asp-provider.com/cash-receipt/issue',
      {
        merchantId: process.env.MERCHANT_ID,
        amount: amount,
        phoneNumber: phoneNumber,  // 010-xxxx-xxxx
        type: type,  // DEDUCTION(소득공제) or PROOF(지출증빙)
        timestamp: Date.now()
      },
      {
        headers: {
          'Authorization': `Bearer ${process.env.ASP_API_KEY}`,
          'Content-Type': 'application/json'
        }
      }
    );

    return {
      success: true,
      receiptNumber: response.data.receiptNumber,
      approvalNumber: response.data.approvalNumber,
      receiptUrl: response.data.receiptUrl
    };
  } catch (error) {
    console.error('현금영수증 발행 오류:', error);
    return {
      success: false,
      message: error.message
    };
  }
}

// app.js에 추가
app.post('/manual_pay', async (req, res) => {
  if (req.body.method === 'cash') {
    const { amount, phoneNumber } = req.body;

    // 현금영수증 발행 (선택적)
    let receiptInfo = null;
    if (phoneNumber) {
      receiptInfo = await issueCashReceipt(amount, phoneNumber);
    }

    await pool.query(
      `INSERT INTO manual_payments 
       (menu_name, amount, payment_method, restaurant, receipt_number, receipt_url) 
       VALUES (?, ?, 'cash', ?, ?, ?)`,
      [
        req.body.menuName,
        amount,
        req.body.restaurant,
        receiptInfo?.receiptNumber || null,
        receiptInfo?.receiptUrl || null
      ]
    );

    res.json({ 
      success: true, 
      message: '현금 결제 완료',
      receipt: receiptInfo
    });
  }
});
```

#### 2.4 프론트엔드 수정 (현금영수증 발행 UI)

```dart
// 현금 결제 시 전화번호 입력 다이얼로그
Future<String?> _showPhoneNumberDialog() async {
  final controller = TextEditingController();
  
  return showDialog<String>(
    context: context,
    builder: (context) => AlertDialog(
      title: Text('현금영수증 발행'),
      content: TextField(
        controller: controller,
        keyboardType: TextInputType.phone,
        decoration: InputDecoration(
          labelText: '전화번호 (선택사항)',
          hintText: '010-1234-5678',
        ),
      ),
      actions: [
        TextButton(
          onPressed: () => Navigator.pop(context, null),
          child: Text('건너뛰기'),
        ),
        TextButton(
          onPressed: () => Navigator.pop(context, controller.text),
          child: Text('발행'),
        ),
      ],
    ),
  );
}

// 현금 결제 처리 수정
Future<void> _onPaymentPressed(PaymentMethod method) async {
  if (method == PaymentMethod.cash) {
    String? phoneNumber = await _showPhoneNumberDialog();
    
    final response = await http.post(
      Uri.parse('https://qr.pjhpjh.kr/pos_node/manual_pay'),
      headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer ${widget.token}',
      },
      body: jsonEncode({
        'menuName': '${widget.restaurant} 식권 $_quantity개',
        'amount': widget.price * _quantity,
        'method': 'cash',
        'phoneNumber': phoneNumber,
        'restaurant': widget.restaurant,
      }),
    );
    
    // 결과 처리...
  }
}
```

---

## 보안 고려사항

### 1. 카드 정보 보호 (PCI DSS 준수)

#### 절대 저장하면 안 되는 정보
- **CVV/CVC 번호**: 카드 뒷면 3자리 보안코드
- **카드 비밀번호**
- **마그네틱 트랙 데이터**

#### 저장 가능한 정보 (암호화 필수)
- 카드번호 앞 6자리 + 뒤 4자리 (예: 1234-56**-****-7890)
- 카드사 이름
- 유효기간

```javascript
// 카드번호 마스킹 함수
function maskCardNumber(cardNumber) {
  if (!cardNumber || cardNumber.length !== 16) return null;
  return cardNumber.substring(0, 6) + '******' + cardNumber.substring(12);
}

// 사용 예시
await pool.query(
  'INSERT INTO manual_payments (card_number, ...) VALUES (?, ...)',
  [maskCardNumber(fullCardNumber), ...]
);
```

### 2. HTTPS 사용 필수

```javascript
// app.js에 HTTPS 적용
const https = require('https');
const fs = require('fs');

const httpsOptions = {
  key: fs.readFileSync('/path/to/private-key.pem'),
  cert: fs.readFileSync('/path/to/certificate.pem')
};

https.createServer(httpsOptions, app).listen(443, () => {
  console.log('HTTPS 서버 실행 중 (포트: 443)');
});
```

### 3. 결제 로그 암호화

```javascript
const crypto = require('crypto');

// 민감한 데이터 암호화
function encryptData(text) {
  const algorithm = 'aes-256-cbc';
  const key = Buffer.from(process.env.ENCRYPTION_KEY, 'hex');
  const iv = crypto.randomBytes(16);
  
  const cipher = crypto.createCipheriv(algorithm, key, iv);
  let encrypted = cipher.update(text, 'utf8', 'hex');
  encrypted += cipher.final('hex');
  
  return iv.toString('hex') + ':' + encrypted;
}

// 복호화
function decryptData(text) {
  const algorithm = 'aes-256-cbc';
  const key = Buffer.from(process.env.ENCRYPTION_KEY, 'hex');
  const parts = text.split(':');
  const iv = Buffer.from(parts[0], 'hex');
  const encrypted = parts[1];
  
  const decipher = crypto.createDecipheriv(algorithm, key, iv);
  let decrypted = decipher.update(encrypted, 'hex', 'utf8');
  decrypted += decipher.final('utf8');
  
  return decrypted;
}
```

### 4. API 인증 강화

```javascript
// JWT 토큰 검증 미들웨어
const verifyPosToken = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({ message: '인증 토큰이 없습니다.' });
  }

  try {
    const decoded = jwt.verify(token, process.env.POS_LOGIN_SECRET);
    req.posUser = decoded;
    next();
  } catch (error) {
    return res.status(401).json({ message: '유효하지 않은 토큰입니다.' });
  }
};

// 모든 결제 API에 적용
app.post('/pay', verifyPosToken, async (req, res) => {
  // 결제 처리...
});

app.post('/manual_pay', verifyPosToken, async (req, res) => {
  // 결제 처리...
});
```

### 5. 거래 내역 백업

```javascript
// 매일 자정에 결제 내역 백업
const schedule = require('node-schedule');

schedule.scheduleJob('0 0 * * *', async () => {
  try {
    const today = new Date().toISOString().split('T')[0];
    const [payments] = await pool.query(
      'SELECT * FROM manual_payments WHERE DATE(payment_time) = ?',
      [today]
    );
    
    const backupPath = `/backup/payments_${today}.json`;
    fs.writeFileSync(backupPath, JSON.stringify(payments, null, 2));
    
    console.log(`✅ ${today} 결제 내역 백업 완료: ${payments.length}건`);
  } catch (error) {
    console.error('백업 실패:', error);
  }
});
```

---

## 테스트 환경

### 1. 테스트 카드 번호 (PG사별)

#### 토스페이먼츠
- **신한카드**: 9410-0000-0000-0008
- **KB국민카드**: 9430-0000-0000-0000
- **현대카드**: 9490-0000-0000-0000

#### NICE페이먼츠
- **테스트 카드**: 5570-4900-0000-0001

### 2. 테스트 서버 설정

```javascript
// .env 파일 구성
// 개발 환경
NODE_ENV=development
TOSS_CLIENT_KEY=test_ck_xxxxxxxxxxxxx
TOSS_SECRET_KEY=test_sk_xxxxxxxxxxxxx

// 운영 환경
NODE_ENV=production
TOSS_CLIENT_KEY=live_ck_xxxxxxxxxxxxx
TOSS_SECRET_KEY=live_sk_xxxxxxxxxxxxx
```

### 3. 결제 테스트 체크리스트

- [ ] 정상 결제 승인
- [ ] 결제 금액 0원 방어
- [ ] 결제 금액 음수 방어
- [ ] 네트워크 오류 처리
- [ ] 타임아웃 처리
- [ ] 중복 결제 방지
- [ ] 결제 취소/환불
- [ ] 부분 취소
- [ ] 결제 내역 조회
- [ ] 영수증 출력

### 4. 부하 테스트

```javascript
// Apache Bench를 이용한 부하 테스트
// 터미널에서 실행:
// ab -n 1000 -c 10 -p payment.json -T application/json https://qr.pjhpjh.kr/pos_node/manual_pay

// payment.json 파일 예시:
{
  "menuName": "아질리아 식권 1개",
  "amount": 4800,
  "method": "card",
  "restaurant": "아질리아"
}
```

---

## 결제 취소/환불 기능

### 1. 당일 취소 (전액 환불)

```javascript
app.post('/cancel_payment', verifyPosToken, async (req, res) => {
  const { paymentId, type } = req.body; // type: 'qr' or 'manual'
  
  try {
    const conn = await pool.getConnection();
    await conn.beginTransaction();

    if (type === 'qr') {
      // QR 결제 취소
      const [payment] = await conn.query(
        'SELECT * FROM pos_payments WHERE id = ? AND DATE(payment_time) = CURDATE()',
        [paymentId]
      );

      if (!payment.length) {
        await conn.rollback();
        conn.release();
        return res.status(404).json({ message: '결제 내역을 찾을 수 없습니다.' });
      }

      // 포인트 환불
      await conn.query(
        'UPDATE users SET virtual_points = virtual_points + ? WHERE id = ?',
        [payment[0].amount, payment[0].user_id]
      );

      // 결제 상태 변경
      await conn.query(
        'UPDATE pos_payments SET status = ? WHERE id = ?',
        ['cancelled', paymentId]
      );

    } else if (type === 'manual') {
      // 카드/현금 결제 취소
      const [payment] = await conn.query(
        'SELECT * FROM manual_payments WHERE id = ? AND DATE(payment_time) = CURDATE()',
        [paymentId]
      );

      if (!payment.length) {
        await conn.rollback();
        conn.release();
        return res.status(404).json({ message: '결제 내역을 찾을 수 없습니다.' });
      }

      // PG사 취소 API 호출 (카드 결제인 경우)
      if (payment[0].payment_method === 'card' && payment[0].pg_transaction_id) {
        await axios.post(
          'https://api.tosspayments.com/v1/payments/' + payment[0].pg_transaction_id + '/cancel',
          { cancelReason: '고객 요청' },
          {
            headers: {
              'Authorization': `Basic ${Buffer.from(process.env.TOSS_SECRET_KEY + ':').toString('base64')}`,
              'Content-Type': 'application/json'
            }
          }
        );
      }

      // 결제 내역 삭제 또는 상태 변경
      await conn.query(
        'UPDATE manual_payments SET status = ? WHERE id = ?',
        ['cancelled', paymentId]
      );
    }

    await conn.commit();
    conn.release();

    res.json({ success: true, message: '결제가 취소되었습니다.' });
  } catch (error) {
    console.error('결제 취소 오류:', error);
    res.status(500).json({ message: '결제 취소에 실패했습니다.' });
  }
});
```

### 2. 프론트엔드 취소 기능

```dart
// 결제 내역 조회 및 취소 페이지
class PaymentHistoryPage extends StatelessWidget {
  Future<void> _cancelPayment(int paymentId, String type) async {
    final confirmed = await showDialog<bool>(
      context: context,
      builder: (context) => AlertDialog(
        title: Text('결제 취소'),
        content: Text('이 결제를 취소하시겠습니까?'),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(context, false),
            child: Text('아니오'),
          ),
          TextButton(
            onPressed: () => Navigator.pop(context, true),
            child: Text('예'),
          ),
        ],
      ),
    );

    if (confirmed == true) {
      final response = await http.post(
        Uri.parse('https://qr.pjhpjh.kr/pos_node/cancel_payment'),
        headers: {
          'Content-Type': 'application/json',
          'Authorization': 'Bearer $token',
        },
        body: jsonEncode({
          'paymentId': paymentId,
          'type': type,
        }),
      );

      if (response.statusCode == 200) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('결제가 취소되었습니다.')),
        );
      }
    }
  }
}
```

---

## 영수증 출력

### 1. 열전사 프린터 연동

```javascript
const escpos = require('escpos');
escpos.USB = require('escpos-usb');

async function printReceipt(paymentData) {
  const device = new escpos.USB();
  const printer = new escpos.Printer(device);

  device.open(async () => {
    printer
      .font('a')
      .align('ct')
      .style('bu')
      .size(1, 1)
      .text('경복대학교 학생식당')
      .text('--------------------------------')
      .align('lt')
      .text(`결제 시간: ${paymentData.paymentTime}`)
      .text(`메뉴: ${paymentData.menuName}`)
      .text(`금액: ${paymentData.amount}원`)
      .text(`결제 수단: ${paymentData.method}`)
      .text('--------------------------------')
      .align('ct')
      .text('감사합니다')
      .cut()
      .close();
  });
}
```

---

## 환경변수 설정 (.env)

```bash
# 데이터베이스
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=pos_db

# 서버
PORT=3636
NODE_ENV=production

# JWT
POS_LOGIN_SECRET=your_secret_key_here

# 토스페이먼츠
TOSS_CLIENT_KEY=live_ck_xxxxxxxxxxxxx
TOSS_SECRET_KEY=live_sk_xxxxxxxxxxxxx

# 암호화 키 (32 bytes hex)
ENCRYPTION_KEY=0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef

# 현금영수증
MERCHANT_ID=your_merchant_id
ASP_API_KEY=your_asp_api_key

# 카드 단말기
TERMINAL_IP=192.168.1.100
TERMINAL_PORT=8000
```

---

## 배포 체크리스트

### 운영 서버 배포 전
- [ ] PG사 실거래 계약 완료
- [ ] SSL 인증서 설치
- [ ] 환경변수 운영 환경으로 변경
- [ ] 데이터베이스 백업 설정
- [ ] 로그 시스템 구축
- [ ] 모니터링 도구 설치 (PM2, New Relic 등)
- [ ] 보안 감사 실시
- [ ] 부하 테스트 완료
- [ ] 결제 취소/환불 프로세스 확립
- [ ] 고객 지원 체계 구축

---

## 참고 자료

### PG사 개발 문서
- [토스페이먼츠 API 문서](https://docs.tosspayments.com/)
- [NICE페이먼츠 API 문서](https://developer.nicepay.co.kr/)
- [KG이니시스 API 문서](https://manual.inicis.com/)

### 법률/규정
- [전자금융거래법](https://www.law.go.kr/)
- [PCI DSS 보안 표준](https://www.pcisecuritystandards.org/)
- [개인정보보호법](https://www.privacy.go.kr/)

### 추가 도구
- [Postman](https://www.postman.com/) - API 테스트
- [ngrok](https://ngrok.com/) - 로컬 서버 공개 (웹훅 테스트용)
- [PM2](https://pm2.keymetrics.io/) - Node.js 프로세스 관리

---

## 문의

기술적인 질문이나 문제가 발생하면 다음을 확인하세요:
1. 각 PG사 기술 지원팀 문의
2. 개발자 커뮤니티 (Stack Overflow, 네이버 카페 등)
3. 프로젝트 이슈 트래커

**작성일**: 2025년 12월 29일  
**버전**: 1.0

