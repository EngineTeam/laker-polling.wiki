# Auth Endpoints document

## Endpoints

+ [GET]    - /user/auth
+ [POST]   - /user/auth

---

### [GET] - /user/auth
Returns the current authenticated user.

#### Parameters
| Parameter | Required? | Default | Description |
|-----------|-----------|---------|-------------|


#### Example
[GET] - http://{dns}/user/auth

#### Response
```json
{
  "status": "success",
  "data" : {
      "accessToken" : "ffff-fffffff-ffff-ffff",
      "user" : {
          "id" : 1,
          "first" : "James",
          "last" : "Late",
          "name" : "James Late",
          "email" : "james.late@oswego.edu",
          "imageUrl" : "http://...",
          "type" : "INSTRUCTOR"
      }
  }
}
```
---

### [POST] - /user/auth
Verifies an id_token and authenticates the associated user. 
If a success is received, you should redirect the user, if not, perform a signout with the 
google api and inform the user.


#### Parameters
| Parameter | Required? | Default | Description |
|-----------|-----------|---------|-------------|
|idToken    | yes       | null    | The id token received from google signin. |

#### Requests
| idToken | result |
|---------|--------|
|<b>✓</b>| Verifies the id token. If all checks are passed, a user is retrieved/created and authenticated.|

#### Example
[POST] - http://{dns}/user/auth

#### Response
```json
{
  "status": "success",
  "data" : {
    "accessToken" : "fffff"
  }
}
```
---