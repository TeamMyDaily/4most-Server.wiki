
| 메소드 | 경로                   | 짧은 설명                                                    |
| ------ | ---------------------- | ------------------------------------------------------------ |
| POST    | /users/password | 입력한 비밀번호가 사용자의 원래 비밀번호와 일치하는지 확인합니다. |

## 뷰 캡처

<img src="https://raw.githubusercontent.com/TeamMyDaily/4most-Server/MyPage/public/img/views/%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8%EB%B3%80%EA%B2%BD%ED%99%95%EC%9D%B8.jpg" width="20%">

- 확인 버튼을 눌렀을 때 통신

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
- 비밀번호가 일치할 경우

```json
{
    "status": 200,
    "success": true,
    "message": "비밀번호가 일치합니다.",
    "data": {
        "isCorrect": true
    }
}
```

- 비밀번호가 일치하지 않을 경우
```json
{
    "status": 200,
    "success": true,
    "message": "비밀번호가 일치하지 않습니다",
    "data": {
        "isCorrect": false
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