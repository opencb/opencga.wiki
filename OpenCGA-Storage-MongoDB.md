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
           "fid" : 4, "attrs" : {}
        }, {
           "fid" : 5, "attrs" : {} 
        }
      ]
    } 
  ], 
  "annotation" : [ {
     "id" : "?",
     "ct" : [ {  } ],
     ...
  } ]
  "stats" : [ {
      "sid" : 3,
      "cid": 6,
      ...
  } ]
}
```
### Alignment Storage

##### MongoDB Schema
