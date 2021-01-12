
| 메소드 | 경로     | 짧은 설명                                      |
| ------ | -------- | ---------------------------------------------- |
| POST   | /reviews | 원하는 주차의 회고를 등록합니다 |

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

| key   | 설명                      | 타입   |
| ----- | ------------------------- | ------ |
| start | 해당 주차의 시작 날짜(0시0분0초)의 밀리세컨드 초 | long | 
| end   | 다음 주차의 시작 날짜의(0시0분0초) 밀리세컨드 초 | long | 
| now   | 회고 등록 날짜(0시0분0초)의 밀리세컨드 초  | long |
| subType | 등록하고자 하는 회고의 종류(잘한점: 1, 아쉬운점: 2, 마음가짐: 3) | Number |
| content | 등록하려는 회고 내용 | String |


```json
{
    "start": 1609632000000,
    "end": 1610150400000,
    "now": 1610072189117,
    "subType": 1,
    "content": "포모스트를 다운받아서 회고를 시작한 것!" 
}
```


## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "회고 등록 완료",
    "data": {
        "good": "포모스트를 다운받아서 회고를 시작한 것!",
        "bad": "이번 주에 너무 늦게 잤다.",
        "next": "나는 포모스트의 회고왕이 될거얌"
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