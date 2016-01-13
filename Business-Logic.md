## Business Logic Endpoints

**GET /businesslogic/getAllPeople**
<br/>https://fast-tundra-9608.herokuapp.com/businesslogic/getAllPeople
* **Description** <br/>_It return back the basic information for each user in the system._
* **Success response**
 * **Code** 200
* **Error response**
 * **Code** 204
* **Sample Response** <br/>
```json
{
  "people": {
    "person": [
      {
        "lastname": "Antico",
        "firstname": "Tiziano",
        "idPerson": 1
      },
      {
        "lastname": "Rossi",
        "firstname": "Marco",
        "idPerson": 2
      },
      {
        "lastname": "Verdi",
        "firstname": "Linda",
        "idPerson": 3
      }
    ]
  }
}
```

<br/><br/>
**GET /businesslogic/getSinglePerson/{idPerson}**
<br/>https://fast-tundra-9608.herokuapp.com/businesslogic/getSinglePerson/1
* **Description** <br/>_It returns back the information related to a specified person_
* **Parameters**
 * idPerson - the id of the person you want to see the information
* **Format**
 * **Content-Type** application/json
* **Success response**
 * **Code** 200
* **Error response**
 * **Code** 204
* **Sample Response** <br/>
```json
{
  "person": {
    "Goals": {
      "Goal": [
        {
          "measureType": {
            "idMeasureDef": 1,
            "measureValueType": "double",
            "measureName": "weight"
          },
          "goalValue": 93,
          "idGoal": 1
        },
        {
          "measureType": {
            "idMeasureDef": 4,
            "measureValueType": "double",
            "measureName": "sleep"
          },
          "goalValue": 8,
          "idGoal": 2
        }
      ]
    },
    "username": "Tiziano92",
    "email": "tiziano.antico@gmail.com",
    "currentHealth": {
      "lifeStatus": [
        {
          "dateRegistered": "2015-12-22 00:00:00",
          "idMeasure": 1,
          "measureType": {
            "idMeasureDef": 1,
            "measureValueType": "double",
            "measureName": "weight"
          },
          "measureValue": 98
        },
        {
          "dateRegistered": "2015-12-22 00:00:00",
          "idMeasure": 4,
          "measureType": {
            "idMeasureDef": 4,
            "measureValueType": "double",
            "measureName": "sleep"
          },
          "measureValue": 6.5
        }
      ]
    },
    "birthdate": "1992-04-13 00:00:00",
    "lastname": "Antico",
    "firstname": "Tiziano",
    "idPerson": 1
  }
}
```

<br/><br/>
**GET /businesslogic/getResultComparison/{idPerson}/{measure}**
<br/>https://fast-tundra-9608.herokuapp.com/businesslogic/getResultComparison/1/weight
* **Description** <br/>_It compares the specified goal's measure value with the related value of the life status' measure._
* **Parameters**
 * idPerson - the id of the person you want to compare the measurement's information (goal and life status)
 * measure - the measure (sleep or weight) you want to make the comparison between goal's value and life status' value
* **Format**
 * **Content-Type** application/json
* **Success response**
 * **Code** 200
* **Error response**
 * **Code** 404
* **Sample Response** <br/>
```json
{
  "comparisonInfomation": {
    "result": "ok",
    "measure": "weight",
    "goalValue": 95,
    "lifeStatusValue": 97
  }
}
```