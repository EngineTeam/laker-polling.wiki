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

#### Example
[POST] - http://{dns}/api/question/create?

#### Response
```json
{
  "status": "success",
  "data": {
      }
  }
}
```
---

### [PUT] - /api/question/change
Changes the active status of the question.

#### Parameters
| Parameter | Default |Role Required| Description |
|-----------|---------|-------------|-------------|


#### Requests

#### Example
[UT] - http://{dns}/api/question/change

#### Response
```json
{
  "status": "success",
  "data": {
    }
  }
}
```

---
## Answer
---
