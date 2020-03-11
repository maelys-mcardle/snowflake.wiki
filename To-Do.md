* Create has_period() function for is_float
* Add % LOG with root in BANK1, base in BANK2, answer in BANK1 / nth root.
* Add RND device, which stores random integer in BANK. Seed can be sent to device for PRNG.
* Create .print.expected and .run.expected files for test directory.
* # size function that gives size of string and array.
* Store function pointer in Instruction struct.

```
typedef struct {
    InstructionCode instruction;
    Parameters parameters;
} Instruction;
```

```
typedef struct {
    InstructionCode instruction;
    Parameters parameters;
    void (*execute)(Program *, Parameters *, int *);
} Instruction;

bool instruction_noop(Program *program, Parameters *parameters, int *instruction_pointer)
```