# Engine API

## Responses
---

| status_code | type        | description | 
|-------------|-------------|-------------|
| 200 | ok | successful request |
| 201 | created | the request has been fulfilled |
| 202 | accepted | the request has been accepted |
| 401 | Unauthorized | authToken was rejected |

## Resources
---


### Courses

#### URL: /api/student/course
| Parameter fields         | description |
|--------------------------|-------------|
| no parameter             | List of courses attached to the user |

#### URL: /api/instructor/course 
| Parameter fields         | description |
|--------------------------|-------------|
| no parameter             | List of courses attached to the user |
| student_id               | List of student's courses |
| course_id                | List of student's in course |

#### URL: /api/admin/course  
| Parameter fields         | description |
|--------------------------|-------------|
| no parameter             | List of all courses |
| student_id               | List of student's courses |
| course_id                | Owner of course and List of student's in course |
| instructor_id            | List of courses owned by the instructor |


### User

#### URL: /api/student/

 