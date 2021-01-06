## [GET] 리포트 조회 (윤가영)

| 메소드 | 경로     | 짧은 설명                                                    |
| ------ | -------- | ------------------------------------------------------------ |
| GET    | /reports | 리포트 뷰의 주차별 데이터(키워드, 목표, 하루 기록)를 가져옵니다. |

## 뷰 캡쳐

<img src="https://github.com/TeamMyDaily/MyDaily_Server/blob/dev/public/img/views/%ED%8F%89%EA%B0%80%20%EB%B0%8F%20%ED%9A%8C%EA%B3%A0_%ED%8F%89%EA%B0%80.jpg?raw=true" width="20%">

## 요청 헤더

```http
Content-Type: application/json
```

| key  | 설명             | 타입   | 비고     |
| ---- | ---------------- | ------ | -------- |
| jwt  | 사용자 인증 토큰 | String | not Null |

## 요청 쿼리

| key   | 설명                    | 타입   | 형식     | 예시     |
| ----- | ----------------------- | ------ | -------- | -------- |
| start | 해당 주차의 시작 날짜   | String | 년-월-일 | 2021-01-01 |
| end   | 해당 주차의 마지막 날짜 | String | 년-월-일 | 2021-01-03 |

## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "data": [
        {
            "keywordName": "열정",
            "weekGoal": "유노윤호 영상보고 감상문 쓰기",
            "taskCnt": 1,
            "taskSatisAvg": "4.0"
        },
        {
            "keywordName": "선한영향력",
            "weekGoal": "거짓말치지 않고 선하게 살기",
            "taskCnt": 3,
            "taskSatisAvg": "3.0"
        },
        {
            "keywordName": "경청",
            "weekGoal": "PM님 말씀하실 때 가위춤추지 않기",
            "taskCnt": 1,
            "taskSatisAvg": "5.0"
        },
        {
            "keywordName": "아웃풋",
            "weekGoal": "블로그 포스트 1개 이상 퍼블리싱하기",
            "taskCnt": 2,
            "taskSatisAvg": "4.0"
        }
    ]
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