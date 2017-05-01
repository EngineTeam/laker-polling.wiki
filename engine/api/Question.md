# Question API Endpoints document
## Endpoints

##### Question
+ [GET]   - /api/question
+ [GET]   - /api/question/active
+ [POST]    - /api/question
+ [PUT]   - /api/question

##### Answer
+ [GET]    - /api/question/answer
+ [PUT]   - /api/question/answer

##### Results
+ [GET]    - /api/question/result
---

## Question
---

### [GET] - /api/question
Gets a list of all of the question IDs for the course.

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request.|
| course_id | null | <b>Instructor</b> | The id of the course.|

#### Requests
| access_token | course_id | 
|--------------|-----|
|<b>✓</b> | <b>✓</b> |

#### Example
[GET] - http://{dns}/api/question?access_token=inst-1&course_id=1

#### Response
```json
{
  "status": "success",
  "id": [1,2,3,4]
}
```
---

### [GET] - /api/question/active
Gets the id of the active question of the course

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request.|
| course_id | null | <b>Instructor</b> | The id of the course.|

#### Requests
| access_token | course_id | 
|--------------|-----|
|<b>✓</b> | <b>✓</b> |

#### Example
[GET] - http://{dns}/api/question/active?access_token=inst-1&course_id=1

#### Response
```json
{
  "status": "success",
  "accessToken": "inst-1",
  "id": 1
}
```
---

### [POST] - /api/question
Creates a question

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request.|
| course_id | null | <b>Instructor</b> | The id of the course.|
| question | null | <b>Instructor</b> | A tag used to identify the question.|
| answers | null | <b>Instructor</b> | A comma-separated list of Boolean values representing whether each option in the question is a correct choice or not. |

#### Requests
| access_token | course_id | question | answers |
|--------------|-----|------|---------|
|<b>✓</b> | <b>✓</b> | <b>optional</b> | <b>✓</b> |

#### Example
[POST] - http://{dns}/api/question/?access_token=inst-1&course_id=1&answers=true,false,false,false

#### Response
```json
{
  "status": "success",
  "id": 1
}
```
---

### [PUT] - /api/question
Changes the active status of the question.

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b>| The access token of the user making the request.|
| question_id | null | <b>Instructor</b> | The id of the question.|
| flip | null | <b>Instructor</b> | The Boolean value to set the active status of the question.|

#### Requests
| access_token | question_id | flip |
|--------------|-----|------|
|<b>✓</b> | <b>✓</b> | <b>✓</b> |

#### Example
[PUT] - http://{dns}/api/question?access_token=inst-1&question_id=1&flip=true

#### Response
```json
{
  "status": "success"
}
```

---
## Answer
---

### [GET] - /api/question/answer
Gets the number of responses for each option of the question

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request.|
| question_id | null | <b>Instructor</b> | The id of the question.|
| course_id | null | <b>Instructor</b> | The id of the course to filter the results by.|

#### Requests
| access_token | question_id |course_id | result |
|--------------|-----|----|------|
|<b>✓</b> | <b>✓</b> | <b>x</b> | Gets the results for the given question ID. |

#### Example
[GET] - http://{dns}/api/question/answer?access_token=aa&question_id=1

#### Response
```json
{
  "status": "success",
  "access_token": "aa",
  "id": 1,
  "correct": [true,false,false,false],
  "answers": [5,2,3,1]
}
```
---

### [PUT] - /api/question/answer

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Student</b> | The access token of the user making the request.|
| question_id | null | <b>Student</b> | The id of the question.|
| answer | null | <b>Student</b> | A comma-separated list of Boolean values representing the options chosen.|

#### Requests
| access_token | question_id | answer |
|--------------|-----|------|
|<b>✓</b> | <b>✓</b> | <b>✓</b> |

#### Example
[PUT] - http://{dns}/api/question/answer?access_token=aa&question_id=1&answer=true,false,false,false

#### Response
```json
{
  "status": "success",
  "access_token": "aa"
}
```

## Result
---

### [GET] - /api/question/result
Get all question results for the specified course and date

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request.|
| course_id | null | <b>Instructor</b> | The id of the course to filter the results by.|
| date | null | <b>Instructor</b> | The date to filter the results by|

#### Requests
| access_token | date | course_id | result |
|--------------|----|------|-----|
|<b>✓</b> | <b>✓</b> | <b>✓</b> | Gets the results for all questions on the given date for the course. |

#### Example
[GET] - http://{dns}/api/question/result?access_token=inst-1&course_id=1&date=1/01/2017

#### Response
```json
{
  "status": "success",
  "data": 
  {
     "access_token": "inst-1",
     "results": [
       {
         "answers": [9,0,0,1],
         "correct": "A,B",
         "percentCorrect": 0.90
       } 
     ]
   }
}
```
