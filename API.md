## GET All Employees
``` /api/Employee ```
### Response Body
``` javascript
[
  {
    "employeeId": 1,
    "firstName": "Justin",
    "lastName": "Loveless",
    "salary": 52000,
    "dependants": [
      {
        "dependantId": 1,
        "firstName": "Paula",
        "lastName": "Loveless",
        "relationship": 0
      },
      {
        "dependantId": 2,
        "firstName": "Mildred",
        "lastName": "Loveless",
        "relationship": 1
      }
    ]
  },
  {
    "employeeId": 2,
    "firstName": "Nicholas",
    "lastName": "Lee",
    "salary": 52000,
    "dependants": []
  },
  ...
]
```
## GET An Employee
``` /api/Employee/{id} ```
### Response Body
``` Javascript
{
  "employeeId": 1,
  "firstName": "Justin",
  "lastName": "Loveless",
  "salary": 52000,
  "dependants": [
    {
      "dependantId": 1,
      "firstName": "Paula",
      "lastName": "Loveless",
      "relationship": 0
    },
    {
      "dependantId": 2,
      "firstName": "Mildred",
      "lastName": "Loveless",
      "relationship": 1
    }
  ]
}
```
### Error Response
Returns Not Found
## POST An Employee
``` /api/Employee ```
### Request Body
``` javascript
{
  "employeeId": 0,
  "firstName": "string",
  "lastName": "string",
  "salary": 0,
  "dependants": [
    {
      "dependantId": 0,
      "firstName": "string",
      "lastName": "string",
      "relationship": 0
    }
  ]
}
```
### Response Body
Returns No Content
## PUT An Employee Salary
``` /api/Employee/{id}?salary=[decimal] ```
### Response Body
Returns No Content
## DELETE An Employee
``` /api/Employee/{id} ```
### Response Body
Returns No Content

## POST A Dependant
``` /api/Dependant ```
### Request Body:
``` javascript
{
  "dependantId": 0,
  "employeeId": 0,
  "firstName": "string",
  "lastName": "string",
  "relationship": 0
}
```
### Response Body:
No Content
## DELETE A Dependant
``` /api/Dependant?dependantId=[integer]&employeeId=[integer] ```
### Response Body:
No Content
## GET Total Cost Of Benefits
``` /api/Calculate/total ```
### Response Body
Returns a single integer
```
8300
```
## GET Cost Of Benefits For Employee
``` /api/Calculate/employee/{id} ```
### Response Body
``` javascript
{
  "employeeId": 1,
  "totalDeductions": 2000,
  "totalDiscounts": 0,
  "grossPaycheck": 2000,
  "netPaycheck": 1923.08
}
```
