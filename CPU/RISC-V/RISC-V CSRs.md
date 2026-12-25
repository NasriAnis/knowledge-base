## Machine mode

### **Machine Information Registers**

|Address|Name|Description|
|---|---|---|
|0xF11|`mvendorid`|Vendor ID|
|0xF12|`marchid`|Architecture ID|
|0xF13|`mimpid`|Implementation ID|
|0xF14|`mhartid`|Hardware thread (hart) ID|

### **Machine Trap Setup**

|Address|Name|Description|
|---|---|---|
|0x300|`mstatus`|Machine status register|
|0x301|`misa`|ISA & extensions|
|0x302|`medeleg`|Exceptions delegated to S-mode|
|0x303|`mideleg`|Interrupts delegated to S-mode|
|0x304|`mie`|Interrupt enable|
|0x305|`mtvec`|Trap vector|
|0x306|`mcounteren`|Counter enable for lower priv.|

### **Machine Trap Handling**

|Address|Name|Description|
|---|---|---|
|0x340|`mscratch`|Scratch register|
|0x341|`mepc`|Exception program counter|
|0x342|`mcause`|Trap cause|
|0x343|`mtval`|Trap value / bad address|
|0x344|`mip`|Interrupt pending|

### **Machine Memory Protection**

|Address|Range|Name|
|---|---|---|
|0x3A0–0x3AF|`pmpcfg0`–`pmpcfg15`|PMP configuration|
|0x3B0–0x3EF|`pmpaddr0`–`pmpaddr63`|PMP regions|

### **Machine Counters/Timers**

|Address|Name|Description|
|---|---|---|
|0xB00|`mcycle`|Cycle counter|
|0xB02|`minstret`|Retired instruction counter|
|0xB03–0xB1F|`mhpmcounter3..31`|Hardware perf counters|

### **Counter/Timer Upper Words (RV32 only)**

|Address|Name|
|---|---|
|0xB80|`mcycleh`|
|0xB82|`minstreth`|
|0xB83–0xB9F|`mhpmcounter3h..31h`|

### **Machine Performance Monitor Setup**

| Address     | Name                               |
| ----------- | ---------------------------------- |
| 0x320       | `mcountinhibit`                    |
| 0x323–0x33F | `mhpmcounter3..31 event selectors` |

## Supervisor mode

### **Supervisor Trap Setup**

|Address|Name|
|---|---|
|0x100|`sstatus`|
|0x102|`sedeleg` (removed from the current spec)|
|0x103|`sideleg` (removed from the current spec)|
|0x104|`sie`|
|0x105|`stvec`|
|0x106|`scounteren`|

### **Supervisor Trap Handling**

|Address|Name|
|---|---|
|0x140|`sscratch`|
|0x141|`sepc`|
|0x142|`scause`|
|0x143|`stval`|
|0x144|`sip`|

### **Supervisor Memory**

| Address | Name   |
| ------- | ------ |
| 0x180   | `satp` |

## User mode

The user trap registers (`ustatus` to `uip`) were part of the N extension, which was dropped from the current spec. Only the counters remain.
### **User Trap Setup**

|Address|Name|
|---|---|
|0x000|`ustatus`|
|0x004|`uie`|
|0x005|`utvec`|

### **User Trap Handling**

|Address|Name|
|---|---|
|0x040|`uscratch`|
|0x041|`uepc`|
|0x042|`ucause`|
|0x043|`utval`|
|0x044|`uip`|

### **User Counters (always visible but writable only via S/M permissions)**

|Address|Name|
|---|---|
|0xC00|`cycle`|
|0xC01|`time`|
|0xC02|`instret`|
|0xC03–0xC1F|`hpmcounter3..31`|

Upper words for RV32:  
`cycleh`, `timeh`, `instreth`, etc. (0xC80+)

## Hypervisor extension

### **Hypervisor Extension**

|Address|Name|
|---|---|
|0x600|`hstatus`|
|0x602|`hedeleg`|
|0x603|`hideleg`|
|0x604|`hie`|
|0x606|`hcounteren`|
|0x607|`hgeie`|
|0xE12|`hgeip`|

### **Hypervisor Virtualization**

|Address|Name|
|---|---|
|0x200|`vsstatus`|
|0x204|`vsie`|
|0x205|`vstvec`|
|0x240|`vsscratch`|
|0x241|`vsepc`|
|0x242|`vscause`|
|0x243|`vstval`|
|0x244|`vsip`|
|0x280|`vsatp`|

## Debug

| Address | Name        |
| ------- | ----------- |
| 0x7B0   | `dcsr`      |
| 0x7B1   | `dpc`       |
| 0x7B2   | `dscratch0` |
| 0x7B3   | `dscratch1` |
