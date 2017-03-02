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
| apiKey    | Yes        | null    | The API key to associate this query with. |
| userId  | no       | null    | The user id to return data. |

#### Request
http://{dns}/api/user?apiKey=dedmfi2exG133xzejjuw82mx
#### Response
```json
{
"status": "success",
 "data" : {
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