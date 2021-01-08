
| 메소드 | 경로     | 짧은 설명                                      |
| ------ | -------- | ---------------------------------------------- |
| POST   | /reviews | 원하는 주차의 회고가 DB에 존재하면 가져옵니다. |

## 뷰 캡처

<img src="https://github.com/TeamMyDaily/MyDaily_Server/blob/dev/public/img/views/%ED%8F%89%EA%B0%80%EB%B0%8F%20%ED%9A%8C%EA%B3%A0_%ED%9A%8C%EA%B3%A0POST.jpg?raw=true" width="20%">



## 요청 헤더

```http
Content-Type: application/json
```

| key  | 설명             | 타입   | 비고     |
| ---- | ---------------- | ------ | -------- |
| jwt  | 사용자 인증 토큰 | String | not Null |



## 요청 바디

| key   | 설명                      | 타입   |
| ----- | ------------------------- | ------ |
| start | 해당 주차의 시작 날짜     | Number | 
| end   | 해당 주차의 마지막 날짜   | Number| 
| now   | 회고 등록 날짜            | Number |
| good  | 이번 주의 잘한 점         | String |
| bad   | 이번 주의 아쉬운 점       | String |
| next  | 다음 주에 임하는 마음가짐 | String |

```json
{
    "start": 1609632000000,
    "end": 1610150400000,
    "now": 1610072189117,
    "good": "포모스트 덕분에 일주일에 운동을 매일 했다.",
    "bad": "밤늦게 운동하고 아침에 일찍 일어난 날이 없다",
    "next": "이번 주에 운동을 열심히 한 나를 칭찬한다. 하지만 다음주에는 (...)"
}
```


## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "회고 등록 완료",
    "data": {
        "id": 2,
        "UserId": 1,
        "date": "2020-01-06T00:00:00.000Z",
        "good": "개발을 열심히 했다",
        "bad": "운동을 하나도 못했다",
        "next": "건강과 성과를 모두 챙기자! ~_~"
    }
}
```

### 실패

- 입력값에 NULL VALUE

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
```

- 서버 내부 에러

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```