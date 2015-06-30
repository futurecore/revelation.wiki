## In decode table

* In LD/STR(INDEX)32 and RM should be RN
* The UNIMPL instruction is marked as 16 bit but cannot fit into 16 bits
* The BITR instruction has a 5-bit immediate integer, according to the decode table on page 155, but on page 81, the instruction only takes operands from registers.
* FLOAT, FIX and FABS have some extra bits in the decode table for an "rm" operand
* BL instruction described on pp 80 does not appear in decode table

## Elsewhere

* In description of ADD and SUB (pp 76 and 108) flag OV should be AV
* In description of JALR (pp 100) `LR = PC;` should be `LR = PC + 2 (16 bit), PC + 4 (32 bit)`
* pp 109: Too many right parentheses in "Operation" section.
* Instruction descriptions contain pseudo-code for each ISA instruction, but do not deal with incrementing COUNTER0 and COUNTER1
* In Appendix A the BITR instruction does not have a section heading, so does not appear in the TOC.
* The DMA transfer example on pp 72 fails to compile with this error: `dma_transfer.s:7: Error: unrecognised instruction `_1d_descr'`
* BCOND example on pp 80 `add r1,r1#1    ; some operation` should be `add r1,r1,#1`
* The IADD, ISUB, IMUL... instructions appear on the same lines in the decode table as FADD, FSUB, FMUL, etc. but update different registers. How is it possible to tell whether registers contain an integer or floating-point number?
* All `ldrs` and `strs` should be `ldrh` and `strh`:
  * The LDR (POSTMODIFY) example on pp 103 fails to compile with the error `ldrdpm.s:3: Error: unrecognised form of instruction 'ldrs r31,[r2],#1'`
  * The LDR (DISPLACEMENT-POSTMODIFY) example on pp 105 fails to compile with the error `ldrpm.s:3: Error: unrecognised form of instruction 'ldrs r31,[r2],r1'`
  * The STR (POSTMODIFY) example on pp 121 fails to compile with the error `str_pm.s:3: Error: unrecognised form of instruction 'strs r31,[r2],r1'`
  * The STR (DISPLACEMENT-POSTMODIFY) example on pp 122 fails to compile with the error `str_dpm.s:3: Error: unrecognised form of instruction 'strs r31,[r2],#2'`
