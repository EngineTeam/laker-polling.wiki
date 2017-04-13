# User API Endpoints document
## Endpoints

##### User
+ [GET] - /api/user
+ [POST] - /api/user


##### User - Role
+ [GET]    - /api/user/role
+ [PUT]   - /api/user/role
---

## User
---

### [GET] - /api/user
Searches for a user.

#### Parameters
| Parameter | Default | Role Required | Description |
|-----------|---------|---------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request. |
| first_name | null | <b>Instructor</b> | The first name of the user to search for. |
| last_name | null | <b>Instructor</b> | The last name of the user to search for. |
| email | null | <b>Instructor</b> | The email to identify a user by. |

#### Requests
| access_token | first_name | last_name | email | result |
|--------------|------------|-----------|-------|--------|
| <b>✓</b> | <b>?</b> | <b>?</b> | <b>?</b> | Returns a list of users found by the given filter parameters. |

#### Example
[GET] - http://{dns}/api/user?access_token=ffff&first_name=James

#### Response
```json
{
    "success" : true,
    "data" : {
        "accessToken" : "ffff",
        "users" : [
            {
                "id" : 1,
                "first" : "James",
                "last" : "Late",
                "name" : "James Late",
                "email" : "james.late@oswego.edu",
                "imageUrl" : "http://...",
                "type" : "INSTRUCTOR",
                "master" : "INSTRUCTOR"
            }
        ]
    }
}
```
---

### [POST] - /api/user
Creates a user.

#### Parameters
| Parameter | Default | Role Required | Description |
|-----------|---------|---------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request. |
| email | null | <b>Instructor</b> | The email to create the user with. |
| role | STUDENT | <b>Instructor</b> | The role to give to the user. |

#### Requests
| access_token | email | role | result |
|--------------|-------|------|--------|
| <b>✓</b> | <b>✓</b> | <b>x</b> | Creates a user identified by the provided email. |
| <b>✓</b> | <b>✓</b> | <b>✓</b> | Creates a user with the email and role. |

#### Example
[POST] - http://{dns}/api/user?access_token=ffff&email=john.doe@oswego.edu

#### Response
```json
{
    "success" : true,
    "data" : {
        "accessToken" : "ffff",
        "user" : {
            "id" : 1,
            "first" : null,
            "last" : null,
            "name" : null,
            "email" : "john.doe@oswego.edu",
            "imageUrl" : "http://...",
            "type" : "STUDENT",
            "master" : "STUDENT"
        }
    }
}
```

---

## User - Role
---

### [GET] - /api/user/role
Returns role data for a user.

#### Parameters
| Parameter | Default | Role Required | Description |
|-----------|---------|---------------|-------------|
| access_token | null | <b>Instructor</b>, <b>Student</b> |The access token of the user making the request. |
| user_id | null | <b>Instructor</b> | Id of a user to search for.|

#### Requests
| access_token | user_id | result |
|--------------|---------|--------|
| <b>✓</b> | <b>x</b> | Returns role data for the user identified by the access token. |
| <b>✓</b> | <b>✓</b> | Finds and returns role data for the user identified by the user_id |

#### Example
[GET] - http://{dns}/api/user/role?access_token=fff

#### Response 
```json
{
  "success" : true,
  "data" : {
      "accessToken" : "fff",
      "role" : {
          "current" : "STUDENT",
          "master" : "STUDENT"
      }
  }
}
```
---

### [PUT] - /api/user/role
Updates role data for a user.

#### Parameters
| Parameter | Default | Role Required | Description |
|-----------|---------|---------------|-------------|
| access_token | null | <b>Instructor</b>, <b>Student</b> | The access token of the user making the request. |
| current | null | <b>Instructor</b>, <b>Student</b> | The update value for the currently set role. |
| master | null | <b>Instructor</b> | The update value for the user's master role. |
| user_id | null | <b>Instructor</b> | The id of the user whose role is to be updated. |

#### Requests
| access_token | current | master | user_id | result |
|--------------|---------|--------|---------|--------|
| <b>✓</b> | <b>✓</b> | <b>x</b> | <b>x</b> | Updates the current role for the user identified by the <i>access_token</i>. Request will be rejected if <i>master</i> role for user isn't higher than current. |
| <b>✓</b> | <b>x</b> | <b>✓</b> | <b>✓</b> | Updates the master role for a user. The user identified <i>access_token</i> must have an elevated role. |

#### Example
[PUT] - http://{dns}/api/user/role?access_token=fff&user_id=111&master=INSTRUCTOR

#### Response
```json
{
  "success" : true,
  "data" : {
      "accessToken" : "dddd",
      "user" : {
          "id" : 1,
          "first" : "James",
          "last" : "FashionablyLate",
          "name" : "James FashionablyLate",
          "email" : "james.fashionably@oswego.edu",
          "imageUrl" : "http://...",
          "type" : "STUDENT",
          "master" : "INSTRUCTOR"
      }
  }
}
```
---
