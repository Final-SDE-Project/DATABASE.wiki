#Database Service
This layer communicates directly with the local database (SQLite DB). The Database consists of 4 tables:
* Person
* HealthMeasureHistory
* MeasureDefinition
* Goal

Current health measures and latest goals can be extracted from 'HealthMeasureHistory' and 'Goal' tables as well as history of them. Most of these queries have been implemented in the 'DATA ACCESS LAYER' of this server.

WSDL location: https://sde-database.herokuapp.com/ws/people?wsdl

##Supported Methods
* public List<Person> readPersonList();
* public Person readPerson(Long id);
* public void updatePerson(Person person);
* public Person createPerson(Person person);
* public void deletePerson( Person person);
* public List<HealthMeasureHistory> readPersonHistory( Long idPerson, String measureType);
* public List<String> readMeasureTypes();
* public HealthMeasureHistory readPersonMeasure( Long idPerson, String measureType, Long mid);
* public HealthMeasureHistory savePersonMeasure( Long id, HealthMeasureHistory healthMeasureHistory);
* public HealthMeasureHistory updatePersonMeasure(Long id, HealthMeasureHistory healthMeasureHistory);
* public MeasureDefinition readMeasureType(String measureType);
* public List<HealthMeasureHistory> readMeasureHistoriesByDate(Long idPerson, String measureType, Date before, Date after);
* public Goal updateGoal(Goal goal);
* public List<Goal> readGoalList(Long id);
* public List<Goal> readLatestGoalList(Long id);
* public Goal saveGoal(Goal goal);


