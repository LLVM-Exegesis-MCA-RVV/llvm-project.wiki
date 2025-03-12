
`12-mar-25` (Syntacore):
- More interactions with green team
- performance tools (llvm-based):
  - llvm-mca: code analysis (any random code snippet)
  - llvm-exegesis: hardware analysis
- We need to try to union them in some sort
- Exegesis doesn't use LLVM's SchedModel as full as possible. Initial RVV is supported
- Traditional LLVM's SchedModel doesn't suite RVV well: we need to widen it (e.g. functional units number)
- MCA RVV: no rvv at all
- Decomp: mca rvv , schedmodel for exegesis , widening schedmodel for RVV, bring-up (saturn-vectors, real hardware)
- Need to do decomposition
- Org
  - Biweekly meetings
  - Monthly -- both teams
  - Next meeting: `19-mar-25`
- Need to get familiar with both tools