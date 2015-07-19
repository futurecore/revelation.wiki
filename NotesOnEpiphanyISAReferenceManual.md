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
* In Appendix A, pp 81 the BITR instruction does not have a section heading, so does not appear in the TOC.
* The DMA transfer example on pp 72 fails to compile with this error: `dma_transfer.s:7: Error: unrecognised instruction `_1d_descr'`
* BCOND example on pp 80 `add r1,r1#1    ; some operation` should be `add r1,r1,#1`
* All `ldrs` and `strs` should be `ldrh` and `strh`:
  * The LDR (POSTMODIFY) example on pp 103 fails to compile with the error `ldrdpm.s:3: Error: unrecognised form of instruction 'ldrs r31,[r2],#1'`
  * The LDR (DISPLACEMENT-POSTMODIFY) example on pp 105 fails to compile with the error `ldrpm.s:3: Error: unrecognised form of instruction 'ldrs r31,[r2],r1'`
  * The STR (POSTMODIFY) example on pp 121 fails to compile with the error `str_pm.s:3: Error: unrecognised form of instruction 'strs r31,[r2],r1'`
  * The STR (DISPLACEMENT-POSTMODIFY) example on pp 122 fails to compile with the error `str_dpm.s:3: Error: unrecognised form of instruction 'strs r31,[r2],#2'`
* In the MOVTS and MOVFS operations, the code the compiler produces swaps `rd` and `rn`, which is not mentioned in Appendix A.
* The code on page 81 says:
```
MOV R0,%low(x87654321) ;
MOV R0,%high(x87654321) ;
BITR R0,R0 ; R0 gets 0x84C2A6B1
```
which does not compile, and isn't correct in any case. This should say:
```
MOV R0,%low(0x87654321) ;
MOVT R0,%high(0x87654321) ;
BITR R0,R0 ; R0 gets 0x84C2A6E1
```
* In the SUB instruction on page 118, "AC = BORROW" should say "AC = ~BORROW". 

## Ambiguities
* In the SUB instruction on page 118, the carry flag (AC) is not used in the subtraction. i.e. should the operation be:
```
Rd = Rn - Rm - ~(AC)
```
* In the TRAP instruction on page 124, each system call will produce a return value and an error number, but the manual does not say whether these are saved in registers.