Small explanation of some mnemonics of instructions in Chora.

### Negation
Negation of predicates: Use ! or ~

### Suffixes
For instructions that have immediate versions, you can suffix i to the end of it. (Note: For the compare instructions, this i is appended a bit differently. E.g. for cmpneq, the immediate version is cmpineq).

For instructions that have long immediate versions, you can suffix l to the end of it. 

### Bundling 
To bundle two instructions together, to be executed in parallel, they have to be written on the same line, seperated by two vertical lines "||". E.g. add r1 = r0, 10 || add r2 = r0, 100 