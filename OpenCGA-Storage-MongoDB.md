### Overview

### Variant Storage

##### MongoDB Schema

``` json
{
  "_id" : "22_1234_A_T",
  "chromosome" : "1",
  "start" : 1234,
  "end" : 1234,
  "reference" : "A",
  "alternate" : "T",
  "studies" : [
    {
      "sid" : 3,
      "gt": {
        "0|1" : [54, 78, 254, 623],
        "1|1" : [84, 89, 156],
        "?/?" : [110,111,112,113,114,115,116,117,118,119,120]
      },
      "files" : [ 
        { 
           "fid" : 4,
           "attrs" : {}
        }, {
           "fid" : 5,
           "attrs" : {}
        }
      ]
    } 
  ], 
  "stats" : [ {
      "sid" : 3,
      "cid": 6,
      "maf": 0.00638977624475956,
      "mgf": 0,
      "mafAl": "T",
      "mgfGf": "1|1",
      "missAl": 0,
      "missGt": 0,
      "numGt": {
        "0/0" : 562,
        "1|1" : 3,
        "0|1" : 4,
      }
  } ],

  "annotation" : [ {
     "id" : "?",
     "ct" : [ {  } ],
     ...
  } ],
  "customAnnotation" : {
  }
}
```
### Alignment Storage

##### MongoDB Schema
