# User API Endpoints document
## Endpoints

+ [POST] - /api/user/auth

---
### [POST] - /api/user/auth
Verifies the integrity and validity of a given id token and the profile associated with it. Creates/updates
and returns a user if all check passed.

#### Parameters
| Parameter | Required? | Default | Description |
|-----------|-----------|---------|-------------|
| id_token    | Yes        | null    | The id token to verify and get profile information for. |

#### Request
http://{dns}/api/user/auth?id_token=lgjglkmsfnjefnjsnfngsrnk89uh239rh239r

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