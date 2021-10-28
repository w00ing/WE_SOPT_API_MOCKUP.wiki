| 메소드 | 경로     | 짧은 설명                                                    |
| ------ | -------- | ------------------------------------------------------------ |
| POST    | /user/signup | 사용자가 입력한 정보로 회원가입을 진행합니다. |

## 요청 헤더

```http
Content-Type: application/json
```

## 요청 바디
| key      | 설명                                                         | 타입    |
| -------- | ------------------------------------------------------------ | ------- |
| email | 사용자 이메일 | String    |
| name    | 사용자 이름 | String  |
| password | 사용자 비밀번호                                              | String |

```json
{
    "email": "kimwy1997@gmail.com",
    "name": "우영",
    "password": 123456
}
```
## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "회원 가입 성공",
    "data": {
        "id": 4,
        "name": "우영",
        "password": 123456,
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

- 이메일 중복

```json
{
    "status": 400,
    "success": false,
    "message": "이미 사용중인 이메일입니다."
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