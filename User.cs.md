## Design
Model class for each user object used in the application. Connected to a JSON file for storage.

## Class members

### Properties & Fields

#### Id
Public Guid property to store and ensure unique IDs.

#### Username
Public string to store username of the user object.

#### PasswordHash
Public string to store the PBKDF2-generated password hash for the user's password.

#### CreatedDate
Public DateTime to store when the user object was created for logging purposes.

#### LastLogin
Public DateTime? to store date for latest session the user was logged in.

#### NickName
Public string? to store a user set nickname if they wish to not be called by their username

#### Email
Public string to store Email.

### TwoAuthOpt
Public bool to opt in or out from Two-factor authentication  (2FA).

### Constructors
The class contains two constructors. One that takes values for each property as method parameters, and one that takes 0 parameters for JSON-deserialization.

### Methods
#### Setters and Update-methods
Within the User.cs there are numerous private setter methods and public update methods. Their logic is straightforward and easy to understand, therefore no documentation more than this will be provided as of now.