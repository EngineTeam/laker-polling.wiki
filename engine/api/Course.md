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
| Parameter | Required? | Default | Description |
|-----------|-----------|---------|-------------|
| access_token    | Yes        | null    | The access token of the user making the request. The role of the identified user determines which parameters are allowed. | <!--End row-->
| user_id | no | null | *Allowed only if user role is <b>Instructor</b> or <b>Admin</b>.* <br> A user id to filter the dataset by.| <!--End row-->
| course_id | no | null | *Allowed only if user role is <b>Instructor</b> or <b>Admin</b>. For role <b>Instructor</b>, only course ids belonging to the instructor are allowed.* <br> Filteres the data for a specific course.|<!--End row-->
| list_students | no | false | *Allowed only if user role is <b>Instructor</b> or <b>Admin</b>.* <br> Set to true to include the list of students in the course object data.|<!--End row-->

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
| Parameter | Required? | Default | Description |
|-----------|-----------|---------|-------------|
| access_token | yes | null | The access token of the user making the request. Access to this endpoint only authrorized if role found for user is <b>Admin</b> or <b>Instructor</b>.|
| name | yes | null | The name of the course to create.|
| user_id | no | null | *Allowed only if user role is <b>Admin</b>.* The id or comma seperated list of id of instructor(s) for this course.|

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
