
| 메소드 | 경로               | 짧은 설명                    |
| ------ | ------------------ | ---------------------------- |
| POST   | /keywords/priority | 키워드 우선순위를 등록(수정)합니다. |

## 뷰 캡처

<img src="https://github.com/TeamMyDaily/MyDaily_Server/blob/dev/public/img/views/%ED%82%A4%EC%9B%8C%EB%93%9C_%EC%9A%B0%EC%84%A0%EC%88%9C%EC%9C%84%20%EC%84%A4%EC%A0%95.png" width="20%">
<img src="https://github.com/TeamMyDaily/MyDaily_Server/blob/dev/public/img/views/%ED%82%A4%EC%9B%8C%EB%93%9C%EC%88%98%EC%A0%95GET.jpg?raw=true" width="20%">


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
| keywords | 각각의 키워드이름과 원하는 우선순위를 프로퍼티로 가지는 객체를 원소로 갖는 배열 | 배열    |
| name     | 키워드 이름                                                  | String  |
| priority | 원하는 우선순위                                              | Integer |

```json
{
	"keywords": [
        {
            "name": "아웃풋",
            "priority": 1
        },
        {
            "name": "열정",
            "priority": 2
        },
        {
            "name": "선한영향력",
            "priority": 3
        },
        {
            "name": "경청",
            "priority": 4
        }
    ]	
}
```



## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "키워드 우선순위 변경 성공"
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