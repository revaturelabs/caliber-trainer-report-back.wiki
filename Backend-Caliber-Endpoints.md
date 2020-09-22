# Backend Caliber Endpoints
----------------
These are the specific endpoints used to create get requests in the backend to avoid CORS header issues. What we are doing is routing the Caliber API through our EC2 backend in order to create our own endpoints. 

## QCNotesController

***

`/QCNote/qcNotes/{id}`

### public String getQCNotesByBatchId(@PathVariable("id") String batchId)

**Description**: Retrieve QCnotes based on the Batch ID

**Parameters** : batchId

**Return**: JSON of QCnotes


***

`/QCNote/qcNote/{batch}/category/{week}`

### public String getCategoryByWeek(@PathVariable("batch") String batchId, @PathVariable("week") int week)
**Description**: Retrieve topic Categories by the specific week 

**Parameters**: String batchID, week

**Return**:  JSON categories based on the week of that batch


***

## TrainerController

***


`/Trainer/trainer`

### public String getEndpointTrainers()

**Description**: gets a list of all the trainers and their information

**Parameters**: None

**Return**: JSON of trainers


***

## Batch Controller

***

`/Batch/batches`

### public String getEndpointBatchIdsByTrainerEmail(@RequestBody(required = true) String email)

**Description**: get batchIds based on the trainers email

**Parameters**: String email

**Return**: JSON of Batches

***


`/Batch/batch/{id}`
**public String getBatchById(@PathVariable("id") String batchId)**

**Description**: get a JSON of batch based on BatchID

**Parameters**: String BatchId

**Return**: JSON of Batch Information

***


## Category Service

***

`/Category/category/{id}`

### public String getQCNotesByBatchId(@PathVariable("id") int id)
**Description**: get a JSON of  QCnotes based off of the batch ID

**Parameters**: int id

**Return**: JSON of QcNotes


***

## AssessmentController

***

`/Assessment/assessments/{batch}/{week}`
### public String getAssessmentsByBatchIdAndWeek(@PathVariable("batch") String batchId, @PathVariable("week") int week)

**Description**: get JSON of Assessments based on the week and the BatchID

**Parameters**: String BatchID, Week int

**Return**: JSON of Assessments from the batch and the week

***


`/Assessment/assessment/grade/{assessmentId}`

### public String getAverageAssessmentGrade(@PathVariable("assessmentId") int assessmentId)

**Description**: Based on the assessment ID return the average score of those assessments

**Parameters**: int Assesment ID

**Return**: JSON with average score

***


## Rest Template Bean

***

### public RestTemplate restTemplate()

**Description**: Creates a bean to spawn a rest template

**Parameters**: None

**Return**: RestTemplate bean
