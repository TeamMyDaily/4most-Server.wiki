
| 메소드 | 경로     | 짧은 설명                                      |
| ------ | -------- | ---------------------------------------------- |
| POST   | /keywords/definition | 선택한 키워드에 대하여 사용자가 작성한 정의를 등록합니다. |

## 뷰 캡처
<img src="https://github.com/TeamMyDaily/4most-Server/blob/test/public/img/views/%ED%82%A4%EC%9B%8C%EB%93%9C_%ED%82%A4%EC%9B%8C%EB%93%9C%EC%A0%95%EC%9D%98.png?raw=true" width="20%">
<img src="https://github.com/TeamMyDaily/4most-Server/blob/test/public/img/views/%ED%82%A4%EC%9B%8C%EB%93%9C_%ED%82%A4%EC%9B%8C%EB%93%9C%20%EC%A0%95%EC%9D%98(2).png?raw=true" width="20%">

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
| name     | 키워드 이름                                                  | String  |
| definition | 키워드에 대한 정의                                           | String |

```json
{
   "name": "아웃풋",
   "definition": "아웃풋에 대한 정의"
}
```



## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "키워드 정의 등록 완료",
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
    "message": "서버 내부 오류"
}
```