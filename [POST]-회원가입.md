| 메소드 | 경로     | 짧은 설명                                                    |
| ------ | -------- | ------------------------------------------------------------ |
| POST    | /users/signup | 사용자가 입력한 정보로 회원가입을 진행합니다. |

## 뷰 캡쳐

<img src="https://raw.githubusercontent.com/TeamMyDaily/4most-Server/38a4f1a651069bf93abf0d5a174b6cbb195648ae/public/img/wiki/signup_post.svg" width="50%">

## 요청 헤더

```http
Content-Type: application/json
```

## 요청 바디
| key      | 설명                                                         | 타입    |
| -------- | ------------------------------------------------------------ | ------- |
| email | 사용자 이메일 | String    |
| password    | 사용자 비밀번호                                                  | String  |
| passwordConfirm | 사용자 비밀번호 확인                                              | String |
| userName | 사용자 이름                                              | String |

```json
{
    "email": "hongildong@gmail.com",
    "password": "1234",
    "passwordConfirm": "1234",
    "userName": "홍길동"
}
```
## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "회원가입성공",
    "data": {
        "email": "hongildong@gmail.com",
        "userName": "홍길동"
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

- 이메일 중복

```json
{
    "status": 400,
    "success": false,
    "message": "이미 존재하는 이메일 입니다."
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