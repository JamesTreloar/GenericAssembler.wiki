# Specification
The specification of the assembly is done with a JSON file.

To specify the instructions the json file requires several fields. The base fields are:

* InstructionLength
* OpCodeLength
* RegisterLength
* ImmediateLength
* AddressLength
* ShamtLength
* FunctLength

An example is bellow:

```json
{
  "InstructionLength": 16,
  "OpCodeLength": 4,
  "RegisterLength": 4,
  "ImmediateLength": 4,
  "AddressLength": 12,
  "ShamtLength": 0,
  "FunctLength": 0
}
```

Because of the MIPS instruction formats:
* ```OpCodeLength + 3*RegisterLength + ShamtLength + FunctLength = InstructionLength```
* ```OpCodeLength + 2*RegisterLength + ImmediateLength = InstructionLength```
* ```OpCodeLength + AddressLength = InstructionLength```

## Instructions
Instructions are provided as a json array.
```json
{
  "Instructions": [
    {
      "Mnemonic": "add",
      "Format": "R",
      "OpCode": 1
    }, 
    {
      "Mnemonic": "addi",
      "Format": "I",
      "OpCode": 2
    },
    
  ]
}
```



## Registers
```json
{
  "Registers": [
    {
      "name": "t0",
      "number": 1
    },
    {
      "name": "t1",
      "number": 2
    }
}
```
