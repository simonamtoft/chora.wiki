| Pseudo Format  | Compiled as          |
| -------------  | -------------------- |
| mov rd = rs    | add rd = rs, 0       |
| clr rd         | add rd = r0, 0       |
| neg rd = -rs   | sub rd = r0, rs      |
| not rd = ~rs   | nor rd = rs, r0      |
| li rd = imm    | add rd = r0, imm     |
| li rd = imm    | sub rd = r0, imm     |
| nop            | sub r0 = r0, 0       |
| isodd pd = rs1 | btest pd = rs1, r0   |
| mov pd = rs    | cmpneq pd = rs, r0   |
| pmov pd = ps   | por pd = ps, ps      |
| pnot pd = ~ps  | pxor pd = ps, p0     |
| pset pd = 1    | por pd = p0, p0      |
| pclr pd = 0    | pxor pd = p0, p0     |
| mov rd = ps    | bcopy rd = r0, 0, ps |