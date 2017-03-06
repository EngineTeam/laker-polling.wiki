# Engine API

## Responses
---

| status_code | type        | description | 
|-------------|-------------|-------------|
| 200 | ok | successful request |
| 201 | created | the request has been fulfilled |
| 202 | accepted | the request has been accepted |
| 401 | Unauthorized | authToken was rejected or lack of permissions due to role. |
| 505 | Internal server error | An error occurred on the server such as failing to query Db. |

---

Users of this application have a defined "role".  
Requests made by users are restricted based on this property.
The currently defined roles are as follows.

| Role name | default | Attainment | Description|  
|-----------|---------|------------|------------|
| Student | yes | Assigned by default. Can be modified by admin | This is the default role assigned to all users.|
| Instructor | No | Must be elevated or added by admin | Manages classes and students|
| Admin | No | Application is created with one admin Can be elevated by other admins | Has full control over the application |
