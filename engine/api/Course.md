# Course API Endpoints document
## Endpoints

+ [GET]    - /api/course
+ [POST]   - /api/course
+ [PUT]    - /api/course
+ [DELETE] - /api/course
+ [GET]    - /api/course/student
+ [POST]   - /api/course/student
+ [DELETE] - /api/course/student


---

### [GET] - /api/course
Returns course data.

#### Parameters
| Parameter | Required? | Default |Role Required| Description |
|-----------|-----------|---------|-------------|-------------|
| access_token    | Yes        | null    | * | The access token of the user making the request| <!--End row-->
| user_id | no | null | <b>Admin, Instructor</b> | If requesting user role is <b>Instructor</b>, user_id role must be <b>Student</b>. <br> A user ID to filter the dataset by.| <!--End row-->
| course_id | no | null | * | Unless User has <b>Admin</b> role, only course IDs belonging to the instructor or the student is in are accessable. <br> Filters the data for a specific course. |<!--End row-->

#### Request
[GET] - http://{dns}/api/course?access_token=gjgjgj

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
Creates a course.

#### Parameters
| Parameter | Required? | Default |Role Required| Description |
|-----------|-----------|---------|-------------|-------------|
| access_token | yes | null | <b>Instructor</b>, <b>Admin</b> | The access token of the user making the request.|
| crn | yes | null | <b>Instructor</b>, <b>Admin</b> | CRN of course to create 
| name | yes | null | <b>Instructor</b>, <b>Admin</b> | The name of the course to create.|
| user_id | no | null | <b>Admin</b> | The ID of the Instructor for this course.|

#### Request
[POST] - http://{dns}/api/course?access_token=jddddd&name=CSC480&crn=1337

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
Modifies a course.

#### Parameters
| Parameter | Required? | Default |Role Required| Description |
|-----------|-----------|---------|-------------|-------------|
| access_token | yes | null | <b>Instructor</b>, <b>Admin</b> | The access token of the user making the request. |
| course_id | yes | null |  <b>Instructor</b>, <b>Admin</b>  | The id of the course to modify. |
| name | no | null | <b>Instructor</b>, <b>Admin</b> |The updated name of the course. |
| user_id | no | null | <b>Admin</b> | An updated *user_id* of the Instructor of this course. |


#### Request
[PUT] - http://{dns}/api/course?access_token=jddddd&course_id=1&name=CSC495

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


#### Request
[DELETE] - http://{dns}/api/course?access_token=jddddd&course_id=1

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

### [GET] - /api/course/student
Returns a list of students in a course

#### Parameters
| Parameter | Required? | Default |Role Required| Description |
|-----------|-----------|---------|-------------|-------------|
| access_token    | Yes        | null    | * | The access token of the user making the request.s| <!--End row-->
| course_id | no | null | <b>Instructor</b>, <b>Admin</b> | For role <b>Instructor</b>, only course IDs belonging to the instructor are allowed. <br> Filters the data for a specific course.|<!--End row-->

#### Request
[GET] - http://{dns}/api/course/student?access_token=gjgjgj&course_id=42

#### Response
```json
{
    "status" : "success",
    "data" : {
        "accessToken" : "dedmfi2exG133xzejjuw82mx",
        "course_id" : 42,
        "students" : [
            // fill this out 
        ]
    }
}
```
---

### [POST] - /api/course/student
Adds student(s) to a course.

#### Parameters
| Parameter | Required? | Default |Role Required| Description |
|-----------|-----------|---------|-------------|-------------|
| access_token | yes | null | <b>Instructor</b>, <b>Admin</b> | The access token of the user making the request.|
| course_id | yes | null | <b>Instructor</b>, <b>Admin</b> | The ID of the course to add students to. |  
| user_id | no | null | <b>Instructor</b>, <b>Admin</b> | A *user_id* or comma-separated list of *user_id* to add to the course. |
| email | no | null | <b>Instructor</b>, <b>Admin</b> | An *email* or comma-separated list of *email* to add to the course. |
| file | no | null | <b>Instructor</b>, <b>Admin</b> | A CSV-file containing students' email to add to the course list. |

#### Request
[POST] - http://{dns}/api/course/student?access_token=jddddd&course_id=42

#### Response
```json
{
    "status" : "success",
    "data" : {
        "accessToken" : "dedmfi2exG133xzejjuw82mx",
        "course_id" : 42,
        "students" : [
            // fill this out 
        ]
    }
}
```
---

### [DELETE] - /api/course/students
Deletes students from a course.

#### Parameters
| Parameter | Required? | Default |Role Required| Description |
|-----------|-----------|---------|-------------|-------------|
| access_token | yes | null | <b>Instructor</b>, <b>Admin</b> | The access token of the user making the request.|
|course_id | yes | null | <b>Instructor</b>, <b>Admin</b>| The course_id to perform this operation on. If role found for user is <b>Instructor</b>, user must be an instructor for the given course. |
| user_id | yes | null | <b>Instructor</b>, <b>Admin</b> |  A *user_id* or comma-separated list of *user_id* to remove from the course. |


#### Request
[DELETE] - http://{dns}/api/course?access_token=jddddd&course_id=1&user_id=101

#### Response
```json
{
    "status" : "success",
    "data" : {
        "accessToken" : "dedmfi2exG133xzejjuw82mx",
        "students" : [
            // fill this out 
        ]
    }
}
```
---





