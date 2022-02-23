# 🔑 변경중 !!!!!!!! - 사용하지 말것.

### 🧐 회원 가입  요청 - `/accounts/sign-up` `POST`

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


### 🧐 회원 가입 인증 메일 - `/members/authentication-mail/?email=${email}&token=${token}` `GET`

### Response
```java
201 Created
Location: /members/{memberId}
{
   {
      String nickname
      String email
      LocalDateTime joinedAt //yyyy-MM-dd'T'HH:mm:ss
      String role
   },
   // JWT Token
}
```