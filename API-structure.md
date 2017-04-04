# API structure as of now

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