# Day 1: Introduction to Verilog RTL Design & Synthesis *Silicon Saga Edition*

Welcome to my **Day 1** RTL Workshop report!  
Today, I embarked on my journey into digital design by learning Verilog, open-source simulation with **Icarus Verilog (iverilog)**, and the basics of logic synthesis using **Yosys**. This report documents my practical labs, key learnings, and hands-on experiences as I built a strong foundation in RTL design.

---

## 📚 Table of Contents
1. [What I Learned: Simulator, Design, and Testbench](#1-what-i-learned-simulator-design-and-testbench)
2. [Getting Started with iverilog](#2-getting-started-with-iverilog)
3. [ Simulating a 2-to-1 Multiplexer](#3-simulating-a-2-to-1-multiplexer)
4. [Introduction to Yosys & Gate Libraries](#5-introduction-to-yosys--gate-libraries)
5. [Understanding .lib Files and Gate Flavors](#6-understanding-lib-files-and-gate-flavors)
6. [Synthesis Lab with Yosys](#7-my-synthesis-lab-with-yosys)

---

## 1. What I Learned: Simulator, Design, and Testbench

### 🔧 Simulator
Through my studies, I learned that a **simulator** is a software tool that checks digital circuit functionality by applying test inputs and viewing outputs. This helps me verify my design before hardware implementation.

### 🎯 Design
I discovered that the **design** is my Verilog code describing the intended logic functionality - the **behavioral representation** of the required specification.

### 🧪 Testbench
I understood that a **testbench** is a simulation environment that applies various inputs to my design and checks if the outputs are correct.

---

## 2. Getting Started with iverilog

**iverilog** is an open-source simulator for Verilog that I used throughout my lab. Here's the simulation flow I followed:

```
(RTL) + Testbench → iverilog → Executable → VCD file → GTKWave
```

I learned that both design and testbench are provided as input to iverilog, and the simulator produces a `.vcd` file for waveform viewing in GTKWave.

---
## 3. Simulating a 2-to-1 mux
I successfully simulated a **2-to-1 multiplexer** using iverilog! Here's how I did it:

### Step 1: Setting Up My Environment
```shell
# I installed the required tools
sudo apt install iverilog
sudo apt install gtkwave
```

### Step 2: Running My Simulation
```shell
# I compiled my design and testbench
iverilog good_mux.v tb_good_mux.v

# I ran the simulation
./a.out

# I viewed the waveform in GTKWave
gtkwave tb_good_mux.vcd
```

### My Simulation Results
I captured my simulation waveform and saved it as `gtkwave_good_mux_simulation.png`. The waveform clearly showed:
- The select signal `sel` toggling every 75 time units
- Input `i0` toggling every 10 time units  
- Input `i1` toggling every 55 time units
- Output `y` correctly following the multiplexer logic

![My GTKWave Simulation Results](./assets/lab2%20mux.png)
![GVIM](./assets/lab%202%20gvim.png)

---
## 4. Introduction to Yosys & Gate Libraries

### What I Learned About Synthesis
**Synthesis** is the process I used to convert my RTL design to gate-level representation. 

### My Experience with Yosys
**Yosys** is a powerful open-source synthesis tool helps to:
- Convert HDL (Verilog) to gate-level netlist
- Perform logic optimization on design
- Map logic to technology-specific cells
- Provide verification capabilities 

### The Synthesis Flow 
```
 RTL Design + .lib file → Yosys → My Netlist → write_verilog
```

Where I learned:
- **RTL Design:** My Verilog behavioral code
- **.lib file:** Technology library containing gate definitions
- **Netlist:** Gate-level representation of my design

---
## 5. Understanding .lib Files and Gate Flavors

### What is a .lib File?
A `.lib` file is a **collection of logical modules** that includes:
- Basic logic gates (AND, OR, NOT, etc.)
- Sequential elements (flip-flops, latches)
- **Different flavors** of the same gate

### Why Different Gate Flavors?

#### Performance Considerations
The **combinational delay** in logic paths determines the maximum operating speed:
```
Tclk > Tcq + Tcombi + Tsetup
```
### Selection Strategy
The synthesizer needs guidance to select optimal cell flavors:
- **Too many fast cells:** Bad circuit (power/area issues, hold violations)
- **Too many slow cells:** Sluggish circuit (performance issues)
- **Solution:** Use **constraints** to guide the synthesizer

---
## 6. Synthesis Lab with Yosys

Successfully synthesized `good_mux` design using Yosys! 

### Yosys Commands

1. **started Yosys**
   ```shell
   yosys
   ```

2. **read the liberty library**
   ```shell
   read_liberty -lib ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib
   ```

3. **read  Verilog design**
   ```shell
   read_verilog good_mux.v
   ```

4. **synthesized the design**
   ```shell
   synth -top good_mux
   ```

5. **technology mapping**
   ```shell
   abc -liberty ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib
   ```

6. **netlist**
   ```shell
   show
   ```

7. **netlist to file**
   ```shell
   write_verilog -noattr good_mux_netlist.v
   ```

### My Synthesis Results
I successfully generated the gate-level netlist and captured the synthesized circuit diagram. The image below shows my synthesized multiplexer design:

![My Synthesized Netlist](./assets/lab3%202.png)

---
---

##  Conclusion & Next Steps

Day 1 of my RTL Workshop provided a solid foundation in **Verilog RTL design, simulation, and synthesis**. I successfully:
- Wrote and simulated a 2-to-1 multiplexer using **iverilog**.
- Learned how to create and use a **testbench** for verification.
- Understood the **synthesis flow** using **Yosys** and gate libraries.
- Verified that my gate-level netlist matches the RTL design outputs.

**Next Steps:**
- Explore more complex combinational and sequential circuits.
- Learn about **timing analysis and constraints** in synthesis.
- Start building my own small project combining multiple modules.

Overall, Day 1 helped me gain confidence in **writing, simulating, and synthesizing RTL designs**, setting the stage for deeper digital design exploration in the coming days.
