| 메소드 | 경로     | 짧은 설명                                                    |
| ------ | -------- | ------------------------------------------------------------ |
| POST    | /user/login | 사용자가 입력한 이메일과 비밀번호로 로그인을 진행합니다. |

## 요청 헤더

```http
Content-Type: application/json
```

## 요청 바디
| key      | 설명                                                         | 타입    |
| -------- | ------------------------------------------------------------ | ------- |
| email | 사용자 이메일 | String    |
| password | 사용자 비밀번호                                              | String |

```json
{
    "email": "kimwy1997@gmail.com",
    "password": "123456"
}
```

```json
{
    "email": "jhr@gmail.com",
    "password": "qwerty"
}
```
## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "로그인 성공",
    "data": {
        "id": 1,
        "name": "김우영",
        "email": "kimwy1997@gmail.com"
    }
}
```

### 실패

- 입력값에 NULL VALUE

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```

- 존재하지 않는 이메일, 맞지 않는 비밀번호 입력

```json
{
    "status": 400,
    "success": false,
    "message": "존재하지 않는 회원입니다."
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