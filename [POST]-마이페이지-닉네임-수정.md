
| 메소드 | 경로            | 짧은 설명                   |
| ------ | --------------- | --------------------------- |
| POST   | /users/nickname | 사용자 닉네임을 변경합니다. |

## 뷰 캡처

- 추가 예정



## 요청 헤더

```http
Content-Type: application/json
```

| key  | 설명             | 타입   | 비고     |
| ---- | ---------------- | ------ | -------- |
| jwt  | 사용자 인증 토큰 | String | not Null |



## 요청 파라미터

| key      | 설명              | 타입   | 예시           |
| -------- | ----------------- | ------ | -------------- |
| nickname | 변경하려는 닉네임 | String | "새로운닉네임" |




## 응답 바디

### 성공

- 사용자가 이미 키워드 정의를 등록한 경우

```json
{
    "status": 200,
    "success": true,
    "message": "닉네임 변경 성공",
    "data": {
        "newName": "새로운닉네임"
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

