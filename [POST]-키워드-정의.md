
| 메소드 | 경로     | 짧은 설명                                      |
| ------ | -------- | ---------------------------------------------- |
| POST   | /keywords/definition | 선택한 키워드에 대하여 사용자가 작성한 정의를 저장합니다. |

## 뷰 캡처

<img src="https://github.com/TeamMyDaily/MyDaily_Server/blob/dev/public/img/views/%ED%8F%89%EA%B0%80%EB%B0%8F%20%ED%9A%8C%EA%B3%A0_%ED%9A%8C%EA%B3%A0POST.jpg?raw=true" width="20%">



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
| keywords | 각각의 키워드이름과 원하는 정의를 프로퍼티로 가지는 객체를 원소로 갖는 배열 | 배열    |
| name     | 키워드 이름                                                  | String  |
| definition | 키워드에 대한 정의                                           | String |

```json
{
    "keywords": [
        {
            "name": "아웃풋",
            "definition": "아웃풋에 대한 정의"
        },
        {
            "name": "열정",
            "definition": "열정에 대한 정의"
        },
        {
            "name": "선한영향력",
            "definition": "선한영향력에 대한 정의"
        },
        {
            "name": "경청",
            "definition": "경청에 대한 정의"
        }
    ]
```



## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "키워드 정의 완료",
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