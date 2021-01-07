
| 메소드 | 경로            | 짧은 설명                                                    |
| ------ | --------------- | ------------------------------------------------------------ |
| PUT   | /goals/completion/{goalId} | 사용자가 선택한 목표의 달성여부를 변경합니다. |

## 뷰 캡처

<img src="?raw=true" width="20%">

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
    "message": "목표 달성여부 변경 성공"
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
- 변경되지 않은 경우
```json
{
    "status": 304,
    "success": false,
    "message": "목표 달성여부 설정 실패"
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