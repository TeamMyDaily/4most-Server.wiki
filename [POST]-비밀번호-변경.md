
| 메소드 | 경로            | 짧은 설명             |
| ------ | --------------- | --------------------- |
| POST   | /users/newPassword | 비밀번호를 변경합니다 |

## 뷰 캡처

<img src="https://raw.githubusercontent.com/TeamMyDaily/4most-Server/MyPage/public/img/views/%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8%EB%B3%80%EA%B2%BD%ED%99%95%EC%9D%B8.jpg" width="20%">

- 변경 완료 버튼을 누르면 통신

## 요청 헤더

```http
Content-Type: application/json
```

| key  | 설명             | 타입   | 비고     |
| ---- | ---------------- | ------ | -------- |
| jwt  | 사용자 인증 토큰 | String | not Null |

## 요청 바디

| key      | 설명            | 타입   |
| -------- | --------------- | ------ |
| password | 원래 비밀번호 | String |
| newPassword | 바꾸고자 하는 비밀번호 |String |



## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "비밀번호 변경 성공"
}
```

### 실패
- 비밀번호 불일치
```json
{
    "status": 400,
    "success": false,
    "message": "비밀번호가 일치하지 않습니다"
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