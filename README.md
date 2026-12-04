<div align="center">

# Digital Clock on FPGA

**50 million clock cycles. One second. Four glowing digits.**

A Verilog minutes-and-seconds counter for the DE10-Standard FPGA board.

![Verilog](https://img.shields.io/badge/HDL-Verilog-2563EB?style=for-the-badge)
![Cyclone V](https://img.shields.io/badge/FPGA-Cyclone_V-7C3AED?style=for-the-badge)
![50 MHz](https://img.shields.io/badge/Input-50_MHz-0891B2?style=for-the-badge)
![MM:SS](https://img.shields.io/badge/Display-MM%3ASS-059669?style=for-the-badge)

[Watch the demo](https://youtu.be/GR17irQIZ3U) · [Build guide](CREATE.md) · [Download the project](Digital_Clock.zip) · [Explore the HDL](top.v)

</div>

---

## At a glance

Turn a 50 MHz input clock into a readable **MM:SS** display using four seven-segment digits. The design counts from `00:00` to `59:59`, rolls over automatically, and resets to zero with an active-high reset.

| Feature | Implementation |
| --- | --- |
| Timekeeping | One update per second from a 50 MHz input |
| Display | Four active-low seven-segment outputs |
| Range | `00:00` through `59:59`, with automatic rollover |
| Reset | Asynchronous, active-high; clears the divider and time counters |
| Source | Four Verilog modules in one file |

> [!NOTE]
> This is a minutes-and-seconds counter. It does not track hours or calendar time. The colon in **MM:SS** describes the digit grouping; the HDL exposes only the four seven-segment outputs.

## How it works

```mermaid
flowchart LR
    A["50 MHz input"] --> B["clock_divider"]
    B -->|"One pulse per second"| C["time_counter"]
    C --> D["4 × segment decoder"]
    D --> E["MM:SS display"]
    R["Active-high reset"] --> B
    R --> C
```

The divider emits a pulse every 50,000,000 input cycles. Its rising edge clocks the time counter, which advances the decimal digits and carries seconds into minutes. Four decoders convert those digits into active-low segment patterns.

| Module | Responsibility |
| --- | --- |
| `clock_divider` | Generate `tick_1s`, a pulse lasting one input-clock cycle |
| `time_counter` | Count seconds and minutes, including rollover |
| `segment` | Decode digits `0`–`9` into seven-segment patterns |
| `top` | Connect the divider, counter, and display decoders |

## Get it running

### What you need

- A **DE10-Standard** board, power supply, and USB programming connection.
- **Quartus Prime** with support for the target Cyclone V device. The supplied project was created with **21.1.0 Build 842, Lite Edition**.
- The **USB-Blaster driver** for JTAG programming.

### Use the supplied build

1. Download and extract [Digital_Clock.zip](Digital_Clock.zip).
2. Power the board and connect its FPGA JTAG USB port.
3. Open **Tools → Programmer** in Quartus, select **USB-Blaster** under **Hardware Setup**, and use **JTAG** mode.
4. Add the extracted `Digital_Clock/output_files/top.sof` file.
5. Enable **Program / Configure** and select **Start**.
6. Assert the active-high reset, then release it to begin counting from `00:00`.

### Build from source

Follow the [complete build guide](CREATE.md) for project creation, pin assignments, compilation, and programming. The project uses `top` as its top-level entity and targets the **Cyclone V `5CSXFC6D6F31C6`** device.

> [!TIP]
> The archived `top.cdf` contains a path from the original development machine. Add your local `.sof` file in the Programmer to create a chain configuration for your machine.

## Signal reference

| Port | Width | Purpose |
| --- | --- | --- |
| `clk` | 1 bit | 50 MHz input clock |
| `reset` | 1 bit | Active-high asynchronous reset |
| `seg0` | 7 bits | Seconds units |
| `seg1` | 7 bits | Seconds tens |
| `seg2` | 7 bits | Minutes units |
| `seg3` | 7 bits | Minutes tens |

Read the digits from `seg3` through `seg0` as **MM:SS**. A segment output of `0` lights that segment. Check the board pin assignments and reset polarity when connecting the design; the HDL does not assign physical board controls.

## Repository guide

| File | What's inside |
| --- | --- |
| [top.v](top.v) | Complete Verilog implementation |
| [Digital_Clock.zip](Digital_Clock.zip) | Archived Quartus project and compiled `.sof` |
| [CREATE.md](CREATE.md) | Step-by-step build guide, code walkthrough, and troubleshooting |

## See it in action

**[▶ Watch the hardware demo on YouTube](https://youtu.be/GR17irQIZ3U)**

For board setup and programming instructions, see the [DE10-Standard manual](https://www.manualslib.com/manual/1254404/Terasic-De10-Standard.html).

