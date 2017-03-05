# Course API Endpoints document
## Endpoints

<!--+ [GET] - /api/course
+ [PUT] - /api/course
+ [DELETE] - /api/course
+ [GET] - /api/course/students
+ [PUT] - /api/course/students
+ [DELETE] - /api/course/students-->

+ [GET]    - /api/student/course
+ [GET]    - /api/instructor/course
+ [PUT]    - /api/instructor/course
+ [POST]   - /api/
+ [DELETE] - /api/instructor/course

---

### [GET] - /api/student/course
Returns course data for a student.

#### Parameters
| Parameter | Required? | Default | Description |
|-----------|-----------|---------|-------------|
| access_token    | Yes        | null    | The API key identify the user making the request |
|instructor_id | no | null | The id of the instructor to search by.|

#### Request
http://{dns}/api/student/course?access_token=dedmfi2exG133xze&instructor_id=111111111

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

### [GET] - /api/instructor/course
Returns course information.

#### Parameters
| Parameter | Required? | Default | Description |
|-----------|-----------|---------|-------------|
| access_token    | Yes        | null    | The API key identify the user making the request |
| student_id | no | null | The student id to filter by.|
|course_id | no | null | The id of the course to search by.|

#### Request
http://{dns}/api/instructor/course?access_token=jgkgskgj&student_id=81333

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
### [PUT] - /api/instructor/course
Creates a course.

#### Parameters
| Parameter | Required? | Default | Description |
|-----------|-----------|---------|-------------|
| access_token    | Yes        | null    | The API key identify the user making the request |
|name | yes | null | The name of the course to add|
|crn | yes | null | The crn of the course.|

#### Request
http://{dns}/api/instructor/course?access_token=ffjfjfjfjgj&name=CSC480&crn=33431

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
### [DELETE] - /api/instructor/course
Deletes a course.

#### Parameters
| Parameter | Required? | Default | Description |
|-----------|-----------|---------|-------------|
| access_token    | Yes        | null    | The API key identify the user making the request |
|course_id | yes | null | The id of the course to be deleted|

#### Request
http://{dns}/api/instructor/course?access_token=ffjfjfjfjgj&course_id=3331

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