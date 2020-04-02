* Put docstrings for all functions
* Make operations on unsupported type an error instead of a debug message. (BANK 01 WAS STRING VALUE, WHICH IS UNSUPPORTED BY XOR INSTRUCTION / BANK 02 HAS NO VALUE, WHICH IS NEEDED FOR XOR INSTRUCTION).
* Add --lineno flag. Knows ahead of time how many digits all lines will take, so if 100 lines, %03i for line no. If 10 lines, %02i, etc.