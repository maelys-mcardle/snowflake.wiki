* Max 128 char line, parameters. Warning if line exceeds that.
* Keep comments in the instructions, so they can be printed.
* Update instructions for arrays to mirror those in documentation.
* Create end-to-end tests
* Implement instruction_if_equal / instruction_if_not_equal for arrays.
* Finish implementing copy_array.
* Combined array type for program->banks and bank->value->array
* Put docstrings for all functions
* Create increment_instruction(), skip_next_instruction(), and go_to_instruction() functions.
* Create parse/execute/common directories in core.
  * parse/
  * parse/headers
  * common/
  * common/headers
  * run/
  * run/headers
  * platform/linux
  * platform/headers