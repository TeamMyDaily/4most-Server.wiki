
| 메소드 | 경로                 | 짧은 설명                   |
| ------ | -------------------- | --------------------------- |
| GET    | /keywords/definition | 키워드의 정의를 보여줍니다. |

## 뷰 캡처

<img src="https://raw.githubusercontent.com/TeamMyDaily/4most-Server/6df089236e90607ccb4a48ba81a7844478b3083d/public/img/wiki/get_keywordDefinition.svg" width="50%">



## 요청 헤더

```http
Content-Type: application/json
```

| key  | 설명             | 타입   | 비고     |
| ---- | ---------------- | ------ | -------- |
| jwt  | 사용자 인증 토큰 | String | not Null |



## 요청 파라미터

| key            | 설명                                   | 타입   | 예시 |
| -------------- | -------------------------------------- | ------ | ---- |
| totalKeywordId | 조회하고자하는 키워드의 totalKeywordId | Number | 1    |





## 응답 바디

### 성공

- 사용자가 이미 키워드 정의를 등록한 경우

```json
{
    "status": 200,
    "success": true,
    "message": "키워드 정의 조회 성공",
    "data": {
        "isWritten": true,
        "name": "아웃풋",
        "definition": "결과물 없이는 아무런 것도 인정 받지 못한다. 일을 함에 있어서 성과를 낼 수 있는 사람이 되는 것이 중요하다. 그 결과물의 키워드를 아웃풋으로 정해야지"
    }
}
```

- 사용자가 이전에 키워드 정의를 등록하지 않았을 경우: 빈 문자열

```json
{
    "status": 200,
    "success": true,
    "message": "키워드 정의 조회 성공",
    "data": {
        "isWritten": false,
        "name": "아웃풋",
        "definition": ""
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

