
| 메소드 | 경로               | 짧은 설명                    |
| ------ | ------------------ | ---------------------------- |
| POST   | /keywords/new | 사용자가 추가하려는 키워드를 등록합니다. |

## 뷰 캡처

<img src="https://raw.githubusercontent.com/TeamMyDaily/4most-Server/38a4f1a651069bf93abf0d5a174b6cbb195648ae/public/img/wiki/createKeyword_post.svg" width="70%">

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
| name     | 추가하려는 키워드 단어                                              | String  |

```json
{
    "name": "멋"
}
```



## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "키워드 추가 완료",
    "data": {
        "keyword": "멋"
    }
}
```

### 실패
- 이미 존재하는 키워드인 경우
```json
{
    "status": 400,
    "success": false,
    "message": "이미 존재하는 키워드입니다."
}
```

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