## 1️⃣ 유저 대기열 토큰 발급 API

### Path

**POST** `/api/v1/auth/token`

### Response
```json
{
  "token" : "qwekjsdopfijsdfpaos..."
}
```

<br>

## 2️⃣ 예약 가능 날짜 조회 API

### Path

**GET** `/api/v1/concerts/{concertId}/dates`

### Header
```
Authorization: Bearer <token>
```

### Response
```json
[
  {
    "concertId" : "1",
    "date" : "2024-04-10"
  },
  {
    "concertId" : "2",
    "date" : "2024-04-14"
  }
]
```

<br>

## 3️⃣ 예약 가능한 날짜의 좌석 조회 API

### path
**GET** `/api/v1/concerts/{concertId}/dates/{dateId}/seats`

### Headers
```
Authorization: Bearer <token>
```

### response
```json
[
  {
    "seatId" : "1",
    "seatNumber" : "10"
  },
  {
    "seatId" : "2",
    "seatNumber" : "15"
  },
  {
    "seatId" : "3",
    "seatNumber" : "47"
  }
]
```

<br>

## 4️⃣ 좌석 예약 API

### Path
**POST** `/api/v1/concerts/{concertId}/dates/{dateId}/seats/{seatId}`

### Headers
```
Authorization: Bearer <token>
```

### Respone
```json
{
  "200 OK"
}
```

<br>

## 5️⃣ 잔액 조회 API

### Path
**GET** `/api/v1/users/{userId}/balance`

### Respone
```json
{
  "amount" : "10000"
}
```

<br>

## 6️⃣ 잔액 충전 API

### Path
**POST** `/api/v1/users/{userId}/balance`

### Request
```json
{
  "userId" : "1",
  "amount" : "10000"
}
```

### Respone
```json
{
  "200 OK"
}
```

## 7️⃣ 결제 API

### Path
**POST** `/api/v1/users/{userId}/payments`

### Headers
```
Authorization: Bearer <token>
```

### Request
```json
{
  "concertId" : "1",
  "seatId" : "1"
}
```

### Respone
```json
{
  "200 OK"
}
```