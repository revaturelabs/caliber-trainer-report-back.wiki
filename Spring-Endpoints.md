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

Using the first array of technical status's as the example [0, 1, 7, 0, 0]
* There were:
* 0 poor ratings
* 1 good rating
* 7 average ratings
* 0 superstar ratings
* 0 undefined ratings

/Goal JSON object
```json
{
  "Batches": [
    {
      "batchName": "1804  Apr16 -2",
      "batchId": "Ix2x2UAB",
      "technicalStatus": {
        "Poor": 0,
        "good": 1,
        "Average": 7,
        "Superstar": 0,
        "Undifined": 0
      }
    },
    {
      "batchName": "1804  Apr16 -2",
      "batchId": "Ix2x2UAB",
      "technicalStatus": {
        "Poor": 1,
        "good": 6,
        "Average": 6,
        "Superstar": 0,
        "Undifined": 0
      }
    }
  ]
}
```
***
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


***
/TechnicalStatusByWeek
```json
[
    {
        "category": "Java",
        "nullCount": 0,
        "poorCount": 0,
        "averageCount": 6,
        "goodCount": 6,
        "superstarCount": 0,
        "nullAvg": 0.0,
        "poorAvg": 0.0,
        "averageAvg": 50.0,
        "goodAvg": 50.0,
        "superstarAvg": 0.0
    },
    {
        "category": "SQL",
        "nullCount": 0,
        "poorCount": 1,
        "averageCount": 0,
        "goodCount": 3,
        "superstarCount": 0,
        "nullAvg": 0.0,
        "poorAvg": 25.0,
        "averageAvg": 0.0,
        "goodAvg": 75.0,
        "superstarAvg": 0.0
    },
]
```
An array of Category-Weeks  with both the count and average of the technical scores given for that category(from any batch of the trainer). If a week had multiple categories, the technical status counts as a data point in each of those categories. The data is grouped by category regardless if one batch had that category in week 1 and another had the same category in week 2; The Category-Week is referred to by the “category” field, regardless of the week number.

/Goal JSON
```json
[
  {
    "category": "Java",
    "averages": {
      "null": 0,
      "poor": 0,
      "average": 50,
      "good": 50,
      "superstar": 0
    },
    "counts": {
      "null": 0,
      "poor": 0,
      "average": 6,
      "good": 6,
      "superstar": 0
    }
  },
  {
    "category": "SQL",
    "averages": {
      "null": 0,
      "poor": 25,
      "average": 0,
      "good": 75,
      "superstar": 0
    },
    "counts": {
      "null": 0,
      "poor": 1,
      "average": 0,
      "good": 3,
      "superstar": 0
    }
  }
]
```
***
/AssessmentByBatch

```json
{
  "Batches": [
    {
      "batchId":"Ix2x2UAB",
      "name": "1804 Aprl 16 -2",
      "AssesmentScores": {
        "ExamScore": 83,
        "VerbalScore": 93,
        "PresentationScore": 88,
        "ProjectScore": 0,
        "OtherScore": 93
      }
    },
    {
      "batchId":"2ehKRAAY",
      "name": "1909 spot30 other",
      "AssesmentScores": {
        "ExamScore": 87,
        "VerbalScore": 93,
        "PresentationScore": 88,
        "ProjectScore": 77,
        "OtherScore": 0
      }
    }
  ]
}
```
***

/AssessmentByCategory
```json
{
   "categories":[
      {
         "id":1,
         "name":"Java"
      },
      {
         "id":2,
         "name":"SQL"
      },
      {
         "id":3,
         "name":"JavaScript"
      },
      {
         "id":4,
         "name":"Servlet"
      }
   ],
   "average":[
      [78.00886, 80.771904,81.78999, 77, 0],
      [85.072495,82.31, 83.08, 0, 88],
      [78.604996,80.58, 0.0, 88, 79],
      [74.255, 76.03, 75.77 , 0, 0]
   ]
}
```
Goal JSON object
```json
{
  "categories": [
    {
      "id": 1,
      "name": "Java",
      "average": {
        "exam": 78.00886,
        "verbal": 80.771904,
        "presentation": 81.78999
      }
    },
    {
      "id": 2,
      "name": "SQL",
      "average": {
        "exam": 85.072495,
        "verbal": 82.31,
        "presentation": 83.08
      }
    },
    {
      "id": 3,
      "name": "JavaScript",
      "average": {
        "exam": 78.604996,
        "verbal": 80.58,
        "presentation": 0
      }
    },
    {
      "id": 4,
      "name": "Servlet",
      "average": {
        "exam": 74.255,
        "verbal": 76.03,
        "presentation": 75.77
      }
    }
  ]
}
```

An array of categories and an array of the associated average assessment scores across all batches. Assessment scores are returned by the type of assessment [Exam, Verbal, Presentation]. 
***

/AssessScoresByCategoryAllBatches

```json
{
    "categories": [
        {
            "category": "Java",
            "batchAssessments": [
                {
                    "batchName": "1804  Apr16 -2",
                    "assessments": [
                        76.1,
                        81.35
                    ]
                },
                {
                    "batchName": "1901 Jan06 Other",
                    "assessments": [
                        78.15,
                        67.53,
                        80.12,
                        80.45
                    ]
                },
                {
                    "batchName": "1903 Mar04 Full Stack Java/JEE",
                    "assessments": [
                        81.62,
                        73.84,
                        83.13
                    ]
                },
                {
                    "batchName": "1909 Sep30 Other",
                    "assessments": [
                        79.52,
                        83.13,
                        90.29,
                        76.73,
                        91.2,
                        77.98,
                        83.93,
                        80.8,
                        79.73
                    ]
                }
            ]
        },
```
...continues for each category

An array of categories, which contains an array of batches, which holds the assessment scores for that particular batch on that particular category. Sent as one array with all categories to allow the front end to grab the available categories from the JSON.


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