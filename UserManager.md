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
