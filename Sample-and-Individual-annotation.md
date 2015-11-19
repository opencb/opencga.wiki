
## Overview

One of the more useful features of Catalog is the sample and individual annotation. You can define your sets of variables and fill this variables many times for samples or individuals.

<a href="https://www.lucidchart.com/publicSegments/view/554ca520-a564-494c-9321-0e7e0a004a17/image.png">
<img src="https://www.lucidchart.com/publicSegments/view/554ca520-a564-494c-9321-0e7e0a004a17/image.png" width="50%">
</a>

#### 1- Create a Variable Set


``` json
[
  {
    "id": "KEY_boolean",
    "type": "BOOLEAN",
    "defaultValue": false,
    "required": true,
    "rank": 0,
    "description": "A boolean variable"
  }, {
    "id": "KEY_cat",
    "type": "CATEGORICAL",
    "defaultValue": "VAL1",
    "required": false,
    "multiValue": true,
    "allowedValues": [
      "VAL1", "VAL2", "VAL3"
    ],
    "rank": 1,
    "description": "An array of categorical values"
  }, {
    "id": "KEY_numeric",
    "type": "NUMERIC",
    "required": false,
    "allowedValues": [
      "VAL1", "VAL2", "VAL3"
    ],
    "rank": 2,
    "dependsOn" : "KEY_boolean",
    "description": "A numeric only allowed when \"KEY_boolean\" is true"
  }
]
```

#### 2- Annotate a Sample or Individual

#### 3- Update Annotations

<!-- https://github.com/opencb/opencga/commit/062eb1ba5abf1f7a292c8fb6710f2272ac0e880d -->

#### 4- Delete Annotations

#### 5- Loading a Pedigree file
