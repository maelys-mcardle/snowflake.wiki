* Max 128 char line, parameters. Warning if line exceeds that.
* Keep comments in the !!! instructions, so they can be printed (see your-name.sn)
* Create end-to-end tests
* Implement instruction_if_equal / instruction_if_not_equal for arrays.
* Finish implementing copy_array.
* Put docstrings for all functions
* Create increment_instruction(), skip_next_instruction(), and go_to_instruction() functions.
* get_array_item(program->instructions, instruction_pointer) -> get_instruction() function.
* typedef ArrayIndex InstructionPointer;
* Create print_instruction.c in core. Outputs instruction line to char *.