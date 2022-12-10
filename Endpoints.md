# Get Question Categories 
**Request Method:** get 
**Request Path:** /api/audit/lpa_question_category/question_category 

# Create Question Category 
**Request Method:** post 
**Request Path:** /api/audit/lpa_question_category/question_category 
**Request Body:** 
```json 
 {
  "category_name": "string"
}
``` 


# Get Question Categories 
**Request Method:** get 
**Request Path:** /api/audit/lpa_question_category/question_category/{id} 

# Update Question Category 
**Request Method:** post 
**Request Path:** /api/audit/lpa_question_category/question_category/{id} 
**Request Body:** 
```json 
 {
  "category_name": "string"
}
``` 


# Delete Question Category 
**Request Method:** post 
**Request Path:** /api/audit/lpa_question_category/question_category/delete/{id} 
**Request Body:** 
```json 
 
``` 


# Get Lpa Questions 
**Request Method:** get 
**Request Path:** /api/audit/lpa_question/ 


# Get Lpa Question 
**Request Method:** get 
**Request Path:** /api/audit/lpa_question/{id} 

# Update Lpa Question 
**Request Method:** post 
**Request Path:** /api/audit/lpa_question/{id} 
**Request Body:** 
```json 
 {
  "question": "string",
  "description": "string",
  "category_id": 0,
  "layer_id": 0,
  "group_id": 0
}
``` 


# Create Lpa Question 
**Request Method:** post 
**Request Path:** /api/audit/lpa_question 
**Request Body:** 
```json 
{
  "question": "string",
  "description": "string",
  "category_id": 0,
  "layer_id": 0,
  "group_id": 0
} 
``` 


# Delete Question 
**Request Method:** post 
**Request Path:** /api/audit/lpa_question/delete/{id} 
**Request Body:** 
```json 
 
``` 


# Get All Audits 
**Request Method:** get 
**Request Path:** /api/audit/lpa_audit 

# Create Spontanous Lpa Audit 
**Request Method:** post 
**Request Path:** /api/audit/lpa_audit 
**Request Body:** 
```json 
 {
  "due_date": "string",
  "auditor": 0,
  "assigned_group": 0,
  "assigned_layer": 0,
  "question_count": 0
}
``` 


# Get Audit 
**Request Method:** get 
**Request Path:** /api/audit/lpa_audit/{id} 

# Update Audit 
**Request Method:** post 
**Request Path:** /api/audit/lpa_audit/{id} 
**Request Body:** 
```json 
{
  "due_date": "string",
  "auditor": 0,
  "assigned_group": 0,
  "assigned_layer": 0
} 
``` 


# Get Audits Of User 
**Request Method:** get 
**Request Path:** /api/audit/lpa_audit/open/{id} 


# Delete Audit 
**Request Method:** post 
**Request Path:** /api/audit/lpa_audit/delete/{id} 
**Request Body:** 
```json 
 
``` 


# Complete Audit 
**Request Method:** post 
**Request Path:** /api/audit/lpa_audit/complete/{id} 
**Request Body:** 
```json 
{
  "audited_user_id": 0,
  "answers": [
    {
      "question_id": 0,
      "answer_reason_id": 0,
      "answer": 0,
      "comment": "string"
    }
  ],
  "durations": [
    {
      "context": "string",
      "duration": 0
    }
  ]
} 
``` 


# Get Lpa Answer Reasons 
**Request Method:** get 
**Request Path:** /api/audit/lpa_answer/reason 

# Create Lpa Answer Reason 
**Request Method:** post 
**Request Path:** /api/audit/lpa_answer/reason 
**Request Body:** 
```json 
{
  "description": "string"
}
``` 


# Update Lpa Answer Reason 
**Request Method:** post 
**Request Path:** /api/audit/lpa_answer/reason/{id} 
**Request Body:** 
```json 
{
  "description": "string"
} 
``` 


# Delete Lpa Answer Reason 
**Request Method:** post 
**Request Path:** /api/audit/lpa_answer/reason/delete/{id} 
**Request Body:** 
```json 
 
``` 


# Get Rhytms 
**Request Method:** get 
**Request Path:** /api/audit/planned 

# Create Rhytm 
**Request Method:** post 
**Request Path:** /api/audit/planned 
**Request Body:** 
```json 
{
  "id": 0,
  "auditor_id": 0,
  "group_id": 0,
  "layer_id": 0,
  "question_count": 0,
  "recurrence_type": "string",
  "values": [
    "string"
  ]
} 
``` 


# Get Recurrence Types 
**Request Method:** get 
**Request Path:** /api/audit/planned/types 


# Get Recurrence Values 
**Request Method:** get 
**Request Path:** /api/audit/planned/values/{type} 


# Get Rhytm 
**Request Method:** get 
**Request Path:** /api/audit/planned/{id} 


# Healthcheck 
**Request Method:** get 
**Request Path:** /healthcheck 


# Healthcheck 
**Request Method:** get 
**Request Path:** / 



