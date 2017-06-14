# API structure as of now
## USER RELATED
```
TYPE:GET /apis/users
```
returns list of all users


```
TYPE:GET /apis/users?username=USERNAME
```
returns details of user having username : USERNAME

```
TYPE:GET /apis/checkUser?[username|email]=PARAMETER
```
returns details of user having username/email : PARAMETER
does not support both

```
TYPE:POST /apis/userAuth

body{
  'username':USERNAME,
  'password':PASSWORD
}
```
returns user authentication data and has flag to identify

```
TYPE:PUT /apis/createUser

body{
  'username':USERNAME,
  'password':PASSWORD | null,
  'userType':['email'|[social:'gmail']]
  'userId':[TOKEN_SOCIAL]| email,
  'firstName':FIRSTNAME | NULL,
  'lastName' : LASTNAME | NULL

}
```
returns user if created or returns existing user if exists and has flag to identify

for a social login as gmail it requires the token that would be set the the email in case of email login
for social login password is not set

```
/apis/userSocialAuth
```
similar to createUser it creates a social user if not existing else returns the user
userId is a **MUST** for this

## USER ACTION RELATED
```
TYPE:POST /apis/createPost

body{
        'userId': USER_ID,
        'dateCreated': UTC_DATE_CREATED,
        'content': TEXT_CONTENT,
        'media': [ARRAY_OF_MEDIA_ITEM_URLS],
        'privacyFlag': PRIVACY_FLAG,
        'medium': MEDIUM
    }
```
creates a post for the given USER_ID with the following parameters given
PRIVACY_FLAG: indicates the level of privacy for the post is an integer value ranging in [0,1,2]


```
TYPE:POST /apis/getFriendData

body{
        'userFrom': USER_FROM,
        'userTo':USER_TO || '',
        'status': STATUS || '',
    }
```
returns info of (FRIENDS) of the user USER_FROM 
if USER_TO is provided then gets the specific users info
can use STATUS to get specific users who are currently [not friends, is friend, has not accepted friend request]

```
TYPE:GET /apis/getHomePosts

body{
        'userid':USER_ID
    }
```
returns post of the given user USER_ID and posts of any related USERS of USER_ID

```
TYPE:GET /apis/getPost

body{
        'postid':POST_ID
    }
```
returns post of the given POST_ID

```
TYPE:GET /apis/getUserPosts

body{
        'userid':USER_ID
    }
```
returns all posst of the given USER_ID

```
TYPE:POST /apis/getUserSuggestions

body{
        'userFrom':USER_ID
    }
```
gets all user suggestions (friends of friends) for the given USER_ID


```
TYPE:GET /apis/user/logout
```
logs out the current user

## USER INTERACTIONS RELATED

```
TYPE:POST /apis/sendFriendRequest

body{
  'userFrom':USERNAME,
  'userTo':USERNAME2
}
```
sends friend request between given users

```
TYPE:POST /apis/unFriend

body{
  'userFrom':USERNAME,
  'userTo':USERNAME2
}
```

unfriends given users

```
TYPE:POST /apis/acceptFriendRequest

body{
  'userFrom':USERNAME,
  'userTo':USERNAME2
}
```

accepts friend request if exists between given users

```
TYPE:POST /apis/cancelRequest

body{
  'userFrom':USERNAME,
  'userTo':USERNAME2
}
```
cancels friend request if exists between given users

## OTHERS/GENERIC
```
TYPE:POST MULTIPART /apis/uploadBlob

create new formData obj and append the files to that and post
```
returns array of files that were uploaded to AWS with their path
