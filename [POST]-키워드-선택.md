
| 메소드 | 경로     | 짧은 설명                                      |
| ------ | -------- | ---------------------------------------------- |
| POST   | /keywords | 사용자가 선택한 키워드들을 DB에 저장합니다. |

## 뷰 캡처
<img src="https://github.com/TeamMyDaily/MyDaily_Server/blob/dev/public/img/views/%ED%82%A4%EC%9B%8C%EB%93%9C_%ED%82%A4%EC%9B%8C%EB%93%9C%EC%84%A0%ED%83%9D.png?raw=true" width="20%">

## 요청 헤더

```http
Content-Type: application/json
```

| key  | 설명             | 타입   | 비고     |
| ---- | ---------------- | ------ | -------- |
| jwt  | 사용자 인증 토큰 | String | not Null |



## 요청 바디
| key      | 설명                                                         | 타입    |
| -------- | ------------------------------------------------------------ | ------- |
| keywords | 선택한 키워드들을 담고있는 배열 | 배열    |

```json
{
    "keywords": ["열정", "선한영향력", "아웃풋", "경청"]
}
```
## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "키워드 설정 완료",
    "data": [
        {
            "priority": -1,
            "date": "2021-01-06T08:28:09.793Z",
            "id": 9,
            "TotalKeywordId": 18
        },
        {
            "priority": -1,
            "date": "2021-01-06T08:28:09.793Z",
            "id": 10,
            "TotalKeywordId": 19
        },
        {
            "priority": -1,
            "date": "2021-01-06T08:28:09.793Z",
            "id": 11,
            "TotalKeywordId": 20
        },
        {
            "priority": -1,
            "date": "2021-01-06T08:28:09.793Z",
            "id": 12,
            "TotalKeywordId": 21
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
- 선택된 키워드 없는 경우
```json
{
    "status": 400,
    "success": false,
    "message": "선택된 키워드가 없습니다"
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