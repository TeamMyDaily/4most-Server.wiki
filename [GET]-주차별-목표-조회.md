
| 메소드 | 경로     | 짧은 설명                                      |
| ------ | -------- | ---------------------------------------------- |
| GET    | /goals | 원하는 주차의 목표들을 조회합니다. |

## 뷰 캡처

<img src="https://github.com/TeamMyDaily/4most-Server/blob/dev/public/img/views/%EB%AA%A9%ED%91%9C%EC%84%A4%EC%A0%95_%EC%A3%BC%EC%B0%A8%EB%B3%84%EC%A1%B0%ED%9A%8C.jpg?raw=true" width="20%">

## 요청 헤더

```http
Content-Type: application/json
```

| key  | 설명             | 타입   | 비고     |
| ---- | ---------------- | ------ | -------- |
| jwt  | 사용자 인증 토큰 | String | not Null |



## 요청 쿼리

| key   | 설명                    | 타입   | 형식     | 예시       |
| ----- | ----------------------- | ------ | -------- | ---------- |
| start | 해당 주차의 시작 날짜   | String | 년-월-일 | 2021-01-03 |
| end   | 해당 주차의 마지막 날짜 | String | 년-월-일 | 2021-01-09 |



## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "목표 조회 성공",
    "data": [
        {
            "totalKeywordId": 1,
            "priority": 1,
            "name": "아웃풋",
            "weekGoalId": 1,
            "weekGoal": "블로그에 1개이상 퍼블리싱 하기",
            "isGoalCompleted": false
        },
        {
            "totalKeywordId": 2,
            "priority": 2,
            "name": "열정",
            "weekGoalId": 2,
            "weekGoal": "유노유노 영상 1개 이상 시청하기",
            "isGoalCompleted": false
        },
        {
            "totalKeywordId": 3,
            "priority": 3,
            "name": "선한영향력",
            "weekGoalId": 3,
            "weekGoal": "거짓말 치지 않고 선하게 살기",
            "isGoalCompleted": false
        },
        {
            "totalKeywordId": 4,
            "priority": 4,
            "name": "건강",
            "weekGoalId": 4,
            "weekGoal": "PM님 말씀 하실때 가위춤 추지 않기",
            "isGoalCompleted": false

        }
    ]
}
```
---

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

