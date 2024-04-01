## 유저 대기열 토큰 발급 API
### path
`GET` /auth/token

### response
```json
{
  "token" : "qwekjsdopfijsdfpaos..."
}
```

## 예약 가능 날짜 조회 API

### path
`GET` /concerts/available-dates

### Headers
```
Authorization: Bearer <token>
```

### response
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
`GET` /concerts/{concertId}/available-seats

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