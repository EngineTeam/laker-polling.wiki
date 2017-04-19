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
+ [PUT] - /api/course/attendance

##### Course - Grades
+ [GET]   - /api/course/in-class/grades

##### Course - CSV
+ [GET] - /api/course/file/attendance

---

## Course
---

### [GET] - /api/course
Returns course data.

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token    | null    | <b>Instructor</b>, <b>Student</b> | The access token of the user making the request| <!--End row-->
| user_id (not implemented) | null | <b>Instructor</b> | If requesting user role is <b>Instructor</b>, user_id role must be <b>Student</b>. <br> A user ID to filter the dataset by.| <!--End row-->
| course_id | null | <b>Instructor</b>, <b>Student</b>  | Only course IDs belonging to the instructor or the student is in are accessable. <br> Filters the data for a specific course. |<!--End row-->

### Requests
| access_token | user_id | course_id| result |
|--------------|---------|----------|--------|
| <b>✓</b> | <b>x</b> | <b>x</b> | Returns all courses. If role of requesting user is <b>Instructor</b>, returns all courses belonging to the instructor|
| <b>✓</b> | <b>✓</b> | <b>x</b> | Returns the list of the courses associated with the user.|
| <b>✓</b> | <b>x</b> | <b>✓</b>  | Returns a list containing the specified course.|


#### Example
[GET] - http://{dns}/api/course?access_token=ins1

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "ins1",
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
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request.|
| crn | null | <b>Instructor</b> | CRN of course to create 
| name | null | <b>Instructor</b> | The name of the course to create.|

#### Requests
| access_token | crn | name | user_id | result |
|--------------|-----|------|---------|--------|
|<b>✓</b> | <b>✓</b> | <b>✓</b> | <b>x</b> | Request by an instructor. Creates a course with the given data. Requesting user must be an <b>Instructor</b>. |

#### Example
[POST] - http://{dns}/api/course?access_token=jddddd&name=CSC480&crn=1337

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken" : "fffff-ff",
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
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request.|
| course_id | null | <b>Instructor</b>| The course_id to perform this operation on. If role found for user is <b>Instructor</b>, user must be an instructor for the given course. |

#### Requests
| access_token | course_id | result |
|--------------|-----------|--------|
| <b>✓</b> | <b>✓</b> | Deletes the course identified by course_id.|

#### Example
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

## Course - Student
---

### [GET] - /api/course/student
Returns a list of students in a course

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token    | null    | <b>Instructor</b> | The access token of the user making the request.| <!--End row-->
| course_id | null | <b>Instructor</b> | For role <b>Instructor</b>, only course IDs belonging to the instructor are allowed. <br> Filters the data for a specific course.|<!--End row-->

#### Requests
| access_token | course_id | result |
|--------------|-----------|--------|
| <b>✓</b> | <b>✓</b> |  Returns a list containing the student in the specified course. |

#### Example
[GET] - http://{dns}/api/course/student?access_token=ins2&course_id=2

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "ins2",
    "courseId": 2,
    "students": [
      {
        "id" : 1,
        "first": "Zack",
        "last": "Brown",
        "name" : "Zack Brown",
        "email": "zb@gmail.com",
        "imageUrl": "http:...",
        "type" : "STUDENT"
      },
      {
        "id" : 22,
        "first": "Stephen",
        "last": "Forgot",
        "name" : "Stephen Forgot",
        "email": "steph@gmail.com",
        "imageUrl" : "http://...",
        "type" : "STUDENT"
      }
    ]
  }
}
```
---

### [POST] - /api/course/student
Adds student(s) to a course.

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request.|
| course_id | null | <b>Instructor</b> | The ID of the course to add students to. | 
| email | null | <b>Instructor</b> | An *email* to identify the student by. |
| file | null | <b>Instructor</b> | A CSV-file containing a list of students to add to the course. Accepts the default MyOswego and the default Blackboard course list CSV format.  |

#### Requests
| access_token | course_id | email | file | result |
|--------------|-----------|-------|------|--------|
| <b>✓</b> | <b>✓</b> | <b>✓</b> | <b>x</b> | Adds a student identified by their email to a course. If a student account with such an email does not exist, one is created. |
| <b>✓</b> | <b>✓</b> | <b>x</b> | <b>✓</b> | Adds all students found in file to the specified course. |

#### Example
[POST] - http://{dns}/api/course/student?access_token=ins2&course_id=3&email=student@oswego.edu

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "ins2",
    "course_id": 3,
    "students": [
      {
        "id" : 44,
        "first" : null,
        "last" : null,
        "name" : null,
        "email" : "student@oswego.edu",
        "imageUrl" : null,
        "type" : "STUDENT"
      }
    ]
  }
}
```
---

### [DELETE] - /api/course/student
Deletes students from a course.

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request.|
|course_id | null | <b>Instructor</b> | The course_id to perform this operation on. If role found for user is <b>Instructor</b>, user must be an instructor for the given course. |
| user_id | null | <b>Instructor</b> |  A *user_id* or comma-separated list of *user_id* to remove from the course. |


#### Requests
| access_token | course_id | user_id | result |
|--------------|-----------|---------|--------|
| <b>✓</b> | <b>✓</b> | <b>✓</b> | Deletes the given student from the specified course. |

#### Example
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
| access_token | null | <b>Instructor</b>| The access token of the user making the request. |
| course_id | null | <b>Instructor</b> | The id of the course to request information for. If role of requesting user is <b>Instructor</b>, course_id must be one of their courses.
| student_id | null | <b>Instructor</b> | The id a student to get data for.
| date | today's date | <b>Instructor</b> | The date to filter data by. The accepted format accepted is <i>mm/dd/yy</i>. | 
| start_date | null | <b>Instructor</b>| The start date to gather attendance data from.|
| end_date | null | <b>Instructor</b> | The end date to gather attendance data until.|

#### Requests
|access_token| course_id | student_id | date | start_date | end_date | result |
|------------|-----------|------------|------|------------|----------|--------|
|<b>✓</b>| <b>✓</b> | <b>✓</b> | <b>✓</b> | <b>x</b> | <b>x</b> | Course attendance for one student on the given date.|
|<b>✓</b>| <b>✓</b> | <b>✓</b> | <b>x</b> | <b>✓</b> | <b>✓</b> | Course attendance for one student in the given date range.|
| <b>✓</b> | <b>✓</b> | <b>x</b> | <b>✓</b> | <b>x</b> | <b>x</b> | Course attendance for all students on the given date.|
|<b>✓</b>| <b>✓</b> | <b>x</b> | <b>x</b> | <b>✓</b> | <b>✓</b> | Course attendance for all students in the given date range.|

#### Example
[GET] - http://{dns}/api/course/attendance?access_token=ffff&course_id=122&student_id=11&start_date=1/20/17&end_date=5/20/99

#### Response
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
---

### [POST] - /api/course/attendance
Creates an attendance collection a course.

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b>| The access token of the user making the request. |
| course_id | null | <b>Instructor</b> | The id of the course. Course must be owned by requesting user if user's role is <b>Instructor</b> |

#### Requests
| access_token | course_id | result |
|--------------|-----------|--------|
|<b>✓</b> | <b>✓</b> | Creates an attendance collection for the given course using today's date. |

#### Example
[POST] - http://{dns}/api/course/attendance?access_token=fffff&course_id=122

#### Response
```json
{
  "status" : "success",
  "data" : {
    "access_token" : "eeeeee",
    "attendance_id" : 1033
  }
}
```

### [PUT] - /api/course/attendance
Updates a student's attended for a given attendance.

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b>,<b>Student</b> | The access token of the user making the request.|
| course_id | null | <b>Instructor</b>, <b>Student</b> | The id of the course. |
| date | null | <b>Instructor</b>| The date to identify the attendance by. |
| attended | null | <b>Instructor</b> | The updated boolean value.|
| student_id | null | <b>Instructor</b> | The id of the student to update attendance for.|

#### Requests
| access_token | course_id | date | attended | result |
|--------------|-----------|------|----------|--------|
| <b>✓</b> | <b>✓</b> | <b>x</b> | <b>x</b> | Request by a student. Sets attended to true for the attendance for the given course using today's date.|
|<b>✓</b> | <b>✓</b> | <b>✓</b> | <b>✓</b> | Set the attended value for an attendance in a given course for a student. Course must be belong to user if role is <b>Instructor</b>. |

#### Example
[PUT] - http://{dns}/api/course/attendance?access_token=ffff&course_id=122&date='1/27/2017'&attended=false

#### Response
```json
{
  "status" : "success",
  "data": {
    "access_token" : "eeeee",
    "attendance" : {
      "attended" : false
    }
  }
}
```
---
## Course - Grades
---

### [GET] - /api/course/grades
Gets student's in-class poll grades for the course for a given date

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request.|
| course_id | null | <b>Instructor</b> | The id of the course.|
| date | null |  <b>Instructor</b> | The date to filter the grades by.|


#### Requests
| access_token | quiz_id | user_id |
|--------------|-----|-----|
|<b>✓</b> | <b>✓</b> | <b>✓</b> |

#### Example
[GET] - http://{dns}/api/course/grades?access_token=inst-1&course_id=1&date=01/01/2017

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "inst-1",
    "quizId": 1,
    "grades": [ 
      {
        "id" : 1,
        "first": "Zack",
        "last": "Brown",
        "name" : "Zack Brown",
        "email": "zb@oswego.com",
        "grade": "0.72"
      },
      {
        "id" : 2,
        "first": "John",
        "last": "Smith",
        "name" : "John Smith",
        "email": "jsmith27@oswego.com",
        "grade": "0.98"
      }
    ]
  }
}
```

---
## Course - File
---

### [GET] - /api/course/file/attendance
Returns a csv of all attendance for a course.

#### Parameters
| Parameter | default | Role Required | Description |
|-----------|---------|---------------|-------------|
| access_token | null | <b>Instructor</b>,<b>Student</b> | The access token of the user making the request.|
| course_id | null | <b>Instructor</b>, <b>Student</b> | The id of the course. |

#### Requests
| access_token | course_id | result |
|--------------|-----------|--------|
| <b>✓</b> | <b>✓</b> | Returns a csv file containing the attendance data for a given course.|

#### Example
[GET] - http://{dns}/api/course/file/attendance?access_token=ffff&course_id=23232323

#### Response
CSV file of the format below.

|   Name   | Email | 4/12/2017 | 4/13/2017 | 4/14/2017 |
|----------|-------|-----------|-----------|-----------|
| John Doe | johndoe@oswego.edu |  ✓ | ✓ | x |
| Ty Ler | tyler@oswego.edu | ✓ | x | x