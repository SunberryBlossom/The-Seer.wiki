# Interface files
There are currently three interfaces in the app. All are described below, and are mostly used for dependency injection in classes throughout the app.

## IValidationService.cs
Has three method signatures:
1. bool IsValidUsername(string username, out string? errorMessage)
2. bool IsValidPassword(string password, out string? errorMessage)
3. bool IsValidEmail(string email, out string? errorMessage)

These are used for validation when creating user objects, and can be seen used in UserManager.cs.

## IDataService.cs
Has five method signatures:

1. User? GetUser(string username);
2. void SaveUser(User user);
3. List<User> GetAllUsers();
4. void SaveReading(Reading reading);
5. List<Reading> GetUserReadings(Guid userId);

These are used for handling data to and from JSON-files.

## ICryptographyService
Has two method signatures:

1. string HashPassword(string password);
2. bool VerifyPassword(string password, string hashedPassword);

These are used for PBKDF2-hashing and verification when creating and handling passwords for user objects.