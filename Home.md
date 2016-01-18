Welcome to the introsde-localDB wiki!

# Local Database Service

This layer communicates directly with the local database (SQLite DB). Mainly this service includes persistence and retrieval related tasks.

## WSDL file 

https://enigmatic-lowlands-7922.herokuapp.com/ws/people?wsdl

### Available SOAP services:

* updateGoal() - updating the goals
* getGoalsList() - reading all existing goals
* readPerson() - reading person's details (including current health profile details)
* updatePersonHealthMeasureHistory () - updating measure of health profile 
