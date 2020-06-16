Welcome to the caliber-trainer-report-back wiki!

Spring Endpoints 

 /TechnicalStatusPerBatch

`{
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
}`
In regards to the technicalStatus array:
Each number represents the total technical status rating for the given batch. 
element 0 = poor
element 1 = good
element 2 = average
element 3 = superstar
element 4 = undefined...there was no rating

using the first array of technical status's as an example
[0, 1, 7, 0, 0]
There were:
0 poor ratings
1 good rating
7 average ratings
0 superstar ratings
0 undefined ratings

***
/TechnicalStatusByWeek

[ { "batchName":"1804 Apr16 -2", "goodPercent":100, "averagePercent":0, "poorPercent":0, "superstarPercent":0, "nullPercent":0, "categories": ["AWS","Hibernate"], "week":"5" }, ... ]

***


/AssessmentByCategory

{
"categories":
[{"id":1,"name":"Java"},{"id":2,"name":"SQL"},{"id":3,"name":"JavaScript"},{"id":4,"name":"Servlet"},{"id":5,"name":"Hibernate"},{"id":6,"name":"AWS"},{"id":7,"name":"Testing"},{"id":8,"name":"REST"},{"id":9,"name":"Agile"},{"id":10,"name":"Spring"},{"id":11,"name":"Microservices"},{"id":12,"name":"JVM"},{"id":13,"name":"DevOps"},{"id":14,"name":"Performance Testing"}],
"average":[80.570946,84.95729,79.520584,75.586075,77.35945,81.65,75.535,76.450005,79.51501,64.799995,74.21001,72.31334,74.375,74.96998]}

Array of categories and array of the associated average assessment score across all batches.
***

/AssessScoresByCategoryAllBatches/{category}

{
"batches":
[{"batchId":"Ix2x2UAB","batchName":"1804  Apr16 -2","assessments":[76.1,81.35]},
{"batchId":"2rUNwAAM","batchName":"1901 Jan06 Other","assessments":[78.15,67.53,80.12,80.45]},{"batchId":"2rgIVAAY","batchName":"1903 Mar04 Full Stack Java/JEE","assessments":[81.62,73.84,83.13]},{"batchId":"2ehKRAAY","batchName":"1909 Sep30 Other","assessments"
[79.52,83.13,90.29,76.73,91.2,77.98,83.93,80.8,79.73]}],"
aType":"java"
}

This is an example of the JSON sent when grabbing the Java category.
It grabs all of the assessments in that category over all the weeks of that particular batch.