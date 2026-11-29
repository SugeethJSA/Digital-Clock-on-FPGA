# Creating the Digital Clock on FPGA — from zero to running

> In one line: write a small description of a seconds-and-minutes counter, tell the tools which chip and wires to use, build it, and send it to a board so four displays light up in minutes:seconds (MM:SS) order.

This project turns a development board into a simple digital clock. It counts seconds, then minutes, and shows the result as four digits in MM:SS order. When it reaches 59:59 it starts again at 00:00; there are no hours.

There are two ways in. If you want to understand and rebuild everything, start from the single source file and follow the steps below. If you only want to see the clock running, the downloadable zip already contains a compiled result you can send to a board.

## Words you need first

Every term used later is defined here first. The analogies are only aids; the source files are the authority.

- **FPGA** — A chip whose internal wiring you can change after it is made. Think of a huge box of logic blocks and a bundle of wires you connect by writing instructions.
- **Quartus Prime** — The program that reads those instructions, works out the wiring, and produces the file used to set up the chip. The project files here were made with Quartus Prime 21.1.0 Build 842, Lite Edition.
- **Verilog** — The language those instructions are written in. It describes hardware, not a list of steps to perform one after another.
- **top-level entity** — The outermost block of a design. Its inputs and outputs become the chip's external connections. In this project it is named `top`.
- **`.v`** — A file containing Verilog code. This project has one file of that kind: `top.v`.
- **`.qpf`** — The Quartus project file. It remembers details such as the tool version, the revision name (`top`) and the creation date.
- **`.qsf`** — The Quartus settings file. It holds project settings as plain-text commands, one per line.
- **`.sof`** — The compiled file that is sent to the chip. A finished one, `top.sof`, sits inside the zip.
- **`.cdf`** — A chain description file. It lists the devices found along the chain used to set up a board and what should be done to each one.
- **JTAG** — A standard way for a computer to talk to chips on a board for programming and checking them.
- **USB-Blaster** — The programming hardware and its driver, which carries JTAG over a USB cable.
- **pin assignment** — Writing a street address for each signal: which physical chip pin carries `clk`, which carries `seg0[3]`, and so on.
- **IO standard** — The electrical agreement for a pin: the voltage and how a 0 or a 1 is represented.
- **3.3-V LVTTL** — The particular IO standard used for every `clk`, `reset` and `seg` pin in this project: 3.3 volts, LVTTL signalling.
- **synthesis** — The stage that turns the Verilog description into real logic blocks and connections. Like turning a recipe into a list of kitchen stations.
- **fitter** — The stage that decides exactly where on the chip each block lives and routes the wires between them.
- **assembler** — The stage that packs the fitted design into the file a programmer can send.
- **timing analysis** — The stage that checks whether signals arrive soon enough for the design to work reliably at its clock rate.
- **clock** — A signal that flips between 0 and 1 at a steady rate: the heartbeat the design follows.
- **clock divider** — Logic that turns a fast heartbeat into a slower event. Like a metronome that counts 50 million beats before clicking once.
- **tick pulse** — A signal that is 1 for just one clock beat and 0 otherwise. A one-beat "now!".
- **register / counter** — A small memory holding a value that updates on a beat. Picture a labelled sticky note you rewrite only when the metronome clicks.
- **active-high** — A signal whose "ON" or "do it" meaning is the value 1.
- **active-low** — A signal whose "ON" or "do it" meaning is the value 0.
- **7-segment display** — Seven bars arranged a little like a figure eight. Lighting different combinations of bars draws the digits 0 through 9.
- **MM:SS** — Minutes and seconds shown as two digit pairs, for example 00:00 to 59:59. This is the clock's display order: `seg0` seconds units, `seg1` seconds tens, `seg2` minutes units, `seg3` minutes tens.
- **ALM** — Adaptive Logic Module, the basic logic block inside the Cyclone V FPGA. It is the unit used by the fitter's "Logic utilization (in ALMs)" count.
- **HPS** — Hard Processor System, the processor block that shares the chip with the FPGA fabric in this SoC device. The shipped `top.cdf` lists it as `SOCVHPS` and marks it `ActionCode(Ign)` (ignored) during programming.

## The big picture

```mermaid
flowchart LR
    CLK["50 MHz clk"] --> CD["clock_divider"]
    CD --> TICK["tick_1s"]
    TICK --> TC["time_counter"]
    RST["reset"] --> CD
    RST --> TC
    TC --> SU["sec_units"]
    TC --> ST["sec_tens"]
    TC --> MU["min_units"]
    TC --> MT["min_tens"]
    SU --> S0["segment decoder s0"]
    ST --> S1["segment decoder s1"]
    MU --> S2["segment decoder s2"]
    MT --> S3["segment decoder s3"]
    S0 --> P0["seg0"]
    S1 --> P1["seg1"]
    S2 --> P2["seg2"]
    S3 --> P3["seg3"]
```

The clock divider watches the incoming 50 MHz clock and produces a one-beat tick pulse once per second. The time counter uses that pulse to advance the seconds units, then the seconds tens, then the minutes units, then the minutes tens. Four segment decoders turn those four digit values into the patterns sent out on `seg0` through `seg3`. The reset signal goes to both the divider and the counter, so it clears the count and the divider's place in its count.

## What you need

- **Quartus Prime Lite 21.1.0** — use this version to match the supplied project files. The files identify themselves as Quartus Prime 21.1.0 Build 842, Lite Edition.
- **A DE-10 Standard board (named in README.md), or another board carrying the exact Cyclone V device `5CSXFC6D6F31C6`.** The source fixes the device part number, not the board labels; confirm which physical pins and controls your board uses in its manual.
- **A USB cable for the board's FPGA JTAG port**, plus power for the board.
- **The USB-Blaster driver** installed, so Quartus can see the programming hardware.
- **Optional: ModelSim** if you want to simulate. The project settings name "ModelSim (Verilog)" as the simulation tool, with a time scale of 1 ps and Verilog HDL output.
- **The zip file** `Digital_Clock.zip` if you only want to program a board: it already contains a precompiled `output_files/top.sof`.

## Step-by-step: create the project in Quartus

1. Start Quartus Prime.
2. Choose **File > New Project Wizard**. Click **Next** on the introduction page.
3. Pick a working folder for the project and type the project name `top`. The top-level entity must also be `top`.
4. If asked whether the project has existing files, skip it or accept the empty-project choice for now.
5. Add `top.v` as a source file. The easiest way is to copy `top.v` into your working folder first and use **Add** to select it; the shipped project lists exactly one Verilog file, `top.v`. If you prefer, point **Add** at the `top.v` in this repository instead.
6. On the family and device page, choose the **Cyclone V** family and the exact device **`5CSXFC6D6F31C6`**. Do not let the wizard pick a different speed grade or package.
7. Click **Next** through the remaining pages, check the summary, and click **Finish**.

Quartus creates a `.qpf` file (project identity and revision name `top`) and a `.qsf` file (settings and pin assignments). The copies inside `Digital_Clock.zip` are useful as a reference. These are the critical global assignments from the shipped `top.qsf`, shown together even though they are spread across the file:

```tcl
set_global_assignment -name FAMILY "Cyclone V"
set_global_assignment -name DEVICE 5CSXFC6D6F31C6
set_global_assignment -name TOP_LEVEL_ENTITY top
set_global_assignment -name EDA_SIMULATION_TOOL "ModelSim (Verilog)"
set_global_assignment -name EDA_TIME_SCALE "1 ps" -section_id eda_simulation
set_global_assignment -name EDA_OUTPUT_DATA_FORMAT "VERILOG HDL" -section_id eda_simulation
set_global_assignment -name VERILOG_FILE top.v
```

## Step-by-step: assign the pins

Open **Assignments > Pin Planner**. In the grid you will see a **Node Name** column (the signal name), a **Location** column (the chip pin, written `PIN_...`) and an **I/O Standard** column. Type or select the location for each node and set the IO standard to `3.3-V LVTTL`.

Here is the complete set from `top.qsf` — 30 pins in total:

| Signal | Pin | IO standard |
|---|---|---|
| `clk` | PIN_AF14 | 3.3-V LVTTL |
| `reset` | PIN_AJ4 | 3.3-V LVTTL |
| `seg0[0]` | PIN_W17 | 3.3-V LVTTL |
| `seg0[1]` | PIN_V18 | 3.3-V LVTTL |
| `seg0[2]` | PIN_AG17 | 3.3-V LVTTL |
| `seg0[3]` | PIN_AG16 | 3.3-V LVTTL |
| `seg0[4]` | PIN_AH17 | 3.3-V LVTTL |
| `seg0[5]` | PIN_AG18 | 3.3-V LVTTL |
| `seg0[6]` | PIN_AH18 | 3.3-V LVTTL |
| `seg1[0]` | PIN_AF16 | 3.3-V LVTTL |
| `seg1[1]` | PIN_V16 | 3.3-V LVTTL |
| `seg1[2]` | PIN_AE16 | 3.3-V LVTTL |
| `seg1[3]` | PIN_AD17 | 3.3-V LVTTL |
| `seg1[4]` | PIN_AE18 | 3.3-V LVTTL |
| `seg1[5]` | PIN_AE17 | 3.3-V LVTTL |
| `seg1[6]` | PIN_V17 | 3.3-V LVTTL |
| `seg2[0]` | PIN_AA21 | 3.3-V LVTTL |
| `seg2[1]` | PIN_AB17 | 3.3-V LVTTL |
| `seg2[2]` | PIN_AA18 | 3.3-V LVTTL |
| `seg2[3]` | PIN_Y17 | 3.3-V LVTTL |
| `seg2[4]` | PIN_Y18 | 3.3-V LVTTL |
| `seg2[5]` | PIN_AF18 | 3.3-V LVTTL |
| `seg2[6]` | PIN_W16 | 3.3-V LVTTL |
| `seg3[0]` | PIN_Y19 | 3.3-V LVTTL |
| `seg3[1]` | PIN_W19 | 3.3-V LVTTL |
| `seg3[2]` | PIN_AD19 | 3.3-V LVTTL |
| `seg3[3]` | PIN_AA20 | 3.3-V LVTTL |
| `seg3[4]` | PIN_AC20 | 3.3-V LVTTL |
| `seg3[5]` | PIN_AA19 | 3.3-V LVTTL |
| `seg3[6]` | PIN_AD20 | 3.3-V LVTTL |

**Alternative:** instead of clicking each row, you can paste the exact assignment commands from `top.qsf` into your own `.qsf` file, or enter them through the Assignment Editor / Tcl console. These are the shipped lines, in the file's order:

```tcl
set_location_assignment PIN_AF14 -to clk
set_location_assignment PIN_AJ4 -to reset
set_instance_assignment -name IO_STANDARD "3.3-V LVTTL" -to clk
set_instance_assignment -name IO_STANDARD "3.3-V LVTTL" -to reset
set_instance_assignment -name IO_STANDARD "3.3-V LVTTL" -to seg0[*]
set_instance_assignment -name IO_STANDARD "3.3-V LVTTL" -to seg1[*]
set_instance_assignment -name IO_STANDARD "3.3-V LVTTL" -to seg2[*]
set_instance_assignment -name IO_STANDARD "3.3-V LVTTL" -to seg3[*]
set_location_assignment PIN_W17 -to seg0[0]
set_location_assignment PIN_V18 -to seg0[1]
set_location_assignment PIN_AG17 -to seg0[2]
set_location_assignment PIN_AG16 -to seg0[3]
set_location_assignment PIN_AH17 -to seg0[4]
set_location_assignment PIN_AG18 -to seg0[5]
set_location_assignment PIN_AH18 -to seg0[6]
set_location_assignment PIN_AF16 -to seg1[0]
set_location_assignment PIN_V16 -to seg1[1]
set_location_assignment PIN_AE16 -to seg1[2]
set_location_assignment PIN_AD17 -to seg1[3]
set_location_assignment PIN_AE18 -to seg1[4]
set_location_assignment PIN_AE17 -to seg1[5]
set_location_assignment PIN_V17 -to seg1[6]
set_location_assignment PIN_AA21 -to seg2[0]
set_location_assignment PIN_AB17 -to seg2[1]
set_location_assignment PIN_AA18 -to seg2[2]
set_location_assignment PIN_Y17 -to seg2[3]
set_location_assignment PIN_Y18 -to seg2[4]
set_location_assignment PIN_AF18 -to seg2[5]
set_location_assignment PIN_W16 -to seg2[6]
set_location_assignment PIN_Y19 -to seg3[0]
set_location_assignment PIN_W19 -to seg3[1]
set_location_assignment PIN_AD19 -to seg3[2]
set_location_assignment PIN_AA20 -to seg3[3]
set_location_assignment PIN_AC20 -to seg3[4]
set_location_assignment PIN_AA19 -to seg3[5]
set_location_assignment PIN_AD20 -to seg3[6]
set_global_assignment -name STRATIX_DEVICE_IO_STANDARD "3.3-V LVTTL"
set_global_assignment -name RESERVE_ALL_UNUSED_PINS_WEAK_PULLUP "AS INPUT TRI-STATED"
set_global_assignment -name CYCLONEII_RESERVE_NCEO_AFTER_CONFIGURATION "USE AS REGULAR IO"
```

The last two settings matter too: unused pins are reserved as inputs, tri-stated, with a weak pull-up, and the NCEO pin is used as a regular input/output after configuration.

> [!WARNING]
> Quartus rewrites `.qsf` whenever you change settings, so hand-edited lines can be lost. Keep a backup before pasting into it.

> [!NOTE]
> The Verilog source does not say what physical control or display is connected to `PIN_AJ4` or to the pins carrying `seg0`–`seg3`. Check your board's manual and schematic before assuming a key, switch or display label. The only meanings stated in the code are the comments on the outputs: `seg0` = seconds units, `seg1` = seconds tens, `seg2` = minutes units, `seg3` = minutes tens.

## Step-by-step: compile

1. Choose **Processing > Start Compilation** (or press **Ctrl+L**).
2. Watch the four stages in order:
   - **Analysis & Synthesis** — reads the Verilog and builds the logic.
   - **Fitter** — places that logic on the chip and routes the connections.
   - **Assembler** — creates the file that can be sent to the chip.
   - **Timing Analysis** — checks that signals arrive in time.
3. When it finishes, find `top.sof` in the project's `output_files/` folder.

The shipped build's fitter summary reports these numbers, so your result should be in the same ballpark:

| Measure | Shipped build |
|---|---|
| Logic utilization (ALMs) | 42 / 41,910 ( < 1 % ) |
| Total registers | 52 |
| Total pins | 30 / 499 ( 6 % ) |
| Timing models | Final |

## Step-by-step: program the board

1. Power the board and connect the USB cable to its FPGA JTAG port. Make sure the USB-Blaster driver is installed.
2. In Quartus, open **Tools > Programmer**.
3. Click **Hardware Setup...** and select **USB-Blaster**. Close the dialog.
4. Set **Mode** to **JTAG**.
5. Click **Add File...** and select `output_files/top.sof` inside your extracted project folder.
6. Tick the **Program / Configure** checkbox for the `top.sof` row.
7. Click **Start** and wait for the progress bar to reach 100%.

About `top.cdf`: the copy in the zip is a JTAG chain description. It lists an HPS device with `ActionCode(Ign)` — ignored — and the FPGA part `5CSXFC6D6F31`, which is configured from `top.sof`.

> [!WARNING]
> That `.cdf` contains the stale absolute path `E:/25BLC1081/output_files/` from the original author's machine. Regenerate the chain description in the Programmer for your own machine instead of copying that path.

If you just want to run the experiment, you can also download `Digital_Clock.zip`, extract it, and point the Programmer at its `Digital_Clock/output_files/top.sof` directly — no rebuild needed.

## Step-by-step: check it works

Look at the four displays in the order the code defines: `seg0` shows seconds units, `seg1` seconds tens, `seg2` minutes units, `seg3` minutes tens. You should see MM:SS counting up once per second, and the display should wrap from 59:59 back to 00:00.

The reset in the Verilog is **active-high**: the code clears the counters when `reset` is 1. Drive `PIN_AJ4` high to reset. Which control on your board reaches that pin is not in the source, so confirm it with the board manual before pressing anything.

The segment patterns are **active-low**: a 0 turns a segment on, and the encoder's blank value is all ones (`7'b1111111`). The source does not document which bit of `seg` corresponds to which physical bar of the display.

## How the code works

`top.v` contains four modules. Here is how they fit together, with exact excerpts and line numbers.

### `clock_divider` (lines 1–24)

The module takes `clk` and `reset` and produces `tick_1s` (ports at lines 2–4). Inside, one register holds the count:

```verilog
reg [25:0] count;

always @(posedge clk or posedge reset) begin
    if (reset) begin
        count <= 0;
        tick_1s <= 0;
    end else begin
        if (count == 50_000_000 - 1) begin
            count <= 0;
            tick_1s <= 1;
        end else begin
            count <= count + 1;
            tick_1s <= 0;
        end
    end
end
```

Excerpt: lines 7–22, exactly as in the file. The comparison value is `50_000_000 - 1`, so this assumes a 50 MHz input clock: after 50 million clock beats it sets `tick_1s` to 1. On the next beat, `count` is 0 again and `tick_1s` is 0, so the tick lasts exactly one clock cycle. If `reset` is 1, both `count` and `tick_1s` are set to 0.

### `segment` (lines 26–47)

This decoder takes a four-bit digit value `count` and drives the seven-bit `seg` output (ports at lines 27–28). It is a lookup table:

```verilog
always @(*) begin
    case (count)
        4'd0: seg = 7'b1000000;
        4'd1: seg = 7'b1111001;
        4'd2: seg = 7'b0100100;
        4'd3: seg = 7'b0110000;
        4'd4: seg = 7'b0011001;
        4'd5: seg = 7'b0010010;
        4'd6: seg = 7'b0000010;
        4'd7: seg = 7'b1111000;
        4'd8: seg = 7'b0000000;
        4'd9: seg = 7'b0010000;
        default: seg = 7'b1111111;
    endcase
end
```

Excerpt: lines 31–45. Notice that digits use 0 for lit segments and that the `default` case is all ones, which blanks the display. The source does not say which bit drives which physical segment, so do not assume an order.

### `time_counter` (lines 50–100)

The outputs are `sec_units` and `min_units` (four bits each) and `sec_tens` and `min_tens` (three bits each), declared at lines 51–56. First the reset branch:

```verilog
always @(posedge clk or posedge reset) begin
    if (reset) begin
        sec_units <= 0;
        sec_tens <= 0;
        min_units <= 0;
        min_tens <= 0;
    end else begin
```

Excerpt: lines 59–65. The "do it" value is 1, so this is an active-high reset. Notice `posedge reset` alongside `posedge clk`: the block also responds when reset rises, and the `if (reset)` branch clears all four values.

The counting logic is nested. Excerpt: lines 67–95.

```verilog
        // Seconds units
        if (sec_units == 9) begin
            sec_units <= 0;

            // Seconds tens
            if (sec_tens == 5) begin
                sec_tens <= 0;

                // Minutes units
                if (min_units == 9) begin
                    min_units <= 0;

                    // Minutes tens
                    if (min_tens == 5)
                        min_tens <= 0;
                    else
                        min_tens <= min_tens + 1;

                end else begin
                    min_units <= min_units + 1;
                end

            end else begin
                sec_tens <= sec_tens + 1;
            end

        end else begin
            sec_units <= sec_units + 1;
        end
```

Read it from the outside in. The seconds units increase until they reach 9; then they return to 0 and the seconds tens increase. When the seconds tens reach 5, they return to 0 and the minutes units increase. When the minutes units reach 9, the minutes tens increase, up to 5 — after which they return to 0. That is the rollover from 59:59 to 00:00. There are no hour registers.

The counting is synchronous: the registers change on a clock edge. The module's clock is the tick pulse from the divider, so each register update happens once per second. `end` lines for the `else` and `always` blocks follow at lines 96–98.

### `top` (lines 102–135)

The outer module has inputs `clk` and `reset` and outputs `seg0`–`seg3` (port list at lines 102–109). It wires the other modules together:

```verilog
wire tick_1s;

wire [3:0] sec_units, min_units;
wire [2:0] sec_tens, min_tens;

// Clock divider
clock_divider cd(clk, reset, tick_1s);

// Time counter
time_counter tc(
    tick_1s,
    reset,
    sec_units,
    sec_tens,
    min_units,
    min_tens
);

// Segment decoders
segment s0(sec_units, seg0);
segment s1({1'b0, sec_tens}, seg1);
segment s2(min_units, seg2);
segment s3({1'b0, min_tens}, seg3);
```

Excerpt: lines 111–133. The tens values are only three bits wide, but the decoder expects four bits. `{1'b0, sec_tens}` and `{1'b0, min_tens}` add a leading zero to make them four bits without changing their value. That is why the seconds-units and minutes-units decoders (already four bits) are connected directly.

## Things that go wrong

- **No USB-Blaster appears in Hardware Setup.** Check the cable is on the FPGA JTAG port, the board is powered, and the USB-Blaster driver is installed.
- **The Programmer reports the wrong device.** Reopen the device selection and pick `5CSXFC6D6F31C6` exactly; the fitter summary names that device.
- **Pin errors about the I/O standard.** Every `clk`, `reset` and `seg` pin must be `3.3-V LVTTL` in the Pin Planner.
- **Segments look reversed or wrong.** The source does not document the `seg` bit order. Check the board schematic and the manual, then confirm which bit lights which bar.
- **The clock runs at the wrong speed.** The divider compares against `50_000_000 - 1`. If your clock is not 50 MHz, that constant has to change.
- **Reset does nothing.** The reset is active-high; a board control that is active-low will not drive it as the code expects. Verify what actually reaches `PIN_AJ4`.
- **The chain file points at a nonexistent drive.** Regenerate `top.cdf` rather than reusing the shipped `E:/25BLC1081/output_files/` path.
- **No hours appear.** That is intentional: the code has counters only for seconds and minutes.

> [!TIP]
> The README links to a demo video and a DE-10 Standard programming manual if you want a second point of view while working through the board steps.

## Where to next

- [README.md](README.md)
- [top.v](top.v)
- [Digital_Clock.zip](Digital_Clock.zip)
- [Demo video](https://youtu.be/GR17irQIZ3U)
- [DE-10 Standard manual](https://www.manualslib.com/manual/1254404/Terasic-De10-Standard.html)
