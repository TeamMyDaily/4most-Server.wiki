
| 메소드 | 경로   | 짧은 설명                                                    |
| ------ | ------ | ------------------------------------------------------------ |
| GET    | /keywords/taskKeyword | 로그인 돼있는 사용자가 현재 선택한 키워드 아이디와 이름을 우선 순위 순으로 가져옵니다. |

## 뷰 캡처

<img src="https://raw.githubusercontent.com/TeamMyDaily/4most-Server/Review/public/img/views/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80new.jpg" width="20%">



## 요청 헤더

```http
Content-Type: application/json
```

| key  | 설명             | 타입   | 비고     |
| ---- | ---------------- | ------ | -------- |
| jwt  | 사용자 인증 토큰 | String | not Null |



## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "마이페이지 기록키워드 조회 성공",
    "data": {
        "keywords": [
            {
                "totalKeywordId": 132,
                "name": "아웃풋"
            },
            {
                "totalKeywordId": 135,
                "name": "열정"
            },
            {
                "totalKeywordId": 134,
                "name": "선한영향력"
            },
            {
                "totalKeywordId": 133,
                "name": "경청"
            }
        ]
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