## Design
Service class for PBKDF2 encryption and verification. Connected to ICryptographyService interface.

## Class members

### Constants
The class has three constants:
* SaltSize set to 256 bits.
* HashSize set to 256 bits.
* Iteration set to 200 000.

### Constructors
The class has no explicitly created constructor. It uses the built in (parameter less) constructor instead.

### Methods
#### HashPassword()
Takes the inputted password passed in as a string argument, creates a randomized salt through the SaltSize constant, creates a hash with the inputted password, newly created salt, the hashSize constant and the SHA256 alghorithm. Creates two strings, one with the salt, one with the hash, and returns a concatenated string with iterations, the salt and the hash. _This_ is what gets saved as hashPassword in the user objected, ensuring no raw password is ever saved.

#### VerifyPassword()
Goes through the same process as HashPassword() with inputted tried password, compares the iteration-Hash-Salt string with the actual saved passwordHash. If match, return true, if not return false.
