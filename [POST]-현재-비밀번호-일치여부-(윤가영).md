
| 메소드 | 경로                   | 짧은 설명                                                    |
| ------ | ---------------------- | ------------------------------------------------------------ |
| POST    | /users/currentPassword | 입력한 비밀번호가 사용자의 원래 비밀번호와 일치하는지 확인합니다. |

## 뷰 캡처

<img src="https://github.com/TeamMyDaily/MyDaily_Server/blob/dev/public/img/views/%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8%20%EB%B3%80%EA%B2%BD_%ED%98%84%EC%9E%AC%EB%B3%80%ED%98%B8%ED%99%95%EC%9D%B8POST.jpg?raw=true" width="20%">



## 요청 헤더

```http
Content-Type: application/json
```

| key  | 설명             | 타입   | 비고     |
| ---- | ---------------- | ------ | -------- |
| jwt  | 사용자 인증 토큰 | String | not Null |

## 요청 바디

| key      | 설명            | 타입   | 비고 |
| -------- | --------------- | ------ | ---- |
| password | 입력한 비밀번호 | String |      |



## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "비밀번호 일치 여부 조회 성공",
    "data": {
        "isCorrect": true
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