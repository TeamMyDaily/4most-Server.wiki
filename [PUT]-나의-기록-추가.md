
| 메소드 | 경로            | 짧은 설명                                                    |
| ------ | --------------- | ------------------------------------------------------------ |
| PUT   | /tasks | 한가지 키워드에 대하여 사용자가 작성한 기록을 등록합니다.|

## 뷰 캡처

<img src="https://github.com/TeamMyDaily/4most-Server/blob/dev/public/img/views/%EB%82%98%EC%9D%98%20%EA%B8%B0%EB%A1%9D_%EA%B8%B0%EB%A1%9D%EC%B6%94%EA%B0%80.jpg?raw=true" width="20%">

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
| totalKeywordId | 기록을 등록하고자 하는 키워드의 totalKeywordId | String | 숫자 | 2021-01-03 |
| title | 기록 제목 | String |-|-|
| detail | 기록에 대한 상세 설명 | String |-|-|
| satisfaction | 해당 주차의 키워드 중 원하는 것의 totalKeywordId | String |-|-|
| date | 해당 주차의 키워드 중 원하는 것의 totalKeywordId | String |-|-|

```json
{
    "totalKeywordId": "1",
    "title": "IT 기술에 관한 아티클 정리하기 ",
    "detail": "드라마 스타트업 따라잡기라는 글을 보고 AI의 미래에 대한 간단한 고찰을 할 수 있었다.이 글을 보고 AI 관련 글을 더 찾아보고 정리했다.",
    "satisfaction": 3,
    "date": "2021-01-03"
}
```
## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "테스크 생성 성공",
    "data": {
        "id": 10,
        "TotalKeywordId": 1,
        "title": "IT 기술에 관한 아티클 정리하기 ",
        "detail": "드라마 스타트업 따라잡기라는 글을 보고 AI의 미래에 대한 간단한 고찰을 할 수 있었다.이 글을 보고 AI 관련 글을 더 찾아보고 정리했다.",
        "satisfaction": 3,
        "date": "2021-01-03T00:00:00.000Z"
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