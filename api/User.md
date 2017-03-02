# User API Endpoints document
## Endpoints

+ [GET] - /api/user
+ [POST] - /api/user/auth

---
### [GET] - /api/user
Returns user data

#### Parameters
| Parameter | Required? | Default | Description |
|-----------|-----------|---------|-------------|
| accessToken    | Yes        | null    | The API key identify the user making the request |
| userId  | no       | null    | The user id to return data. |

#### Request
http://{dns}/api/user?accessToken=dedmfi2exG133xzejjuw82mx
#### Response
```json
{
"status": "success",
 "data" : {
     "accessToken" : "mmbbmfi2exG133xzejjuw82mx",
     "users" : [
         {
             "id" : 22,
             "first" : "Jeff",
             "last" : "Heisenberg",
             "name" : "Jeff Heisenberg",
             "imail" : "jheisen@oswego.edu",
             "imageUrl" : "https://placeholdit.imgix.net/~text?txtsize=33&txt=350%C3%97200&w=350&h=200",
             "type" : "student"
         }
     ]
 }
}
```
---
### [POST] - /api/user/auth
Verifies the integrity and validity of a given id token and the profile associated with it. Creates/updates
and returns a user if all check passed.

#### Parameters
| Parameter | Required? | Default | Description |
|-----------|-----------|---------|-------------|
| idToken    | Yes        | null    | The id token to verify and get profile information for. |

#### Request
http://{dns}/api/user?idToken=lgjglkmsfnjefnjsnfngsrnkjsnviwuhruiwnf92389u492hrih239rh239r

#### Response
```json
{
    "status" : "success",
    "data" : {
        "accessToken" : "mmbbmfi2exG133xzejjuw82mx",
        "user" : {
            "id" : 22,
             "first" : "Jeff",
             "last" : "Heisenberg",
             "name" : "Jeff Heisenberg",
             "imail" : "jheisen@oswego.edu",
             "imageUrl" : "https://placeholdit.imgix.net/~text?txtsize=33&txt=350%C3%97200&w=350&h=200",
             "type" : "student"
        }
    }
}
```