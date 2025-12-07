## Design
Manager class for reading objects

## Class members
### Fields and Properties
ReadingManager has three fields used for dependency injection from
- The interface IDataService
- The service class TarotService
- The service class SpreadService

### Constructors
The ReadingManager class has only one constructor, that uses constructor injection for the fields.

### Methods
#### CreateReading()
Method to create readings. 
Starts by validating the users existence, then checks whether the user is trying to get a daily reading and if they have done so before today (if yes, they get denied), creates a reading, saves it in the JSON file and returns the reading.


