Table showcasing an example of each Compare instruction. Note the entire instruction should be on 1 line 
| __Example__ | __Explanation__ |
|-------------|-----------------|
| cmpeq p1 = r15, r12   | If r15 = 12, then p1 is set to true (1), otherwise false (0) |
| cmple p2 = r8, r9     | If r8 is lower or equal to r9, then p2 is set to true (1), otherwise false (0) |
| cmplt p1 = r9, r8     | If r9 is lower than r8, then p1 is set to true (1), otherwise false (0) |
| cmpneq p3 = r15, r12  | If r15 is not equal to r12, then p3 is set to true, otherwise p3 is set to false |
| cmpule p4 = r3, r22   | If the unsigned value of r3 is lower or equal to the unsigned value of r22 p4 is set to true, otherwise p4 is set to false.|
| cmpult p4 = r10, r4   | If the unsigned value of r10 is lower than the unsigned value of r4 p4 is set to true, otherwise p4 is set to false. |
| btest p5 = r22, 2     | If r22 has a bit equal to 1 at bit-position 2 (thus if r22 AND 0b100 = 1) then p5 is set to true, otherwise false. |