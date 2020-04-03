* Put docstrings for all functions
* Use one shared function to do all math operations, with an enum for the operation type
* Pass a function pointer to a simple function that does multiply/add/etc.
* Use same function for all the logical operations, using the same enum
* Replace malloc/strncpy in set_bank_string with new_string. Do that with all other invocations of malloc that create a string.