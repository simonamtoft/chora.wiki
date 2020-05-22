Table showcasing an example of each Store Typed instruction.

| __Example__ | __Explanation__ |
|-------------|-----------------|
| sbc [r2 + 127] = r3   | Stores the byte content of the register r3 in the data cache at the address given by r2 + 127. Will also store in the global memory, since Patmos uses a write-through strategy.|
& sbl [r2 + 127] = r3   | Stores the byte content of the register r3 in the local scratchpad memory at the address given by r2 + 127.|
& sbm [r2 + 2] = r3     | Stores the byte content of the register r3 in the global memory at the address given by r2 + 2.|
& sbs [r2 + 2] = r3     | Stores the byte content of the register r3 in the stack cache at the address given by r2 + 2.|
& shc [r2 + 2] = r3     | Stores the half-word content of the register r3 in the data cache, starting at the absolute address given by r2 + 4. |
& shl [r2 + 2] = r3     | Stores the half-word content of the register r3 in the local scratchpad memory, starting at the absolute address given by r2 + 4. |
& shm [r2 + 2] = r3     | Stores the half-word content of the register r3 in the global memory, starting at the absolute address given by r2 + 4. |
& shs [r2 + 2] = r3     | Stores the half-word content of the register r3 in the stack cache, starting at the absolute address given by r2 + 4.  |
& swc [r2 + 2] = r3     | Stores the word content of the register r3 in the data cache, starting at the absolute address given by r2 + 8. |
& swl [r2 + 2] = r3     | Stores the word content of the register r3 in the local scratchpad memory, starting at the absolute address given by r2 + 8. |
& swm [r2 + 2] = r3     | Stores the word content of the register r3 in the global memory, starting at the absolute address given by r2 + 8. |
& sws [r2 + 2] = r3     | Stores the word content of the register r3 in the stack cache, starting at the absolute address given by r2 + 8. |

Note: Since there is only one memory (the global memory gm), all stores will work on the global memory, and thus all the byte stores (sbc, sbl, sbm, sbs) are the same, all the half-word stores (shc, shl, shm, shs) are the same and all the word stores (swc, swl, swm, sws) are the same. 