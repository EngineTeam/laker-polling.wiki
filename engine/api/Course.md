# Course API Endpoints document
## Endpoints

##### Course
+ [GET]    - /api/course
+ [POST]   - /api/course
+ [DELETE] - /api/course


##### Course - Students
+ [GET]    - /api/course/student
+ [POST]   - /api/course/student
+ [DELETE] - /api/course/student

##### Course - Attendance
+ [GET] - /api/course/attendance
+ [POST] - /api/course/attendance
---

## Course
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
        "id": "1",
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
      "id": "1",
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

## Course - Student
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

## Course - Attendance
---

### [GET] - /api/course/attendance
Retrieves attendance information for courses.

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b>, <b>Admin</b> | The access token of the user making the request. |
| course_id | null | <b>Instructor</b>, <b>Admin</b> | The id of the course to request information for. If role of requesting user is <b>Instructor</b>, course_id must be one of their courses.
| student_id | null | <b>Instructor</b>, <b>Admin</b> | The id a student to get data for.
| date | null | <b>Instructor</b>, <b>Admin</b> | The date to filter data by. The accepted format accepted is <i>mm/dd/yy</i>. | 
| start_date | null | <b>Instructor</b>, <b>Admin</b> | The start date to gather attendance data from.|
| end_date | null | <b>Instructor</b>, <b>Admin</b> | The end date to gather attendance data until.|

### Requests
|access_token| course_id | student_id | date | start_date | end_date | result |
|------------|-----------|------------|------|------------|----------|--------|
|<b>✓</b>    | ✓ | <b>x</b> | <b>✓</b> | <b>x</b> | <b>x</b> | A collection of attendance for the specified course on the given date.|
|<b>✓</b>| <b>✓</b> | <b>✓</b> | x | <b>✓</b> | <b>✓</b> | A collection containing attendance information for a given student in the specified course from the specified star date to the end date.|

### Example
[GET] - http://{dns}/api/course/attendance?access_token=ffff&course_id=122&student_id=11&start_date=1/20/17&end_date=5/20/99

### Response
```json
{
 "status" : "success",
 "data" : {
     "access_token" : "ffff",
     "course_id" : 122,
     "student_id" : 11,
     "attendance" : [
         {
             "date" : "1/21/17",
             "attended" : false
         },
         {
             "date" : "1/21/25",
             "attended" : false
         },
         {
             "date" : "1/25/19",
             "attended" : true
         }
     ]
 }
}
```