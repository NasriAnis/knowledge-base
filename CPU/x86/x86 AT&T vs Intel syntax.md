| Feature             | AT&T                                        | Intel                                      |
| ------------------- | ------------------------------------------- | ------------------------------------------ |
| Operand order       | `src, dst`                                  | `dst, src`                                 |
| Register prefix     | `%` (e.g. `%rax`)                           | none (e.g. `rax`)                          |
| Immediate prefix    | `$` (e.g. `$5`)                             | none (e.g. `5`)                            |
| Memory operand size | suffix on mnemonic (`movl`, `movq`, `movb`) | keyword (`mov dword ptr`, `mov qword ptr`) |
| Memory addressing   | `disp(base, index, scale)`                  | `[base + index*scale + disp]`              |

## Examples

- Intel: Destination <- Source(s)
  - Windows. Think algebra or C: y = 2x + 1;
  - `mov rbp, rsp`
  - `add rsp, 0x14` ; (rsp = rsp + 0x14)

- AT&T: Source(s) -> Destination
  - *nix/GNU. Think elementary school: 1 + 2 = 3
  - `mov %rsp, %rbp`
  - `add $0x14, %rsp`
  - So registers get a `%` prefix and immediates get a `$`
