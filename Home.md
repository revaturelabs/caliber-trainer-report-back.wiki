Welcome to the caliber-trainer-report-back wiki!

Spring Endpoints 

 /TechnicalStatusPerBatch

```json
{
   "batchId":[
      "Ix2x2UAB",
      "2ehKRAAY",
      "2rgIVAAY",
      "2rUNwAAM"
   ],
   "batchName":[
      "1804  Apr16 -2",
      "1909 Sep30 Other",
      "1903 Mar04 Full Stack Java/JEE",
      "1901 Jan06 Other"
   ],
   "technicalStatus":[
      [0, 1, 7, 0, 0],
      [1, 6, 6, 0, 0],
      [4, 6, 1, 0, 0],
      [0, 3, 4, 0, 1]
   ]
}
```
In regards to the technicalStatus array:\
Each number represents the total technical status rating for the given batch.\
* element 0 = poor
* element 1 = good
* element 2 = average
* element 3 = superstar
* element 4 = undefined...there was no rating\

Using the first array of technical status's as an example
* [0, 1, 7, 0, 0]
* There were:
* 0 poor ratings
* 1 good rating
* 7 average ratings
* 0 superstar ratings
* 0 undefined ratings

***
/TechnicalStatusByWeek

[ { "batchName":"1804 Apr16 -2", "goodPercent":100, "averagePercent":0, "poorPercent":0, "superstarPercent":0, "nullPercent":0, "categories": ["AWS","Hibernate"], "week":"5" }, ... ]

***


/AssessmentByCategory

{"categories":[{"id":1,"name":"Java"},{"id":2,"name":"SQL"},{"id":3,"name":"JavaScript"},{"id":4,"name":"Servlet"},{"id":5,"name":"Hibernate"},{"id":6,"name":"AWS"},{"id":7,"name":"Testing"},{"id":8,"name":"REST"},{"id":9,"name":"Agile"},{"id":10,"name":"Spring"},{"id":11,"name":"Microservices"},{"id":12,"name":"JVM"},{"id":13,"name":"DevOps"},{"id":14,"name":"Performance Testing"}],"average":[[78.00886,80.771904,81.78999],[85.072495,82.31,83.08],[78.604996,80.58,0.0],[74.255,76.03,75.77],[74.465,81.15,0.0],[81.65,0.0,0.0],[73.38,77.69,0.0],[72.52,80.38,0.0],[79.9,79.13,0.0],[70.16,59.44,0.0],[74.21,0.0,0.0],[72.44,72.06,0.0],[70.81,77.94,0.0],[73.47,76.47,0.0]]}


Array of categories and array of the associated average assessment scores across all batches. Assessment scores are returned by the type of assessment [Exam, Verbal, Presentation]. 
***

/AssessScoresByCategoryAllBatches/{category}

{
"batches":[{"batchId":"Ix2x2UAB","batchName":"1804  Apr16 -2","assessments":[76.1,81.35],"weights":[100,100]},{"batchId":"2rUNwAAM","batchName":"1901 Jan06 Other","assessments":[78.15,67.53,80.12,80.45],"weights":[100,100,100,100]},{"batchId":"2rgIVAAY","batchName":"1903 Mar04 Full Stack Java/JEE","assessments":[81.62,73.84,83.13],"weights":[100,100,100]},
{"batchId":"2ehKRAAY","batchName":"1909 Sep30 Other","assessments":[79.52,83.13,90.29,76.73,91.2,77.98,83.93,80.8,79.73],"weights":[100,100,75,125,100,100,100,100,100]}],"aType":"java"
}


/Trend for QC technical status for an individual category across batches.
```json
{
  "categories": [
    {
      "category": "java",
      "batches": [
        {
          "Name": "batch1",
          "technicalScore": 0
        },
        {
          "Name": "batch2",
          "technicalScore": 1
        },
        {
          "Name": "batch3",
          "technicalScore": 2
        },
        {
          "Name": "batch4",
          "technicalScore": 3
        }
      ]
    },
    {
      "category": "SQL",
      "batches": [
        {
          "Name": "batch1",
          "technicalScore": 0
        },
        {
          "Name": "batch2",
          "technicalScore": 1
        },
        {
          "Name": "batch3",
          "technicalScore": 2
        },
        {
          "Name": "batch4",
          "technicalScore": 3
        }
      ]
    },
    {
      "category": "JavaScript",
      "batches": [
        {
          "Name": "batch1",
          "technicalScore": 0
        },
        {
          "Name": "batch2",
          "technicalScore": 1
        },
        {
          "Name": "batch3",
          "technicalScore": 2
        },
        {
          "Name": "batch4",
          "technicalScore": 3
        }
      ]
    }
  ]
}
```

/Assessment scores according to batch

```json
{  
  "Batches": [
    {
    "name": "1804 Aprl 16 -2",
    "AssesmentScores": [
      {
        "ExamScore": 83,
        "ProjectScore": 0,
        "VerbalScore": 93
      }
    ]
  },  
  {
    "name": "1909 spot30 other",
    "AssesmentScores": [
      {
        "ExamScore": 23,
        "ProjectScore": 5,
        "VerbalScore": 78
      }
    ]
  }
 ]
}
```

/Trend for assessment scores for one category across batches
```json
{
  "categories": [
    {
      "name": "java",
      "batches": [
        {
          "name": "1901 jan 06 other",
          "score": 83
        },
        {
          "name": "1903 sept30 java",
          "score": 84
        }
      ]
    },
    {
      "name": "javascript",
      "batches": [
        {
          "name": "1901 jan 06 other",
          "score": 83
        }
      ]
    },
    {
      "name": "etc",
      "batches": [
        {
          "name": "1901 jan 06 other",
          "score": 83
        }
      ]
    }
  ]
}
```


This is an example of the JSON sent when grabbing the Java category.
It grabs all of the assessments and their weights in that category over all the weeks of that particular batch.

***

_/JSONController_
> _HTTP POST METHOD_\
> Used to add new Trainer data in JSON format.