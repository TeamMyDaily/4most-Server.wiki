
| 메소드 | 경로   | 짧은 설명                                                    |
| ------ | ------ | ------------------------------------------------------------ |
| POST  | /keywords/taskKeyword | 사용자가 가지고 있는 키워드 목록에서 선택한 키워드를 기록키워드로 등록합니다. |

## 뷰 캡처

<img src="https://raw.githubusercontent.com/TeamMyDaily/4most-Server/6bc37634471f3e5309b454ed1cef2c85fd16789f/public/img/wiki/post_mypageKeyword.svg" width="20%">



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
| totalKeywordId     | 기록키워드로 새롭게 등록하려는 키워드의 totalKeywordId       | Integer  |

```json
{
    "totalKeywordId": 141
}
```

## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "기록 키워드 설정 완료",
    "data": [
        {
            "id": 189,
            "TotalKeywordId": 71,
            "date": "2021-01-13T14:00:35.742Z"
        },
        {
            "id": 190,
            "TotalKeywordId": 72,
            "date": "2021-01-13T14:00:35.742Z"
        },
        {
            "id": 191,
            "TotalKeywordId": 73,
            "date": "2021-01-13T14:00:35.742Z"
        },
        {
            "id": 192,
            "TotalKeywordId": 141,
            "date": "2021-01-13T14:00:35.742Z"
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