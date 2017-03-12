# Course API Endpoints document
## Endpoints

+ [GET]    - /api/course
+ [POST]   - /api/course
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
| user_id (not implemented) | no | null | <b>Admin, Instructor</b> | If requesting user role is <b>Instructor</b>, user_id role must be <b>Student</b>. <br> A user ID to filter the dataset by.| <!--End row-->
| course_id | no | null | * | Unless User has <b>Admin</b> role, only course IDs belonging to the instructor or the student is in are accessable. <br> Filters the data for a specific course. |<!--End row-->

#### Request
[GET] - http://{dns}/api/course?access_token=ins1

#### Response
```json
{
  "status": "success",
  "data": {
    "token": "ins1",
    "courses": [
      {
        "name": "CSC 480",
        "crn": "11111",
        "students": 2
      }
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
  "status": "success",
  "data": {
    "course": {
      "name": "CSC480",
      "crn": "1337",
      "students": 0
    }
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
[DELETE] - http://{dns}/api/course?access_token=ins1&course_id=1

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "ins1"
  }
}
```
---

### [GET] - /api/course/student
Returns a list of students in a course

#### Parameters
| Parameter | Required? | Default |Role Required| Description |
|-----------|-----------|---------|-------------|-------------|
| access_token    | Yes        | null    | <b>Instructor</b>, <b>Admin</b> | The access token of the user making the request. If role is <b>Instructor</b>, *course_id* must be specified.| <!--End row-->
| course_id | no | null | <b>Instructor</b>, <b>Admin</b> | For role <b>Instructor</b>, only course IDs belonging to the instructor are allowed. <br> Filters the data for a specific course.|<!--End row-->

#### Request
[GET] - http://{dns}/api/course/student?access_token=ins2&course_id=2

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "ins2",
    "course_id": 2,
    "students": [
      {
        "first": "Zack",
        "last": "Brown",
        "email": "zb@gmail.com"
      },
      {
        "first": "Stephen",
        "last": "Forgot",
        "email": "steph@gmail.com"
      }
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
| email | no | null | <b>Instructor</b>, <b>Admin</b> | An *email* to identify the student by. |
| file | no | null | <b>Instructor</b>, <b>Admin</b> | A CSV-file containing the email addresses of students to add to the course list. The first row in the CSV file must contain a header labeled either "Email" or "Username". If a username column is included in the file then it should contain each student's Laker NetID, which will be used to determine the email address of each student. |

#### Request
[POST] - http://{dns}/api/course/student?access_token=ins2&course_id=2&email=student@oswego.edu

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "ins2",
    "course_id": 2,
    "students": [
      {
        "first": null,
        "last": null,
        "email": "student@oswego.edu"
      }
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
[DELETE] - http://{dns}/api/course?access_token=ins1&course_id=1&user_id=101

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "ins1"
  }
}
```
---





