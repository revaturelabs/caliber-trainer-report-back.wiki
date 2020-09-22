# Backend Caliber Endpoints
----------------
These are the specific endpoints used to create get requests in the backend to avoid CORS header issues. What we are doing is routing the Caliber API through our EC2 backend in order to create our own endpoints. 

## QCNotesController

***

`/QCNote/qcNotes/{id}`

### public String getQCNotesByBatchId(@PathVariable("id") String batchId)

**Description**: Retrieve QCnotes based on the Batch ID

**Parameters** : batchId

**Return**: JSON of qcNotes

```json
[
    {
        "noteId": 1,

        "noteContent": "Mock Note 1",

        "noteType": "Trainee",

        "weekNumber": 1,

        "batchId": "TR-1345",

        "traineeId": "SF-4941",

        "createdOn": null,

        "lastUpdated": null

    },
,,,] 
```



***

`/QCNote/qcNote/{batch}/category/{week}`

### public String getCategoryByWeek(@PathVariable("batch") String batchId, @PathVariable("week") int week)
**Description**: Retrieve topic Categories by the specific week 

**Parameters**: String batchID, week

**Return**:  JSON categories based on the week of that batch
```json
[
    {
        "id": 1,
        "batchId": "TR-1345",
        "week": 1,
        "categoryId": 1,
        "skillCategory": "Java"
    }
]
```

***

## TrainerController

***


`/Trainer/trainer`

### public String getEndpointTrainers()

**Description**: gets a list of all the trainers and their information

**Parameters**: None

**Return**: JSON of trainers
'
```json
[
    {
        "firstName": "Mock 1223",
        "lastName": "Associate 1223",
        "email": "mock1223.employee906bb611-b2a8-4dce-b70f-94f5fd97da44@mock.com",
        "trainingBatches": [
            {
                "role": "ROLE_LEAD_TRAINER",
                "employee": {
                    "email": "mock1223.employee906bb611-b2a8-4dce-b70f-94f5fd97da44@mock.com",
                    "firstName": "Mock 1223",
                    "lastName": "Associate 1223"
                },
                "deletedAt": null
            }
        ],
        "tier": "ROLE_LEAD_TRAINER"
    },
```


***

## Batch Controller

***

`/Batch/batches`

### public String getEndpointBatchIdsByTrainerEmail(@RequestBody(required = true) String email)

**Description**: get batchIds based on the trainers email

**Parameters**: String email

**Return**: JSON of Batches
```json
[
    "TR-1611"
]
```

***


`/Batch/batch/{id}`
**public String getBatchById(@PathVariable("id") String batchId)**

**Description**: get a JSON of batch based on BatchID

**Parameters**: String BatchId

**Return**: JSON of Batch Information
```json
{
    "id": 223,
    "batchId": "TR-1345",
    "name": "Mock Batch 223",
    "startDate": "2018-05-07",
    "endDate": "2018-07-16",
    "skill": "PEGA",
    "location": "New York",
    "type": "Revature",
    "goodGrade": 70,
    "passingGrade": 80,
    "employeeAssignments": [
        {
            "role": "ROLE_LEAD_TRAINER",
            "employee": {
                "email": "mock1223.employee906bb611-b2a8-4dce-b70f-94f5fd97da44@mock.com",
                "firstName": "Mock 1223",
                "lastName": "Associate 1223"
            },
            "deletedAt": null
        }
    ],
    "associateAssignments": [
        {
            "trainingStatus": "Training",
            "associate": {
                "email": "mock5.associateaea29a7d-5e25-4efc-a773-9d45a9bac92a@mock.com",
                "salesforceId": "SF-4934",
                "firstName": "Mock 5",
                "lastName": "Associate 5",
                "flag": null
            },
],
    "currentWeek": 11
}

```

***


## Category Service

***

`/Category/category/{id}`

### public String getCategoryById(@PathVariable("id") int id)
**Description**: get a JSON of category based off of the category ID

**Parameters**: int id

**Return**: JSON of category
```json
{
"categoryId":1,

"skillCategory":"Java",

"active":true
}
```


***

## AssessmentController

***

`/Assessment/assessments/{batch}/{week}`
### public String getAssessmentsByBatchIdAndWeek(@PathVariable("batch") String batchId, @PathVariable("week") int week)

**Description**: get JSON of Assessments based on the week and the BatchID

**Parameters**: String BatchID, Week int

**Return**: JSON of Assessments from the batch and the week
```json
[
    {
        "assessmentId": 1,
        "rawScore": 100,
        "assessmentTitle": "Mock Assessment 1-0",
        "assessmentType": "Verbal",
        "weekNumber": 1,
        "batchId": "TR-1345",
        "assessmentCategory": 5,
        "assignmentDate": null
    },
    {
        "assessmentId": 2,
        "rawScore": 100,
        "assessmentTitle": "Mock Assessment 1-1",
        "assessmentType": "Project",
        "weekNumber": 1,
        "batchId": "TR-1345",
        "assessmentCategory": 33,
        "assignmentDate": null
    }
]
```

***


`/Assessment/assessment/grade/{assessmentId}`

### public String getAverageAssessmentGrade(@PathVariable("assessmentId") int assessmentId)

**Description**: Based on the assessment ID return the average score of those assessments

**Parameters**: int Assesment ID

**Return**: JSON with average score
```json

45.46148307621479

```


***

