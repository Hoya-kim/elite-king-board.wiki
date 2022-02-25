### 🧐 회원 가입  요청 
`/accounts/sign-up` `POST`

### Request
```
@Pattern(regexp = "([가-힣a-zA-Z0-9_]{3,15}$)")
nickname;

@Length(min = 8, max = 30)
password;

@Pattern(regexp = ".+@11stcorp.com$")
email;
```
### Response
```
200 ok
```

`형식이 맞지 않을 경우 400 Bad Request`
> 추후에 각각의 예외처리가 필요하다면 변경


### 🧐 회원 가입 인증 메일
`/members/authentication-mail/?email=${email}&token=${token}` `GET`

### Response
```java
201 Created
Location: /accounts/{accountsId}
{
   {
      String nickname
      String email
      LocalDateTime joinedAt //yyyy-MM-dd'T'HH:mm:ss
      String role
   },
}
```

### 🧐 로그인
`/login` `POST`
### Request
```java
{
   email: ${email},
   password: ${password}
}
```

### Response
```java
200 ok
Authorization: Bearer ${jwtToken}
{
   "accountId": ${id}
   "nickname": ${nickname}
}
```
💡 Bearer뒤에 공백 있어야함 주의!


### 🧐 로그아웃
`/logout` `GET` `POST`
###Respone

`200 ok`