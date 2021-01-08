
| 메소드 | 경로            | 짧은 설명                                                    |
| ------ | --------------- | ------------------------------------------------------------ |
| DELETE   | /goals/{goalId} | 사용자가 삭제하고자 하는 목표를 DB에서 삭제합니다. |

## 뷰 캡처

<img src="https://github.com/TeamMyDaily/4most-Server/blob/dev/public/img/views/%EB%AA%A9%ED%91%9C%EC%84%A4%EC%A0%95_%EC%82%AD%EC%A0%9C.jpg?raw=true" width="20%">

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
    "message": "목표 삭제 완료"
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
- 삭제 실패

```json
{
    "status": 304,
    "success": false,
    "message": "목표 삭제 실패"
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