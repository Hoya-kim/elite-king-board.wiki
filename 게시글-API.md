## 게시글 조회 API 

### 🚧 `/articles GET` : 전체 게시글을 조회한다.
```
{
    "result": {
        "data": [
            {
                "createdAt": "2022-02-25T02:04:13.456629",
                "createdBy": "name",
                "modifiedAt": "2022-02-25T02:04:13.456629",
                "modifiedBy": "name",
                "id": 13,
                "title": "hihi",
                "content": "good",
                "viewCount": 2,
                "likeCount": 3,
                "account": {
                    "id": 4,
                    "nickname": "hi",
                    "email": "12345@gmail.com",
                    "role": "USER",
                    "createdAt": "2022-02-24T22:06:46.072293"
                },
                "articleComments": [],
                "articleHashTags": []
            }
        ]
    }
}

```
## 게시글 추가 API 
### 🚧 `/articles POST` : 게시글을 추가한다. 회원 ID가 존재해야 성공할 수 있다. 
```
- 성공 시 
{
    "result": {
        "id": 14
    }
}

- 실패 시
{
    "result": "FAIL",
    "reason": "게시글을 추가할 수 없습니다."
}
```
## 단일 게시글 조회 API 
### 🚧 `/articles/{id}/ GET` : 단일 게시글을 조회한다.
```
- 성공 시
{
    "result": {
        "id": 13,
        "title": "hihi",
        "content": "good",
        "view_count": 2,
        "like_count": 3,
        "created_at": "2022-02-25T02:04:13.456629",
        "created_by": "name",
        "modified_at": "2022-02-25T02:04:13.456629",
        "modified_by": "name"
    }
}

- 실패 시
{
   response.put("result", "FAIL");
   response.put("reason", "딘일 게시글 조회에 실패했습니다.");
}
```
## 단일 게시글 수정 API 
### 🚧 `/articles/{id}/ PUT(PATCH)` : 
```
- 성공 시 
{
    "result": {
        "id": 14,
        "title": "hih1",
        "content": "good",
        "view_count": 2,
        "like_count": 3,
        "created_at": "2022-02-25T02:18:33.610426",
        "created_by": "name",
        "modified_at": "2022-02-25T02:19:26.711378",
        "modified_by": "name"
    }
}

- 실패 시
{
    "result": "FAIL",
    "reason": "단일 게시글을 수정할 수 없습니다."
}

```
## 단일 게시글 삭제 API 
### 🚧 `/articles/{id}/ DELETE` : 게시글을 삭제한다.
```
- 성공 시
{
    "result": "SUCCESS"
}

- 실패 시 
{
    "result": "FAIL",
    "reason": "일치하는 회원 정보가 없습니다. 사용자 ID를 확인해주세요."
}
```