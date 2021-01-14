

| 메소드 | 경로   | 짧은 설명               |
| ------ | ------ | ----------------------- |
| DELETE | /users | 회원 정보를 삭제합니다. |

## 뷰 캡처

<img src="https://raw.githubusercontent.com/TeamMyDaily/4most-Server/38a4f1a651069bf93abf0d5a174b6cbb195648ae/public/img/wiki/delete_user.svg" width="20%">



## 요청 헤더

```http
Content-Type: application/json
```

| key  | 설명             | 타입   | 비고     |
| ---- | ---------------- | ------ | -------- |
| jwt  | 사용자 인증 토큰 | String | not Null |

## 요청 바디

| key      | 설명     | 타입   |
| -------- | -------- | ------ |
| password | 비밀번호 | String |

## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "회원 탈퇴 성공"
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