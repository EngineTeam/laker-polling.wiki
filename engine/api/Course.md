# Course API Endpoints document
## Endpoints

+ [GET] - /api/course
+ [PUT] - /api/course
+ [DELETE] - /api/course
+ [GET] - /api/course/students
+ [PUT] - /api/course/students
+ [DELETE] - /api/course/students

---

### [GET] - /api/course
Returns course data

#### Parameters
| Parameter | Required? | Default | Description |
|-----------|-----------|---------|-------------|
| accessToken    | Yes        | null    | The API key identify the user making the request |
| studentId  | no       | null    | The student id to filter by. |
|instructorId | no | null | The id of the instructor to search by.|

#### Request
http://{dns}/api/user?accessToken=dedmfi2exG133xzejjuw82mx&studentId=222222222&instructorId=111111111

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