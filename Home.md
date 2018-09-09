# Local DB Service :
The LocalDBService stores the persistent data of the application. There are 4 main classes used by the application:
*  Person : It represent the user of the application. This class has 7 fields
    1. idPerson : the unique identifier of the person
    2. firstname : the first name of the user
    3. secondname : the surname of the user
    4. birthdate : the birthdate of the user, saved as string
    5. sex : the sex of the user
    6. nationality : the nationality of the user, saved as string
    7. birthplace : the place of birth of the user
    
* Place : It stores the places saved by the user inside the application. It has 6 fields:
    1. idPlace : an unique identifier for the Place class,
    2. idPerson : a foreign key linked to hte person that entered that place,
    3. idPlaceType : a foreign key used to save the type of place saved,
    4. location : a string indicating the location of this place,
    5. date : the date of insertion of this place,
    6. name : a name for this place, can be different from location (Es. location = ‘Trento’, name=’Home’)
* PlaceType : 
   1. idPlaceType : an unique identifier fot he Place type,
   2. type : the name of the type stored
* Suggestion :
  1. idSuggestion : the unique identifier of the suggestion,
  2. idPerson : the reference to the person that requested the suggestion,
  3. location : the location that the suggestion suggest to visit,
  4. date : the date of creation of this suggestion,
  5. title : the title used to reference this suggestion inside the application,
  6. description : a text field associated containig the message of the suggestion,
  7. evaluation : an evaluation to the suggestion
 
