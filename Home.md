# 닌자 프로젝트

## 1. 기능 명세
### 목표 기능

1. 로그인.
2. 마우스로 위젯 크기 조절.
3. 로그인 시 기존 위젯 크기 설정이 그대로 적용.

### 프론트엔드 할 일

1. 회원가입, 로그인, 로그아웃
2. 위젯 생성
3. 위젯 크기 조절
4. 위젯 설정 데이터 받아서 화면에 표현.

### 백엔드 할 일

1. 회원가입, 로그인, 로그아웃
2. 프로트로부터 위젯 설정 정보 받아서 DB에 저장.
3. 프론트로에게 위젯 설정 정보 전달.
## 2. API 명세

### 로그인 POST /user/login
```json
{
	"email": "exam@gmail.com",
	"password": "1234"
}
```
```json
{
	"status": 200,
	"log": "OK"
}
```
### 회원가입 POST /user/signup

```json
{
	"email": "exam@gmail.com",
	"password": "1234"
}
```

```json
{
	"status": 200,
	"log": "OK"
}
```

### 위젯 정보 요청 GET /user/{email}/widgets
```json
{
        "status": 200,
	"log": "OK",
        "datalist": [
        {
             "name": "widget1",
             "x": 0,
             "y": 0,
             "w": 2,
             "h": 2
        },
        {
             "name": "widget2",
             "x": 0,
             "y": 0,
             "w": 2,
             "h": 2
        }
      ]
}
```
### 위젯 정보 서버에 보내기 PATCH /user/{email}/widgets

```json
[
    {
      "name": "widget1",
      "x": 0,
      "y": 0,
      "w": 1,
      "h": 1
    },
    {
      "name": "widget2",
      "x": 0,
      "y": 0,
      "w": 2,
      "h": 2
    }
]
```

```json
{
	"status": 200,
	"log": "OK"
}
```
### 위젯 추가 POST /user/widgets

```json
[
    {
        "name" : "new1"
    },
    {
        "name" : "new2"
    }
]
```
### GET /market 마켓의 위젯 목록 받아오기

```json
{
        "status": "200",
        "log": "OK"
	"datalist" : [
                 { 
		         "name": "widget1"
	         },
	         {
		         "name": "widget2"
	         }
        ] 
}
```

### POST /market 마켓에 위젯 추가하기.
```json
{ 
	"name": "widget1"
}
```

```json
{
	"status": 200,
	"log": "OK"
}
```

## 3. ERD
[ERD Cloud](https://www.erdcloud.com/d/RZR5mecJkXTbhR2oM)