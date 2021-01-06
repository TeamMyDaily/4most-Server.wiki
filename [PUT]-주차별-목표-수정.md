
| 메소드 | 경로            | 짧은 설명                                                    |
| ------ | --------------- | ------------------------------------------------------------ |
| DELETE   | /goals/{goalId} | 사용자가 수정하고자 하는 목표를 수정하여 DB에 저장합니다. |

## 뷰 캡처

<img src="https://github.com/TeamMyDaily/4most-Server/blob/dev/public/img/views/%EB%AA%A9%ED%91%9C%EC%84%A4%EC%A0%95_%EC%88%98%EC%A0%95.jpg?raw=true" width="20%">

## 요청 헤더

```http
Content-Type: application/json
```

| key  | 설명             | 타입   | 비고     |
| ---- | ---------------- | ------ | -------- |
| jwt  | 사용자 인증 토큰 | String | not Null |

## 요청 바디

| key            | 설명                                             | 타입   | 형식 | 예시 |
| -------------- | ------------------------------------------------ | ------ | ---- | ---- |
| totalKeywordId | 해당 주차의 키워드 중 원하는 것의 totalKeywordId | String | 숫자 | 1    |

```json
{
    "goal": "블로그에 1개 이상 퍼블리싱 하기"
} 
```
## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "목표 수정 완료"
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