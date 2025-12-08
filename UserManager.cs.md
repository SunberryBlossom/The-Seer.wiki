## Design
Manager class for user objects

## Class members
### Fields and Properties
UserManager has four fields, where three are used for dependency injection
- The interface IDataService
- The service class TarotService
- The service class SpreadService

The fourth is _currentUser, a private field to store a User? object

### Constructors
The UserManager class has only one constructor, that uses constructor injection for the fields. Always intially sets the _currentUser field to null, since no one is logged in initially.

### Methods
#### Login()
Method to log in a user. Fetches user object that matcher the username inputted as argument. If no match is found, null is returned. If a user is found, verifies the inputted password against the saved hashed password through the app's crypto service. If both username and password matches, the last login is updated, the user is being saved/updated in the dataservice, _currentUser is updated and the user obejct is returned.
If password is _incorrect_, the method returns null.

#### NewUser()
Validates if the input for username, password and email are according to app standards through helper methods, checks whether the username already exists or not, hashes the password according to PBKDF2 and saves the user object to JSON-file. Returns true if everything worked out, returns false if any validation fails or username is already in use.

#### Logout()
Changes the _currentUser field to null.

#### GetCurrentUser()
Returns the _currentUser current value.