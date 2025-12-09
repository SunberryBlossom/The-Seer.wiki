## Design
Service class inheriting from the IDataService interface. Handles loading and saving of data from and to JSON-files in the application

## Class members
### Fields and Properties
The class has seven fields. 

Four are strings, one of the strings (_repoDataDirectory) is nullable. 

Two are lists, one for User objects named _users, one for Reading objects named _readings.

One is a JsonSerializerOptions, setting WriteIndented to true for greater readability.

### Constructors
The app as one constructor which has zero parameters. Sets the fields through filepaths to JSON-files.

### Methods
#### GetUser()
Returns a User? object that matches the inputted username.

#### SaveUser()
void method that saves user if not already on JSON-file, and if already on file, updates the object in the JSON-file.

#### Getters and setters
The file has several getter and setter methods with simplistic code merely to fetch or update data.
- GetAllUsers()
- GetUserReadings()
- SaveReading()

#### LoadFromFile<T>()
Generic method that returns a type T list. If the file does not exist or the filePath is incorrect, returns a new list. If file exists and path is correct, the items in the JSON file will be deserialized and returned as a generic list.

#### SaveToFile<T>()
void method that tries to save a generic list to inputted filepath through serialization.

#### EnsureFileEcists()
Helper method that if no file exists at inputted filePath, creates a file at that destination.

#### FindRepoDataDirectory()
Helpermethod to localize the repository's data directory. This method is a part of an effort to update the data within the repository, not just within the built and debug version, mostly for my own amusement and live testing purposes

#### TryCopyToRepo()
void method that tries to copy data from runtime files to repo files.

#### Log()
Void method to give direct feedback when data has been logged.