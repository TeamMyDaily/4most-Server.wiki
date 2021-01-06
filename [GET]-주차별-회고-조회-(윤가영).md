
| 메소드 | 경로     | 짧은 설명                                      |
| ------ | -------- | ---------------------------------------------- |
| GET    | /reviews | 원하는 주차의 회고가 DB에 존재하면 가져옵니다. |

## 뷰 캡처

<img src="https://github.com/TeamMyDaily/MyDaily_Server/blob/dev/public/img/views/%ED%8F%89%EA%B0%80%EB%B0%8F%20%ED%9A%8C%EA%B3%A0_%ED%9A%8C%EA%B3%A0GET.jpg?raw=true" width="20%">

👉🏻 입력되지 않았을 경우 기본 화면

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
| start | 해당 주차의 시작 날짜   | String | 년-월-일 | 2020-01-03 |
| end   | 해당 주차의 마지막 날짜 | String | 년-월-일 | 2020-01-09 |



## 응답 바디

### 성공

 - 회고를 아직 작성하지 않은 경우

```json
{
    "status": 200,
    "success": true,
    "message": "주차별 리뷰 조회 성공",
    "data": {
        "isWritten": false
    }
}
```

 - 회고를 이미 작성한 경우
```json
{
    "status": 200,
    "success": true,
    "message": "주차별 리뷰 조회 성공",
    "data": {
        "isWritten": true,
        "review": {
            "id": 1,
            "UserId": 1,
            "date": "2021-01-03T00:00:00.000Z",
            "good": "좋았다",
            "bad": "나빴다",
            "next": "다음엔 이렇게 살아야지"
        }
    }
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

