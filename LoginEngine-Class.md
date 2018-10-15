# `LoginEngine` (subclass of `object`)

## Notes:
The objects have an attribute `db` which is intended to store a list of dicts, in which each dict has items with keys of "username" (storing a string - the username), "salt" (storing a string - the salt), "hashedPassword" (storing a string - the password, salted and hashed), and "extra" (storing a tuple - user's data).
Methods will now be listed, in the format `returnType methodName(parameterType parameterName, param2Type, param2Name)`. The `self` parameter will not be included.

## `NoneType __init__()`
Basic constructor, initializing some variables.

## `str SaltGen()`
Generates a salt suitable for the hashing algorithm.

## `str Encrypt(str content)`
Runs the SHA512 hashing algorithm using `content`.

## `int AccountFind(str username)`
Searches through the loaded database for account data with a username equal to `username`. Returns the index of it if it is found; if it is not found, it returns -1.

## `str Login(str username, str password)`
Attempts to log in using the loaded database - returns a status string according to what happened with that - out of the self-explanatory set of "SuccessfulLogin", "IncorrectPassword", and "UserDoesNotExists".

## `str Register(str username, str password, str|list UNprohibited, tuple extra)`
Attempts to register an account into the database with the data as given in the arguments - `UNprohibited` defines what characters are not allowed in usernames, `extra` contains the user data to store with the account. It returns a status string according to what happened out of the self-explanatory set of "SuccessfulRegister", "UsernameTaken", "EmptyUsername", and "InvalidCharInUsername".

## `str ChangePassword(str username, str oldPassword, str newPassword)`
Attempts to change the password associated with the account specified by `username` to `newPassword`, but will only work if `oldPassword` is the correct current password. It returns a self-explanatory status string out of "InvalidLogin", "SuccessfulPasswordChange". It also generates a new salt when changing the password.