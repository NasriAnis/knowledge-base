![Pasted image 20251227221251](../Files/Attachments/Pasted%20image%2020251227221251.png)

## Control unit

The control unit manages the CPU by sending signals like clock, hold, and reset to its parts. It ensures all components work together to complete tasks. For example, it synchronizes data movement from cache memory to the ALU.

## Clock circuit

A CPU's clock circuit generates regular electrical pulses, like a metronome, to **synchronize all internal operations**, dictating the pace (clock speed) for fetching, decoding, and executing instructions, ensuring components access data at the right time, and functioning as the CPU's heartbeat, often using a precise crystal oscillator to maintain stable, high-frequency oscillations. These pulses, transitioning between high and low voltage, trigger state changes in the processor's logic gates, moving it step-by-step through tasks.

## Latch circuit

In a CPU, a **latch circuit** is a fundamental digital building block that acts as a temporary, single-bit memory, "latching onto" (holding) a '0' or '1' value until explicitly told to change, often controlled by an **enable signal**, making it crucial for registers, data buffering, and synchronizing operations within the processor, serving as the foundation for more complex memory elements like flip-flops.

## Reset circuit

A CPU's reset circuit ensures a clean startup by forcing all registers to a known state, typically using a resistor-capacitor (RC) network, power supervisor, or dedicated chip, creating a pulse that clears internal states when power is applied or a button is pressed, then allows normal operation by asserting the reset line (low or high, depending on design) until it goes inactive, letting the CPU fetch its first instruction from the reset vector
