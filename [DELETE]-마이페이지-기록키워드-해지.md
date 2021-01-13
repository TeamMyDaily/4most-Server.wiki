
| 메소드 | 경로   | 짧은 설명                                                    |
| ------ | ------ | ------------------------------------------------------------ |
| DELETE  | /keywords/taskKeyword | 사용자가 가지고 있는 기록 키워드 중에서 선택한 기록키워드를 삭제합니다. |

## 뷰 캡처

<img src="https://github.com/TeamMyDaily/4most-Server/blob/test/public/img/views/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80_%EA%B8%B0%EB%A1%9D%ED%82%A4%EC%9B%8C%EB%93%9C%20%ED%95%B4%EC%A0%9C.jpg?raw=true" width="20%">



## 요청 헤더

```http
Content-Type: application/json
```

| key  | 설명             | 타입   | 비고     |
| ---- | ---------------- | ------ | -------- |
| jwt  | 사용자 인증 토큰 | String | not Null |

## 요청 바디

| key      | 설명                                                         | 타입    |
| -------- | ------------------------------------------------------------ | ------- |
| totalKeywordId     | 기록 키워드 해지를 원하는 키워드의 totalKeywordId       | Integer  |

```json
{
    "totalKeywordId": 70
}
```

## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "기록 키워드 해지 완료"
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
- 삭제 되지 않은 경우
```json
{
    "status": 304,
    "success": false,
    "message": "기록 키워드 해지 실패"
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