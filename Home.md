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

/