
| 메소드 | 경로            | 짧은 설명                                                    |
| ------ | --------------- | ------------------------------------------------------------ |
| PUT   | /tasks/{taskId} | 사용자가 삭제하고자 하는 기록를 DB에서 삭제합니다. |

## 뷰 캡처

<img src="?raw=true" width="20%">

## 요청 헤더

```http
Content-Type: application/json
```

| key  | 설명             | 타입   | 비고     |
| ---- | ---------------- | ------ | -------- |
| jwt  | 사용자 인증 토큰 | String | not Null |

## 요청 바디

| key            | 설명                                             | 타입   |형식     | 예시       |
| -------------- | ------------------------------------------------ | ------ |-------- | ---------- |
| totalKeywordId | 기록을 등록하고자 하는 키워드의 totalKeywordId | String | 숫자 | 1 |
| title | 기록 제목 | String |-|-|
| detail | 기록에 대한 상세 설명 | String |-|-|
| satisfaction | 기록에 대한 만족도 | String |-|-|

```json
{
    "totalKeywordId": "1",
    "title": "IT 기술에 관한 아티클 정리하기 ",
    "detail": "드라마 스타트업 따라잡기라는 글을 보고 AI의 미래에 대한 간단한 고찰을 할 수 있었다.이 글을 보고 AI 관련 글을 더 찾아보고 정리했다.",
    "satisfaction": 3,
}
```

## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "기록 수정 완료"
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