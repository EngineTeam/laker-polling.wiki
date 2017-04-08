# Question API Endpoints document
## Endpoints

##### Question
+ [POST]    - /api/question/create
+ [PUT]   - /api/question/change

##### Answer
+ [GET]    - /api/answer
+ [PUT]   - /api/answer

---

## Question
---

### [POST] - /api/question/create
Creates a question

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b>, <b>Admin</b> | The access token of the user making the request.|
| course_id | null | <b>Instructor</b>, <b>Admin</b> | The id of the course.|
| question | null | <b>Instructor</b>, <b>Admin</b> | A tag used to identify the question.|
| answers | null | <b>Instructor</b>, <b>Admin</b> | A comma-separated list of Boolean values representing whether each option in the question is a correct choice or not. |
| date | null | <b>Instructor</b>, <b>Admin</b> | The date the question is active. |

#### Requests
| access_token | course_id | question | answers | date |
|--------------|-----|------|---------|--------|
|<b>✓</b> | <b>✓</b> | <b>✓</b> | <b>✓</b> | <b>✓</b> | 

#### Example
[POST] - http://{dns}/api/question/create?access_token=inst-1&course_id=1&question=question1&answers=true,false,false,false&date=04/08/2017

#### Response
```json
{
  "status": "success",
  "id": 1
}
```
---

### [PUT] - /api/question/change
Changes the active status of the question.

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b>, <b>Admin</b> | The access token of the user making the request.|
| question_id | null | <b>Instructor</b>, <b>Admin</b> | The id of the question.|
| flip | null | <b>Instructor</b>, <b>Admin</b> | The Boolean value to set the active status of the question.|

#### Requests
| access_token | question_id | flip |
|--------------|-----|------|
|<b>✓</b> | <b>✓</b> | <b>✓</b> |

#### Example
[PUT] - http://{dns}/api/question/change?access_token=inst-1&question_id=1&flip=true

#### Response
```json
{
  "status": "success"
}
```

---
## Answer
---
