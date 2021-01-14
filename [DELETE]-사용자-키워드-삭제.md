

| 메소드 | 경로      | 짧은 설명                                              |
| ------ | --------- | ------------------------------------------------------ |
| DELETE | /keywords | 사용자가 가지고 있는 키워드(TotalKeyword)를 삭제합니다 |

## 뷰 캡처

<img src="https://raw.githubusercontent.com/TeamMyDaily/4most-Server/38a4f1a651069bf93abf0d5a174b6cbb195648ae/public/img/wiki/delete_totalKeyword.svg" width="70%">



## 요청 헤더

```http
Content-Type: application/json
```

| key  | 설명             | 타입   | 비고     |
| ---- | ---------------- | ------ | -------- |
| jwt  | 사용자 인증 토큰 | String | not Null |

## 요청 바디

| key  | 설명        | 타입   |
| ---- | ----------- | ------ |
| totalKeywordId | 삭제할 키워드의 totalKeywordId | Integer |

```json
{
    "totalKeywordId": 1
}
```

## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "키워드 삭제 성공"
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
    "message": "키워드 삭제 실패"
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