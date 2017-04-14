# Quiz API Endpoints document
## Endpoints

##### Quiz
+ [GET]   - /api/quiz
+ [POST]   - /api/quiz
+ [DELETE]  -/api/quiz

##### Questions
+ [GET]   - /api/quiz/question
+ [POST]    - /api/quiz/question

---

## Question
---

### [GET] - /api/quiz
Returns quiz data

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Student, Instructor</b> | The access token of the user making the request.|
| course_id | null | <b>Student, Instructor</b> | The course id to search for quizzes by.|
| quiz_id | null | <b>Student, Instructor</b> | The id of the course.|

#### Requests
| access_token | course_id | quiz_id | result | 
|--------------|-----|--------|------|
|<b>✓</b> | <b>x</b> | <b>✓</b> | Returns data on the quiz with the specified quiz ID. |
|<b>✓</b> | <b>✓</b> | <b>x</b> | Returns a list of the quizzes associated with the specified course. |

#### Example
[GET] - http://{dns}/api/quiz?access_token=inst-1&course_id=1

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "inst-1",
    "courseId": "1",
    "quizzes": [
      {
        "id": "1",
        "name": "Quiz 1",
        "startDate": "2016-02-20T03:00:00+05:00",
        "endDate": "2016-09-20T03:00:00+05:00"
      }
    ]
  }
}
```
---

### [POST] - /api/quiz
Creates a quiz.

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request.|
| course_id | null | <b>Instructor</b>| The id of the course to add the quiz to.|
| name | null | <b>Instructor</b> | The name of the quiz.|
| start_time | null | <b>Instructor</b>| The timestamp indicating when the quiz will open.|
| end_time | null | <b>Instructor</b>| The timestamp indicating when the quiz will close.|

#### Requests
| access_token | course_id | name | start_time | end_time |
|--------------|-----|-----|-----|-----|
|<b>✓</b> | <b>✓</b> | <b>optional</b> | <b>✓</b> | <b>✓</b> |

#### Example
[POST] - http://{dns}/api/question/active?access_token=inst-1&course_id=1&start_time=2016-02-20T03:00:00+05:00&end_time=2016-09-20T03:00:00+05:00

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "ins1",
    "quiz":
      {
        "id": "1",
        "name": "Quiz 1",
        "startTime": "2016-02-20T03:00:00+05:00",
        "endTime": "2016-09-20T03:00:00+05:00"
      }
  }
}
```
---

### [DELETE] - /api/quiz
Deletes a quiz

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request.|
| quiz_id | null | <b>Instructor</b> | The id of the quiz to delete.|

#### Requests
| access_token | quiz_id |
|--------------|-----|
|<b>✓</b> | <b>✓</b> |

#### Example
[DELETE] - http://{dns}/api/quiz/?access_token=inst-1&quiz_id=1

#### Response
```json
{
  "status": "success"
}
```

---
## Question
---

### [GET] - /api/quiz/question
Gets a list of the question IDs that belong to a quiz

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request.|
| quiz_id | null | <b>Instructor</b> | The id of the quiz.|

#### Requests
| access_token | quiz_id | question_id | result |
|--------------|-----|-----|----|
|<b>✓</b> | <b>✓</b> | <b>x</b> | Returns a list of all of the question ids in the quiz. |
|<b>✓</b> | <b>✓</b> | <b>✓</b> | Returns the question with the given id in the quiz. |

#### Get Question IDs Example
[GET] - http://{dns}/api/quiz/question?access_token=inst-1&quiz_id=1

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "inst-1",
    "id": 1,
    "questionIds": [1,2,3]
  }
}
```
---

#### Get Question Example
[GET] - http://{dns}/api/quiz/question?access_token=inst-1&quiz_id=1&question_id=1

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "aa",
    "id": 2,
    "text": "What is your favorite color?",
    "choices": [
      "red",
      "blue",
      "green",
      "yellow"
    ]
  }
}
```
---

### [POST] - /api/quiz/question
Adds a question to a quiz

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request.|
| quiz_id | null | <b>Instructor</b> | The id of the quiz.|
| text | null | <b>Instructor</b> | The text of the question.|
| choices | null | <b>Instructor</b> | A comma-separated list containing the text of the answer options |
| answers | null | <b>Instructor</b> | A comma-separated list of Boolean values representing whether each option in the question is a correct choice or not. |

#### Requests
| access_token | quiz_id | text | choices | answers |
|--------------|-----|-----|-----|-----|
| <b>✓</b> | <b>✓</b> | <b>✓</b> | <b>✓</b> | <b>✓</b> |

#### Example
[POST] - http://{dns}/api/quiz/question?access_token=inst-1&quiz_id=1&text=What+is+your+favorite+color%3F&choices=Red,Blue,Green,Orange&answers=True,False,False,False

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "inst-1",
    "id": 1
  }
}
```
---