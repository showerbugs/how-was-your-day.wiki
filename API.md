## GET /teams/{teamId}

### RequestParameter
* none


### Response
```json:raw
{ 
    success: true,
    data: {
        team: {
            id: 33441123231,
            name: "shower bugs",
            description: "For developer" ,
            thumnailImageUrl: "https://avatars1.githubusercontent.com/u/23075082?v=3&s=200",
            userIds: [1,2,3],
            ownerId: 1,
            createdAt: "2017-01-01 HH:mm:ss",
            updatedAt: "2017-01-01 HH:mm:ss"
        },
     
        //if array.
        teams: [{
               
       
        }],
        count: 20
    }
}
```

## POST /teams
### Request
```
[{
    name: "shower bugs",
    description: "For developer" ,
    thumnailImageUrl: "https://avatars1.githubusercontent.com/u/23075082?v=3&s=200",
    userEmails: [vnthf1@naver.com, nyagg@naver.com, qudot@gmail.com]
}]
```

### Response
```json:raw
{ 
    success: true or false,
    error: {
        code: 123.
        message: "null point exception"
    },
    data: {}
}
```

## PUT /teams/{teamId}
### Request
```
{
    name: "shower bugs",
    description: "For developer" ,
    thumnailImageUrl: "https://avatars1.githubusercontent.com/u/23075082?v=3&s=200"
}
```
### Response
```json:raw
{ 
    success: true or false,
    error: {
        code: 123.
        message: "null point exception"
    },
    data: {}
}
```

## DELETE /teams/{teamId}


## GET /teams/{teamId}/stories/{storyId}

### RequestParameter
```
pageSize: 20,
page: 2,
userId: "123213213",
startedAt: "2017-01-01 HH:mm:ss",
endedAt: "2017-01-02 HH:mm:ss",
hasStatisticCount: true 
```
### Response
```json:raw
{ 
    success: true,
    data: {
        stories: [{
            id: "12312312312312",
            content: "오늘 하루는 정말 즐거운 협업이었습니다. TDD의 위대함을 느낄 수 있었죠",
            createdAt: "2017-01-01 HH:mm:ss",
            updatedAt: "2017-01-01 HH:mm:ss",
            user: {
                id: "123213123123",
                thumnailImageUrl: "https://gravatar.com/awefawef",
                name: "호우",    
            }
        }],
        count: 50,
        statisticCount: {
            myStoryCount: 15,
            dailyCount: 20    
        }
    }
}
```

## POST /teams/{teamId}/stories

### Request
```
[{
    content: "오늘 하루는 정말 즐거운 협업이었습니다. TDD의 위대함을 느낄 수 있었죠"
}]
```
### Response
```json:raw
{ 
    success: true or false,
    error: {
        code: 123.
        message: "null point exception"
    },
    data: {}
}
```

## PUT /teams/{teamId}/stories/{storyId}


## DELETE /teams/{teamId}/stories/{storyId}

# TEAMUSERS
## GET /team/{teamId}/users

```json:raw
{ 
    success: true,
    data: {
        users: [{
            id: "123213123123",
            email: "vnthf1@naver.com",
            teams: [{
                teamId: 213213123,
                permission: "owner",
                thumnailImageUrl: "https://gravatar.com/awefawef",
                name: "호우",
                joinedAt: "123213321",
            }]            
        }, {
            id: "2222222",
            email: "nyagg@naver.com",
            teams: [{
                teamId: 213213123,
                permission: "owner",
                thumnailImageUrl: "https://gravatar.com/awefawef",
                name: "법근",
                joinedAt: "123213321",
            }]     
        }]
    }
}
```

## POST /team/{teamId}/users
### Request
```
[{
    userEmails: wefwe@wef.wef
}]
```
### Response
```json:raw
{ 
    success: true or false,
    error: {
        code: 123.
        message: "null point exception"
    },
    data: {}
}
```

## PUT /team/{teamId}/users/{userId}
### Request
```
[{
    userEmails: wefwe@wef.wef
}]
```
### Response
```json:raw
{ 
    success: true or false,
    error: {
        message: "null point exception"
    },
    data: {}
}
```

# USERS

## GET /users/{userId}
### RequestParameter
userId: long or 'me'
```
teamId: teamId
```
### Response
```json:raw
{ 
    success: true,
    data: {
        users: [{
            id: "123213123123",
            email: "vnthf1@naver.com",
            teams: [{
                teamId: 213213123,
                permission: "owner",
                thumnailImageUrl: "https://gravatar.com/awefawef",
                name: "호우",
                joinedAt: "123213321",
            }]            
        }, {
            id: "2222222",
            email: "nyagg@naver.com",
            teams: [{
                teamId: 213213123,
                permission: "owner",
                thumnailImageUrl: "https://gravatar.com/awefawef",
                name: "법근",
                joinedAt: "123213321",
            }]     
        }]
    }
}
```

## POST /users/
### Request

```
[{
    email: "213123@213.123",
    name: "이름이름"
    password: "222222",
    passwordRepeat: "222222"   
}]
```

### Response

``` json:raw
{ 
    success: true or false,
    error: {
        message: "null point exception"
    },
    data: {}
}
```

## PUT /users/{userId}

## POST /users/signin

### Request

``` json:raw
{
    email: "my@email.com",
    password: "password"
}
```

### Response
```json:raw
{ 
    success: true or false,
    error: {
        message: "no such user"
    },
    data: {}
}
```

## DELETE /users/signout

### Request

### Response

```json:raw
{ 
    success: true or false,
    error: {
        message: "no such user"
    },
    data: {}
}
```