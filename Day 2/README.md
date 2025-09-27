# 🌟 Day 2: Timing Libraries, Synthesis Approaches & Efficient Flip-Flop Coding – *Silicon Saga Edition*

Welcome to **Day 2** of the RTL Workshop!   
1️⃣ Understanding the `.lib` timing library (`sky130_fd_sc_hd__tt_025C_1v80.lib`) used in open-source PDKs.  
2️⃣ Comparing **Hierarchical** vs. **Flattened** synthesis approaches.  
3️⃣ Exploring **efficient flip-flop coding styles** for robust RTL design.

---

## 📚 Contents

- [Timing Libraries](#timing-libraries)  
  - [SKY130 PDK Overview](#sky130-pdk-overview)  
  - [Decoding `tt_025C_1v80`](#decoding-tt_025c_1v80)  
  - [Exploring the .lib File](#exploring-the-lib-file)  

- [Hierarchical vs. Flattened Synthesis](#hierarchical-vs-flattened-synthesis)  
  - [Hierarchical Synthesis](#hierarchical-synthesis)  
  - [Flattened Synthesis](#flattened-synthesis)  
  - [Key Differences](#key-differences)  

- [Flip-Flop Coding Styles](#flip-flop-coding-styles)  
  - [Asynchronous Reset D Flip-Flop](#asynchronous-reset-d-flip-flop)  
  - [Asynchronous Set D Flip-Flop](#asynchronous-set-d-flip-flop)  
  - [Synchronous Reset D Flip-Flop](#synchronous-reset-d-flip-flop)  

- [Simulation & Synthesis Workflow](#simulation--synthesis-workflow)  
  - [Icarus Verilog Simulation](#icarus-verilog-simulation)  
  - [Synthesis with Yosys](#synthesis-with-yosys)  

---

## ⏱ Timing Libraries

### SKY130 PDK Overview

The **SKY130 PDK** is an open-source Process Design Kit based on **SkyWater 130nm CMOS technology**. It consists of: 
- Timing, power, and process variation data  
- Standard cell libraries for synthesis and place & route  
- Models for accurate RTL-to-GDS design flow  

💡 *Think of the PDK as the “DNA” of your silicon!*  

### Decoding `tt_025C_1v80`

| Field       | Meaning |
|------------|---------|
| `tt`       | Typical process corner |
| `025C`     | 25°C operating temperature |
| `1v80`     | 1.8V core voltage |

> This tells you exactly which **process, voltage, and temperature** the library models.

### Exploring the .lib File
To open the sky130_fd_sc_hd__tt_025C_1v80.lib file:

1. **Install text editor:**
   ```shell
   sudo apt install gedit
   ```
2. **Open the file:**
   ```shell
   gedit sky130_fd_sc_hd__tt_025C_1v80.lib
   ```
 ![libraryfile](./assets/day2%20lib.png)


---
## ⚡ Hierarchical vs. Flattened Synthesis :

In RTL synthesis, **how you organize your modules matters**. Today, we explore the two main approaches: **Hierarchical** and **Flattened synthesis**, each with its own vibe.  

---

### 🏛 Hierarchical Synthesis

Think of this as **keeping the LEGO bricks in separate boxes**. Each module is synthesized individually, preserving the structure defined in your RTL.

- **How it Works:** Tools like Yosys maintain the module boundaries and analyze each block independently. Commands like `hierarchy` are your friends here.  
- **Perks ✨:**  
  - Faster for **big designs** – synthesis won’t choke on complexity  
  - Debugging is easier – you can trace signals straight to RTL  
  - Modular design – makes integration with other projects smoother  
- **Trade-offs ⚠️:**  
  - Optimization is **local**, no magic across modules  
  - Reporting may need some extra configuration  

**Visual Example:**  
![Hierarchical Example](./assets/hier.png)

---

### 🌐 Flattened Synthesis

This approach is like **pouring all LEGO bricks into a single pile**. It eliminates hierarchy to create a unified netlist that can be optimized globally.

- **How it Works:** Yosys `flatten` collapses the hierarchy into one flat design.  
- **Why you’d use it 🔍:**  
  - Unlocks **cross-module optimizations**  
  - Produces a single, unified netlist for downstream tools  
- **Caution ⚠️:**  
  - Slower for huge designs  
  - Debugging becomes more complex  
  - Can create a memory-heavy, dense netlist  

**Visual Example:**  
![Flattened Example](./assets/flatten.png)

> **Pro Tip 💡:** Hierarchical synthesis = clarity & speed; Flattened synthesis = maximum optimization potential.

---

### 🔑 Quick Comparison

| Feature                  | Hierarchical 🎯          | Flattened 🌐             |
|---------------------------|-------------------------|-------------------------|
| Module Structure          | Preserved               | Collapsed               |
| Optimization Scope        | Module-level            | Whole-design            |
| Speed                     | Fast for large designs  | Slower                  |
| Debugging                 | Easy, RTL-friendly      | Tricky                  |
| Output                    | Modular & neat          | Single, complex netlist |
| Best Use Case             | Debug & modular design  | Aggressive optimization |

---

## 🔁 Flip-Flop Coding Styles – *Keep your data safe!*  

Flip-flops are **the memory cells of your digital brain**. Let’s explore smart, robust ways to code them.

### 🚨 Asynchronous Reset D Flip-Flop

```verilog
module dff_asyncres(input clk, input async_reset, input d, output reg q);
  always @(posedge clk, posedge async_reset)
    if (async_reset)
      q <= 1'b0;  // reset immediately
    else
      q <= d;
endmodule
```
### 🚨 Asynchronous Set D Flip-Flop
```verilog
module dff_async_set(input clk, input async_set, input d, output reg q);
  always @(posedge clk, posedge async_set)
    if (async_set)
      q <= 1'b1;  // set immediately
    else
      q <= d;
endmodule
```
### 🚨 Synchronous Reset D Flip-Flop
```verilog
module dff_syncres(input clk, input sync_reset, input d, output reg q);
  always @(posedge clk)
    if (sync_reset)
      q <= 1'b0;
    else
      q <= d;
endmodule
```
---
### 🔑 Simulation & Synthesis Workflow – Let's make it alive!
### Icarus Verilog Simulation

```shell
iverilog dff_asyncres.v tb_dff_asyncres.v
./a.out
gtkwave tb_dff_asyncres.vcd
```
 **View Waveform:**
   ```shell
   gtkwave tb_dff_asyncres.vcd
   ```
![diffasyncreswaveform](./assets/async%20reset.png)

### Yosys -RTL TO Gate level
 ```shell
yosys
read_liberty -lib /path/to/sky130_fd_sc_hd__tt_025C_1v80.lib
read_verilog /path/to/dff_asyncres.v
synth -top dff_asyncres
dfflibmap -liberty /path/to/sky130_fd_sc_hd__tt_025C_1v80.lib
abc -liberty /path/to/sky130_fd_sc_hd__tt_025C_1v80.lib
show
  ```
![diffasyncres](./assets/diff_asyncres.png)

---

## 📝 Day 2 Summary – *Silicon Saga Wrap-Up*

Today, I explored the heart of RTL design and synthesis!  

- **🕰 Timing Libraries:** I learned to decode `.lib` files like `sky130_fd_sc_hd__tt_025C_1v80.lib`, understanding process corners, voltage, and temperature dependencies.  
- **🏛 Hierarchical vs 🌐 Flattened Synthesis:** Now I know when to **keep modules intact** for clarity and when to **flatten designs** for ultimate optimization.  
- **🔁 Flip-Flop Coding:** I saw efficient coding patterns for **asynchronous reset/set** and **synchronous reset**, keeping data safe and predictable.  
- **⚙ Simulation & Synthesis Workflow:** I can now simulate RTL in **Icarus Verilog**, visualize waveforms in **GTKWave**, and synthesize gate-level netlists in **Yosys**, mapping my design to real silicon cells.   
  

> 🌟 Keep pushing RTL to the next level – every simulation and synthesis run brings you **closer to real silicon mastery!**  
