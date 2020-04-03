* Put docstrings for all functions
* Use one shared function to do all math and logical operations, pass along a function pointer for the operation and type (int_add, float_add, string_add).
* Replace malloc/strncpy in set_bank_string with new_string. Do that with all other invocations of malloc that create a string.
* Create get_printable_instruction_line(), and put the append newline in that function as well.