
| 메소드 | 경로            | 짧은 설명                                                    |
| ------ | --------------- | ------------------------------------------------------------ |
| POST   | /goals | 리포트 뷰의 키워드별 데이터 (목표, 목표 달성여부, 해당 키워드 기록 개수, 기록별 날짜, 기록별 만족도)를 가져옵니다. |

## 뷰 캡처

<img src="https://github.com/TeamMyDaily/4most-Server/blob/dev/public/img/views/%EB%AA%A9%ED%91%9C%EC%84%A4%EC%A0%95_%EC%B5%9C%EC%B4%88%20%EC%84%A4%EC%A0%95%20.png?raw=true" width="20%">

## 요청 헤더

```http
Content-Type: application/json
```

| key  | 설명             | 타입   | 비고     |
| ---- | ---------------- | ------ | -------- |
| jwt  | 사용자 인증 토큰 | String | not Null |



## 요청 바디

| key            | 설명                                             | 타입   | 형식 | 예시 |
| -------------- | ------------------------------------------------ | ------ | ---- | ---- |
| totalKeywordId | 해당 주차의 키워드 중 목표를 등록하고자 하는 것의 totalKeywordId | String | 숫자 | 1    |
| goal | 등록 할 목표 내용 | String |- | -   |

```json
{
    "totalKeywordId": "1",
    "goal" : "열정가득하게 참여하기"
} 
```
## 응답 바디

### 성공

```json
{
{
    "status": 200,
    "success": true,
    "message": "목표 추가 성공",
    "data": {
        "isGoalCompleted": false,
        "id": 15,
        "TotalKeywordId": "1",
        "goal": "열정가득하게 참여하기",
        "date": "2021-01-06T11:32:38.741Z"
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