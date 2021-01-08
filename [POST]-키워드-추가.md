
| 메소드 | 경로               | 짧은 설명                    |
| ------ | ------------------ | ---------------------------- |
| POST   | /keywords/new | 사용자가 추가하려는 키워드를 등록합니다. |

## 뷰 캡처

<img src="https://github.com/TeamMyDaily/MyDaily_Server/blob/dev/public/img/views/%ED%82%A4%EC%9B%8C%EB%93%9C_%EC%B6%94%EA%B0%80.png?raw=true" width="20%">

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