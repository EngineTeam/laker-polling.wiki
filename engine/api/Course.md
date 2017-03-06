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
| student_id | no | null | *Allowed only if user role is <b>Instructor</b> or <b>Admin</b>.* <br> A student_id to filter by.| <!--End row-->
| course_id | no | null | *Allowed only if user role is <b>Instructor</b> or <b>Admin</b>. For role <b>Instructor</b>, only course ids belonging to the instructor are allowed.* <br> Filteres the data for a specific course.|<!--End row-->
| instructor_id | no | null | *Allowed only if role is <b>Admin</b>.* <br> Shows course data for a given instructor.|<!--End row-->
| list_students | no | false | *Allowed only if user role is <b>Instructor</b> or <b>Admin</b>.* <br> Set to true to include the list of students in the course object data.|<!--End row-->

#### Request
[GET] - http://{dns}/api/course?access_token=gjgjgj&instructor_id=111&list_students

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
