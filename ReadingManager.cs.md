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

#### CanPerformDailyReading()
Method to check if user has already gotten a daily reading or not. 
Fetches the readings where the date matches today's date, goes through them to see if any of today's readings have been a daily reading. Returns false if user has already gotten a daily reading.

#### ValidateUserId()
Small helper method to validate if the user has a userId or not, to validate if user exists or not.

#### GetUserReadingHIstory()
Fetches all the readings logged on the current user. Returns a list of readings

#### GetReadingById()
Fetches a specific reading based on the readingId provided. Returns a reading that matches the reading ID provided, or null if no readings connected to the users own user ID matches.

#### GetReadingByType()
Fetches readings connected to the user, and returns only the readings that matches the spreadtype provided, i.e. only DailyReading readings.

#### GetSpread()
Fetches and returns the spread that matches the spreadtype provided as method argument.

#### GetAllAvailableSpreads()
Returns a generic enumerable of all available spreads.

#### GetTotalReadingCount()
Returns an int containing the amount of readings a user has gotten logged in the JSON file.

#### GetLastReadingDate()
Returns the DateTime of the last reading a user has logged in the JSON file.

#### GetReadingCountByType()
Returns a dictionary with the key-value pair of the spread type, and the int number of times the user has gotten that type of reading.