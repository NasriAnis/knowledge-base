# Instructions on Changing Simulated CPU

First we need to create a target for an appropriate CPU. Simics can’t display SMBASE in firststeps.simics and qsp-client-core.simics is Coffee Lake, which doesn’t behave as described in the class (I’m still trying to figure out why that is.)

# List available processors

You can list the available processors from the simics command line as follows:

```
simics> list-classes substr = processor_x86
The following classes are available:
┌─────────────────────────────┬──────────────────────────────┐
│            Class            │      Short description       │
├─────────────────────────────┼──────────────────────────────┤
│processor_x86QSP1            │N/A (module is not loaded yet)│
│processor_x86QSP2            │N/A (module is not loaded yet)│
│processor_x86_airmont        │N/A (module is not loaded yet)│
│processor_x86_broadwell_xeon │N/A (module is not loaded yet)│
│processor_x86_coffee_lake    │N/A (module is not loaded yet)│
│processor_x86_cooper_lake    │N/A (module is not loaded yet)│
│processor_x86_goldmont       │N/A (module is not loaded yet)│
│processor_x86_goldmont_plus  │N/A (module is not loaded yet)│
│processor_x86_haswell        │N/A (module is not loaded yet)│
│processor_x86_haswell_xeon   │N/A (module is not loaded yet)│
│processor_x86_intel64        │N/A (module is not loaded yet)│
│processor_x86_knights_landing│N/A (module is not loaded yet)│
│processor_x86_knights_mill   │N/A (module is not loaded yet)│
│processor_x86_sandybridge    │N/A (module is not loaded yet)│
│processor_x86_silvermont     │N/A (module is not loaded yet)│
│processor_x86_skylake        │N/A (module is not loaded yet)│
└─────────────────────────────┴──────────────────────────────┘
```

For the rest of the steps, let’s assume that we want to create a Haswell system.

# Copy a template file to a new file

Change directory to the my-simics-project-1 folder in your home directory. Then run:  
* Windows: copy targets\qsp-x86\qsp-client-core.simics targets\qsp-x86\qsp-client-core-haswell.simics  
* Linux: cp targets/qsp-x86/qsp-client-core.simics targets/qsp-x86/qsp-client-core-haswell.simics

# Edit the new file

1. Open the “qsp-client-core-haswell.simics” file you just made.
2. Change the two instances of “qsp-client-core.simics” at the end of the two paths to “qsp-client-core-haswell.simics”.

# Copy the .simics file to the path you specified inside the file in the previous step

- Windows: copy C:\Users\user\AppData\Local\Programs\Simics\simics-qsp-cpu-6.0.1\targets\qsp-x86\qsp-client-core.simics C:\Users\user\AppData\Local\Programs\Simics\simics-qsp-cpu-6.0.1\targets\qsp-x86\qsp-client-core-haswell.simics
- Linux: cp /home/user/workspace/simics/simics-qsp-cpu-6.0.1/targets/qsp-x86/qsp-client-core.simics /home/user/workspace/simics/simics-qsp-cpu-6.0.1/targets/qsp-x86/qsp-client-core-haswell.simics
    
    # Edit the next new file
    

Change the line that says

```
default cpu_comp_class = "x86-coffee-lake"
default num_cores = 4
```

to

```
default cpu_comp_class = "x86-haswell"
default num_cores = 1
```

# Run the revised file

```
simics> run-command-file targets\qsp-x86\qsp-client-core-haswell.simics
```

# Confirm the processor changed

You should now see the CPU listed as Haswell with the following command, and in the GUI “Simics Control” window. (If it doesn’t update in the Simics Control window, exit and re-launch. There might be a bug there.)

```
simics> list-components board.mb
┌─────────┬─────────────────────────┐
│Component│Class                    │
├─────────┼─────────────────────────┤
│cpu0     │processor_x86_haswell    │
│gpu      │pci_accel_vga_comp       │
│memory   │simple_memory_module     │
│nb       │northbridge_x58          │
│sb       │southbridge_ich10        │
└─────────┴─────────────────────────┘
```

---

# Core Lab Instructions

Once you’ve started the Haswell target in Simics, do the following:

1. Set a breakpoint on SMM Entry (**break-hap X86_Enter_SMM**)
2. Run the code (**r**) until the breakpoint fires.
3. Examine IP, and the CS base (**pregs -all**). They should be 0x8000 and 0x30000 respectively.
4. Read the SMBASE with “**print -x %msr_ia32_smbase**"[1]
5. Set a break-on-write for the location the SMM Save State area where the SMBASE is saved (**break 0x3fef8 4 -w**)
6. Run (**r**) until the breakpoint fires.
7. Examine the newly-written SMBASE field which will be used on resume from SMM (**x 0x3fef8 4 32**)
8. Run until the next SMM breakpoint
9. Print SMBASE again and see that it has taken the changed value.

[1] If you look at the Intel Software Development Manual, you will see that there is an “IA32_SMBASE” (0x9E) register defined. However, my reading of the manual indicates that MSR is primarily applicable when virtualization is being used. (Because it says that it can only be read when IA32_VMX_MISC (0x485) bit 15 is set to 1.) It’s possible that the bit just got merged into a weird MSR, and it’s perhaps actually set on most OSes, but I haven’t got around to checking how common it is for that to be set across multiple OSes. Even if it was commonly set and could be used everywhere, it still wouldn’t help us much outside of a simulated environment like Simics, because even when it is enabled, the MSR is defined as _only readable from within SMM_. So you could only see where SMBASE is, when you’re in SMM, and you could see it anyway by just looking at the SMRAM Save State Area.

---

First we set a breakpoint when entering the SMM `break-hap X86_Enter_SMM` then we run until we encounter the breakpoint.

From there we examine the registers IP and CS base :
```
cs   = 0x3000, base = 0x00030000, limit = 0xffffffff, attr = 0x809b
rip = 0x0000000000008000
```

Reading SMBASE :
```
simics> print -x %msr_ia32_smbase
0x30000
```

we see that base address of SMBASE is the same as the CS base one, for more info about SMBASE look at [Compatible SMRAM (CSEG)](Compatible%20SMRAM%20%28CSEG%29.md).

 break-on-write for the location the SMM Save State area where the SMBASE is saved :
 ```
 simics> break 0x3fef8 4 -w
Breakpoint 1 set on address 0x3fef8 in 'board.cell_context', length 4 with access mode 'w'
 ```

Why 0x3fef8?

When the CPU enters SMM, it saves its state into a **SMM Save State Area**. This area is located at the top of **SMRAM** (the protected memory region for SMM).

The default **SMBASE is 0x30000**, and Intel defines the Save State Area as starting at **SMBASE + 0xFE00** (near the top). The SMBASE field itself is saved at a **fixed offset of 0xFEF8** from the SMBASE:

```
SMBASE + 0xFEF8 = 0x30000 + 0xFEF8 = 0x3FEF8
```

after we run we encounter the breakpoint because the SM base has been written as we saw previously [Compatible SMRAM (CSEG)](Compatible%20SMRAM%20%28CSEG%29.md). Examining it :
```
simics> x 0x3fef8 4 32
ds:0x0003fef0                      0030fddf                     .0..
```

After running and breaking another time we can see if SMBASE have take the new value :
```
simics> print -x %msr_ia32_smbase
0xdffd3000
```

Look closely:

- Memory dump shows: `0x0030fddf`
- New SMBASE: `0xdffd3000`

If you **reverse the bytes** of `0x0030fddf`:

```
00  30  fd  df
↓ reverse ↓
df  fd  30  00  →  0xdffd3000
```

They match perfectly! x86 is **little-endian**, meaning multi-byte values are stored in memory with the **least significant byte first**.

#lab
