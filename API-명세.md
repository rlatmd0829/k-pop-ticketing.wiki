## 유저 대기열 토큰 발급 API

### Path

**GET** `/auth/token`

### Response
```json
{
  "token" : "qwekjsdopfijsdfpaos..."
}
```

## 예약 가능 날짜 조회 API

### Path

**GET** `/concerts/available-dates`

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

## 예약 가능한 날짜의 좌석 조회 API

### path
**GET** `/concerts/{concertId}/available-seats`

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

## 좌석 예약 API

## 잔액 조회 API

## 잔액 충전 API

## 결제 API