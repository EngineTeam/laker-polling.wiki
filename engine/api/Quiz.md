# Quiz API Endpoints document
## Endpoints

##### Quiz
+ [GET]   - /api/quiz
+ [POST]   - /api/quiz
+ [DELETE]  -/api/quiz

##### Grades
+ [GET]   - /api/quiz/grades

##### Submissions
+ [GET]   - /api/quiz/submission
+ [POST]  - /api/quiz/submission

##### Questions
+ [GET]   - /api/quiz/question
+ [POST]    - /api/quiz/question
+ [PUT]   - /api/quiz/question/answer

##### File
+ [GET]   -/api/quiz/file/grades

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
| start_timestamp | null | <b>Instructor</b>| A timestamp formatted as UNIX time in milliseconds indicating when the quiz will open.|
| end_timestamp | null | <b>Instructor</b>| A timestamp formatted as UNIX time in milliseconds indicating when the quiz will close.|

#### Requests
| access_token | course_id | name | start_timestamp | end_timestamp |
|--------------|-----|-----|-----|-----|
|<b>✓</b> | <b>✓</b> | <b>optional</b> | <b>✓</b> | <b>✓</b> |

#### Example
[POST] - {dns}/api/quiz?access_token=inst-1&course_id=1&start_timestamp=1514847600&end_timestamp=1515020400

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "inst-1",
    "courseId": 1,
    "students": {
      "id": 4,
      "name": null,
      "startDate": "2018-01-01T23:00:00Z",
      "endDate": "2018-01-03T23:00:00Z"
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
## Grades
---

### [GET] - /api/quiz/grades
Gets student's grades for the quiz

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Student,</b> <b>Instructor</b> | The access token of the user making the request.|
| quiz_id | null | <b>Student,</b> <b>Instructor</b> | The id of the quiz.|
| user_id | null | <b>Student,</b> <b>Instructor</b> | The id of the student.|


#### Requests
| access_token | quiz_id | user_id | result |
|--------------|-----|-----|-----|
|<b>✓</b> | <b>✓</b> | <b>x</b> | Must be an Instructor. Returns the quiz grades for all students in the course. |
|<b>✓</b> | <b>✓</b> | <b>✓</b> | Must be an Instructor or the student with the given user id. Returns the quiz grade for the specific student.| 

#### Example
[GET] - http://{dns}/api/quiz/grades?access_token=inst-1&quiz_id=1

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "inst-1",
    "quizId": 1,
    "grades": [ 
      {
        "id" : 1,
        "first": "Zack",
        "last": "Brown",
        "name" : "Zack Brown",
        "email": "zb@oswego.com",
        "grade": "0.72"
      },
      {
        "id" : 2,
        "first": "John",
        "last": "Smith",
        "name" : "John Smith",
        "email": "jsmith27@oswego.com",
        "grade": "0.98"
      }
    ]
  }
}
```

---
## Submission
---

### [GET] - /api/quiz/submission
Gets a quiz submission for a student

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Student</b> | The access token of the user making the request.|
| quiz_id | null | <b>Student</b> | The id of the quiz.|

#### Requests
| access_token | quiz_id |
|--------------|-----|
|<b>✓</b> | <b>✓</b> |

#### Example
[GET] - http://{dns}/api/quiz/submission?access_token=stud-1&quiz_id=1

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "stud-1",
    "submission": {
      "timestamp": "2017-04-22T04:23:20Z",
      "quizID": 2,
      "studentEmail": "johndoe@oswego.edu"
    }
  }
}
```
---

### [POST] - /api/quiz/submission
Creates a quiz submission for the given quiz

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request.|
| quiz_id | null | <b>Instructor</b> | The id of the quiz.|

#### Requests
| access_token | quiz_id |
|--------------|-----|
| <b>✓</b> | <b>✓</b> |

#### Example
[POST] - http://{dns}/api/quiz/submission?access_token=stud-1&quiz_id=1

#### Response
```json
{
  "status": "success",
  "data": {
    "accessToken": "stud-1",
    "submission": {
      "timestamp": "2017-04-22T04:23:20Z",
      "quizID": 2,
      "studentEmail": "johndoe@oswego.edu"
    }
  }
}
```

---
## Question
---

### [GET] - /api/quiz/question
Gets a question data for a quiz

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Student,</b> <b>Instructor</b> | The access token of the user making the request.|
| quiz_id | null | <b>Student,</b> <b>Instructor</b> | The id of the quiz.|
| question_id | null |  <b>Student,</b> <b>Instructor</b> | The id of the question.|

#### Requests
| access_token | quiz_id | question_id | result |
|--------------|-----|-----|----|
|<b>✓</b> | <b>✓</b> | <b>x</b> | Returns a list of all of the question ids in the quiz. |
|<b>✓</b> | <b>✓</b> | <b>✓</b> | If the quiz is open or the requesting user is the instructor of the course returns the question with the given id in the quiz. Otherwise returns a 401 Unauthorized error. |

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

### [PUT] - /api/quiz/question/answer

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|
| access_token | null | <b>Student</b> | The access token of the user making the request.|
| quiz_id | null | <b>Student</b> | The id of the quiz
| question_id | null | <b>Student</b> | The id of the question.|
| answer | null | <b>Student</b> | A comma-separated list of Boolean values representing the options chosen.|

#### Requests
| access_token | quiz_id | question_id | answer |
|--------------|-----|------|-----|
|<b>✓</b> | <b>✓</b> | <b>✓</b> | <b>✓</b> |

#### Example
[PUT] - http://{dns}/api/quiz/question/answer?access_token=aa&quiz_id=1&question_id=1&answer=true,false,false,false

#### Response
```json
{
  "status": "success",
  "access_token": "aa"
}
```

---
## Quiz - File
---

### [GET] - /api/quiz/file/grades
Returns a csv file containing the grades for all quizzes in the course

#### Parameters
| Parameter | default | Role Required | Description |
|-----------|---------|---------------|-------------|
| access_token | null | <b>Instructor</b> | The access token of the user making the request.|
| course_id | null | <b>Instructor</b> | The id of the course. |

#### Requests
| access_token | course_id | result |
|--------------|-----------|--------|
| <b>✓</b> | <b>✓</b> | Returns a csv file containing the grades for all quizzes in the course.|

#### Example
[GET] - http://{dns}/api/quiz/file/grades?access_token=ffff&course_id=3333

#### Response
CSV file of the format below.

|   Name   | Email | Quiz 1 | Quiz 2 | Average |
|----------|-------|-----------|-----------|-----------|
| John Doe | johndoe@oswego.edu |  0.98 | 0.75 | 0.87 |
| Ty Ler | tyler@oswego.edu | 0.55 | 0.69 | 0.62 |