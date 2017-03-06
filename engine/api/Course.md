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
| access_token    | Yes        | null    | The access token of the user making the request. The role of the identified user determines which parameters are allowed. |
| student_id | no | null | *Allowed only if user role is **Instructor** or **Admin**. __HI__|
| course_id | no | null | *Allowed only if user role is **Instructor** or **Admin**. For role **Instructor**, only course ids belonging to the instructor are allowed.* |
| instructor_id | no | null | *Allowed only if role is **Admin**.*
