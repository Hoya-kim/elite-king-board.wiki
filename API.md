## 🧐 회원 가입 - `/members/sign-up` `POST`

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
201 Created
Location: /members/{memberId}
{
   nickname
   email
   joinedAt
   role
}
```