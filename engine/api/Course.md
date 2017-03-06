# Course API Endpoints document
## Endpoints

+ [GET]    - /api/course
+ [PUT]    - /api/course
+ [POST]   - /api/course
+ [DELETE] - /api/course

---

### [GET] - /api/course
Returns course data.

#### Parameters
| Parameter | Required? | Default |Role Required| Description |
|-----------|-----------|---------|-------------|-------------|
| access_token    | Yes        | null    | * | The access token of the user making the request.s| <!--End row-->
| user_id | no | null | <b>Instructor</b>, <b>Admin</b> | A user id to filter the dataset by.| <!--End row-->
| course_id | no | null | <b>Instructor</b>, <b>Admin</b> | For role <b>Instructor</b>, only course ids belonging to the instructor are allowed. <br> Filteres the data for a specific course.|<!--End row-->
| list_students | no | false | <b>Instructor</b>, <b>Admin</b> | Set to true to include the list of students in the course object data.|<!--End row-->

#### Request
[GET] - http://{dns}/api/course?access_token=gjgjgj&instructor_id=111&list_students

#### Response
```json
{
    "status" : "success",
    "data" : {
        "accessToken" : "dedmfi2exG133xzejjuw82mx",
        "courses" : [
            // fill this out 
        ]
    }
}
```
---

### [PUT] - /api/course
Creates a course.

#### Parameters
| Parameter | Required? | Default |Role Required| Description |
|-----------|-----------|---------|-------------|-------------|
| access_token | yes | null | <b>Instructor</b>, <b>Admin</b> | The access token of the user making the request.|
| name | yes | null | <b>Instructor</b>, <b>Admin</b> | The name of the course to create.|
| user_id | no | null | <b>Admin</b> | The id or comma seperated list of id of instructor(s) for this course.|

#### Request
[PUT] - http://{dns}/api/course?access_token=jddddd&name=CSC480

#### Response
```json
{
    "status" : "success",
    "data" : {
        "accessToken" : "dedmfi2exG133xzejjuw82mx",
        "courses" : [
            // fill this out 
        ]
    }
}
```

---

### [POST] - /api/course
Modifies a course.

#### Parameters
| Parameter | Required? | Default |Role Required| Description |
|-----------|-----------|---------|-------------|-------------|
| access_token | yes | null | <b>Instructor</b>, <b>Admin</b> | The access token of the user making the request.|
| course_id | yes | null |  <b>Instructor</b>, <b>Admin</b>  | The id of the course to modify. |
| name | no | null | <b>Instructor</b>, <b>Admin</b> |The updated name of the course. |
| user_id | no | null | <b>Instructor</b>, <b>Admin</b> | A *user_id* or comma seperated list of *user_id* to modify this course with. If role found for user is <b>Instructor</b>, role for *user_id(s)* must be <b>Student</b>. Role found for *user_id* cannot be <b>Admin</b>. |
| file | no | null | <b>Instructor</b>, <b>Admin</b> | A csv file containing user information |


#### Request
[POST] - http://{dns}/api/course?access_token=jddddd&course_id=1&name=CSC495

#### Response
```json
{
    "status" : "success",
    "data" : {
        "accessToken" : "dedmfi2exG133xzejjuw82mx",
        "courses" : [
            // fill this out 
        ]
    }
}
```
---

### [DELETE] - /api/course
Deletes data for a course.

#### Parameters
| Parameter | Required? | Default |Role Required| Description |
|-----------|-----------|---------|-------------|-------------|
| access_token | yes | null | <b>Instructor</b>, <b>Admin</b> | The access token of the user making the request.|
|course_id | yes | null | <b>Instructor</b>, <b>Admin</b>| The course_id to perform this operation on. If role found for user is <b>Instructor</b>, user must be an instructor for the given course. |
| user_id | no | null | <b>Instructor</b>, <b>Admin</b>| A *user_id* or comma seperated list of *user_id* to removed from the specified course. If role found for user is <b>Instructor</b>, role for *user_id(s)* must be <b>Student</b>. |

#### Request
[DELETE] - http://{dns}/api/course?access_token=jddddd&course_id=1&user_id=2232

#### Response
```json
{
    "status" : "success",
    "data" : {
        "accessToken" : "dedmfi2exG133xzejjuw82mx",
        "courses" : [
            // fill this out 
        ]
    }
}
```
---