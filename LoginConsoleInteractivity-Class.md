# `LoginConsoleInteractivity` (subclass of `LoginEngine`)

## Notes:
The objects have an attribute `account` which is intended to store either a `NoneType`, meaning that they are not logged in, or a `str` representing the name of the account that they are logged into. In all of the UI functions, after the user finishes, it calls into `UIMain`. It also has an attribute `UNrestrict`, which determines what shall be passed as `UNprohibited` when calling the inherited `Register`. 
Methods will now be listed, in the format `returnType methodName(parameterType parameterName, param2Type, param2Name)`. The `self` parameter will not be included.

## `NoneType __init__(str|list UNrestrict)`
Basic constructor, calling the parent constructor and initializing some variables.

## `NoneType UILogin(bool v=False)`
Gives a console-based interface allowing a user to attempt to login, setting the attribute `account` in the process. `v` controls whether or not to output some extra \[debugging\] information that should not be shown in a production system.

## `NoneType UIRegister(bool v=False)`
Gives a console-based interface allowing a user to attempt to register an account, editing the attribute `db` in the process. `v` controls whether or not to output some extra \[debugging\] information that should not be shown in a production system.

## `NoneType UIReadData(bool v=False)`
Gives a console-based interface allowing a user to read the data associated with the account that they are logged in as. `v` controls whether or not to output some extra \[debugging\] information that should not be shown in a production system.

## `NoneType UIWriteData(bool v=False)`
Gives a console-based interface allowing a user to attempt to edit an item in the data associated with the account that they are logged in as. `v` controls whether or not to output some extra \[debugging\] information that should not be shown in a production system.

## `NoneType UIAppendData(bool v=False)`
Gives a console-based interface allowing a user to attempt to append an item to the list of data items associated with the account that they are logged in as. `v` controls whether or not to output some extra \[debugging\] information that should not be shown in a production system.

## `NoneType UIChangePassword(bool v=False)`
Gives a console-based interface allowing a user to attempt to change the password stored (in salted+hashed form, of course) in the database associated with their account (but only if they correctly enter the old password). `v` controls whether or not to output some extra \[debugging\] information that should not be shown in a production system.

## `NoneType UIMain(bool v=False)`
Gives a console-based interface allowing a user to access the other `UI...` functions, or to exit the function. When other `UI...` functions are exited, it returns to this one. `v` controls whether or not to output some extra \[debugging\] information that should not be shown in a production system.
