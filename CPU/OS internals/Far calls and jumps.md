### call instructions
in arch 1001 we saw call near relative and call near indirect.

there is call far `call m16:64` that is a far pointer, in 64 bit mode if selector points to a gate, then RIP = 64 bit displacement taken from gate; else RIP = 64 bit offset from far pointer referenced in the instruction.

this could reference calling a call gate or jumping around segments without transitioning through call gates
### Types of call
- near call : call procedure in the current code segment
- far call : call procedure located in a different segment than the current code segment (inter-segment call)
- inter privilege level call : a far call to a procedure in a segment at a different privilege level than that of the currently executing program or procedure
- task switch : a call to a procedure located in  a different task
### jump instruction
there is also a jump far `jmp m16:64` absolute indirect address given in m16:64 for inter segments jumps  but no inter segments privilege jumps.
