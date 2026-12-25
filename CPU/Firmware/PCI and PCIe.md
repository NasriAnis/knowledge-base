[PCIe (Peripheral Component Interconnect Express) devices](https://www.google.com/search?sca_esv=cf1eceaa70d19ffa&sxsrf=ANbL-n46h4LgY9cZP-gm-Z6IV9bkuzD1Lg%3A1770525927543&q=PCIe+%28Peripheral+Component+Interconnect+Express%29+devices&source=lnms&fbs=ADc_l-bpk8W4E-qsVlOvbGJcDwpnHC5OJXXTJvmMu2n9YYx-G8xzgQk24aW1N_FyIND5zVDd4bb14119C8nZHL5l4Fe3Q78DM888EmtVm1l7Ggrb1T-k21bF25hp3XwCXr-vCPai6gzd47TkrzFN2M_43oGIP8tqkQaXfvJyyc5V6t6ppQoCa1ZmTooH_YQa26zfd3O8m0TZtcvNMPTeLxLUlMOFM7KPow&sa=X&ved=2ahUKEwi0oMuJi8mSAxWDnf0HHZz9DvQQgK4QegQIARAD&biw=1165&bih=967&dpr=1) are high-speed hardware components that connect directly to a computer’s motherboard to add functionality and boost performance. They use a serial, point-to-point interface to provide high-bandwidth, low-latency communication between the CPU and peripherals like graphics cards, NVMe SSDs, network cards, and sound card.

![](../../Files/Attachments/Pasted%20image%2020260208054651.png)

## PCI history and topology

[PCI and PCIe](PCI%20and%20PCIe.md)

This is something that is accessed early through port I/O when the system boots then MMIO when the PIO sets it up.

![](../../Files/Attachments/Pasted%20image%2020260209141934.png)

PCI -> PCI-X (extended) -> PCIe(express)

PCIe is the one that we deal the most in modern systems but there is always backward compatibility. PCI and PCI-X was connected via a parallel connection however PCIe is a serial connection using a switching mechanism.

Used to connect internal chunks of hardware CPU, PCH, external peripheral cards, thunderbolt etc 
### Original PCI
This stands for Peripheral Component Interconnect also called Compatible PCI, its a bus protocol developed by intel around 1993 and it purpose is to attach / interconnect local hardware devices to a computer.

PCI is integrated into the chipset , forming a "backbone", this is true for both intel and AMD-based systems. Logically speaking the chipset is a PCI system.

The PCI interface is processor independent the CPU / BIOS reads and writes to the configuration space to configure much of the system, PCH chipsets implement PCI express but still supports legacy PCI 2.3
#### Topology

![](../../Files/Attachments/Pasted%20image%2020260209143213.png)

BUS 0 :
- On intel systems, BUS 0 is used for intra CPU / PCH connectivity.

| **Component** | **Bits** | **Description**                                                                     |
| ------------- | -------- | ----------------------------------------------------------------------------------- |
| **Domain**    | 16-bit   | Usually `0000`. Only relevant on high-end servers with multiple PCI root complexes. |
| **Bus**       | 8-bit    | Identifies the specific bus (0 to 255). This is the "highway" the device sits on.   |
| **Device**    | 5-bit    | Identifies the physical chip or slot on that bus (0 to 31).                         |
| **Function**  | 3-bit    | Identifies a specific sub-feature of a chip (0 to 7).                               |

![](../../Files/Attachments/Pasted%20image%2020260209175626.png)

## PCIe vs PCI

PCIe :
- Packet based transaction protocol
- very different from PCI at the hardware level but for software configuration level it is mostly the same
- Provides backwards compatibility for compatible PCI
- Adds 4KB of PCI Express Extended capabilities registers (the config address space from 256 bytes to 4KB)

### PCIe Address spaces

1. PCIe configuration space up to 4KB
	- Required/standard, Defined in the specifications, Every PCIe devices has its configuration space mapped to memory.
	- Also provides the first 256 bytes of compatible PCI (MM and via PIO for backward compatibility)

2. PCIe MMIO space
	- Optional dependent on whether the device manufacturer needs to map system memory to PCI device

3. PCIe PIO space
	- Optional same as PCI memory space

4. PCIe message space
	- For low level protocol messaging/interrupts.

#### Topology

![](../../Files/Attachments/Pasted%20image%2020260209180613.png)

in PCI the buses where connected via bridges we could have here PCIe to PCI bridge and PCIe interconnects  PCI we will talk about switches (is just switches).

the mechanism for connecting native PCIe busses in PCIe are switches

the mechanism for connecting native PCIe busses to legacy PCI busses in PCIe are bridges
#### Intra system PCIe bus

![](../../Files/Attachments/Pasted%20image%2020260209181051.png)
