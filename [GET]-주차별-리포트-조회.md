| 메소드 | 경로     | 짧은 설명                                                    |
| ------ | -------- | ------------------------------------------------------------ |
| GET    | /reports?start=start&end=end | 리포트 뷰의 주차별 데이터(키워드, 목표, 하루 기록)를 가져옵니다. |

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

| key   | 설명                    | 타입   |
| ----- | ----------------------- | ------ |
| start | 해당 주차의 시작 날짜의 밀리초 변환 값   | Long |
| end   | 다음 주차의 시작 날짜의 밀리초 변환 값 | Long |


## 응답 바디

### 성공
- 해당 주차의 기록이 존재하는 경우
```json
{
    "status": 200,
    "success": true,
    "data": {
        "keywordsExist": true,
        "result": {
            "열정": {
                "weekGoal": "열정가득하게 참여하기",
                "taskCnt": 1,
                "taskSatisAvg": "4.0"
            },
            "아웃풋": {
                "taskCnt": 4,
                "taskSatisAvg": "4.3"
            },
            "경청": {
                "weekGoal": "PM님 말씀하실때 가위춤 추지 않기",
                "taskCnt": 4,
                "taskSatisAvg": "3.8"
            }
        }
    }
}
```

- 해당 주차의 기록이 존재하지 않는 경우

```json
{
    "status": 200,
    "success": true,
    "data": {
        "keywordsExist": false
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