# 🌌 Day 4: Gate-Level Simulation, Blocking vs Non-Blocking, and Synthesis-Simulation Mismatch – *Silicon Saga Edition*

Welcome to **Day 4** of my RTL journey! Today, we dive into the post-synthesis world, exploring:

- **Gate-Level Simulation (GLS)**
- **Blocking vs. Non-Blocking Assignments**
- **Synthesis-Simulation Mismatch**

We'll mix theory with practical labs for a hands-on understanding.

---

## 📌 Table of Contents

1. [Gate-Level Simulation (GLS)](#1-gate-level-simulation-gls)
2. [Synthesis-Simulation Mismatch](#2-synthesis-simulation-mismatch)
3. [Blocking vs Non-Blocking Assignments](#3-blocking-vs-non-blocking-assignments)
   - [Blocking Statements](#31-blocking-statements)
   - [Non-Blocking Statements](#32-non-blocking-statements)
   - [Quick Comparison](#33-quick-comparison)
4. [Labs](#4-labs)
5. [Key Takeaways](#5-key-takeaways)

---

## 1️⃣ Gate-Level Simulation (GLS)

**Gate-Level Simulation** checks  **synthesized design** for functional correctness, timing, and testability.

**Why GLS matters:**

| Purpose | Details |
|---------|---------|
| **Verify Synthesis** | Confirms RTL → gates translation is accurate |
| **Timing Check** | Uses SDF-annotated delays to catch setup/hold violations |
| **Test Validation** | Ensures scan chains and DFT structures work |

**Types of GLS:**

- **Functional GLS:** Logic-only, often zero/unit delays  
- **Timing GLS:** Includes realistic delays to mimic hardware

**When:** Post-synthesis, pre-layout.  

---

## 2️⃣ Synthesis-Simulation Mismatch

Mismatch occurs when **RTL simulation ≠ post-synthesis simulation/hardware**.  

**Common causes:**

- Using **non-synthesizable constructs** (`initial`, `#delays`)  
- **Incomplete coding** (missing `else`, wrong sensitivity list)  
- Tool interpretation differences

> **Pro Tip:** Write **clean, synthesizable, unambiguous RTL** to avoid surprises.

---

## 3️⃣ Blocking vs Non-Blocking Assignments

Verilog offers **two procedural assignment types**:

### 3.1 Blocking (`=`)

- **Executes immediately**, in code order  
- Best for **combinational logic**  
- **Example:**
```verilog
always @(*) y = a & b;
```
### 3.2 Non-Blocking Assignments (`<=`)  

- **Execution:** Scheduled, runs at the end of the timestep  
- **Best for:** Sequential logic (flip-flops)  
- **Example:**
```verilog
always @(posedge clk) q <= d;
```

---

### 3.3 Quick Comparison: Blocking vs Non-Blocking

| Feature                     | Blocking (`=`)          | Non-Blocking (`<=`)         |
|-------------------------------|----------------------|----------------------------|
| Execution                    | Immediate             | Scheduled                  |
| Typical Use                  | Combinational         | Sequential (FFs)           |
| Intermediate variable effect | Updates instantly     | Updates applied later      |
| Inferred hardware            | Gates                 | Flip-flops                 |

---

## 4️⃣ Labs 

### Lab 1: Ternary MUX
```verilog
module ternary_operator_mux(input i0, i1, sel, output y);
  assign y = sel ? i1 : i0;
endmodule
```
![lab1](./assets/lab1.png)

---

### Lab 2: Synthesis Using Yosys
Synthesize the above MUX using Yosys.  
_Follow the standard Yosys synthesis flow._
```shell
yosys -p "synth -top ternary_operator_mux; write_verilog ternary_operator_mux_synth.v" ternary_operator_mux.v
```
![lab2](./assets/lab2.png)

---

### Lab 3: Gate-Level Simulation (GLS) of MUX
Synthesize the MUX using standard Yosys flow
Inspect the generated gate-level netlist
```shell
iverilog /path/to/primitives.v /path/to/sky130_fd_sc_hd.v ternary_operator_mux.v testbench.v -o mux_gls.out
vvp mux_gls.out
```
![lab3](./assets/day4%20l3.png)

---

### Lab 4: Bad MUX Example 
Verilog code with intentional issues:

```verilog
module bad_mux (input i0, input i1, input sel, output reg y);
  always @ (sel) begin
    if (sel)
      y <= i1;
    else 
      y <= i0;
  end
endmodule
```
### Issues:
Incomplete sensitivity list
Non-blocking used in combinational logic

**Corrected version:**
```verilog
always @ (*) begin
  if (sel)
    y = i1;
  else
    y = i0;
end
```

![lab4](./assets/day5%20l4.png)

---

### Lab 5: GLS of Bad MUX

Perform GLS on the `bad_mux`.  
Expect simulation mismatches or warnings due to above issues.

![lab5](./assets/day4%20l5.png)

---
### Lab 6: Synthesize & Observe
Verilog code:

```verilog
module blocking_caveat (input a, input b, input c, output reg d);
  reg x;
  always @ (*) begin
    d = x & c;
    x = a | b;
  end
endmodule
```

**Corrected order:**
```verilog
always @ (*) begin
  x = a | b;
  d = x & c;
end
```
![lab6](./assets/day4%20l6.png)

---

## 5️⃣ Summary

Day 4 focused on **post-synthesis verification and correct RTL coding practices**. Key points covered:  

- **Gate-Level Simulation (GLS):** Validates synthesized netlists for **functional correctness, timing, and testability**. Always simulate both RTL and GLS to catch potential hardware issues early.  
- **Synthesis-Simulation Mismatch:** Avoid mismatches by writing **synthesizable, unambiguous RTL** with complete sensitivity lists and proper coding practices.  
- **Blocking vs Non-Blocking Assignments:**  
  - **Blocking (`=`):** Use for combinational logic; executes **immediately** in code order.  
  - **Non-Blocking (`<=`):** Use for sequential logic; updates **scheduled at the end of the timestep**.  
- **Labs Reinforce:**  
  - Proper MUX design using ternary operators  
  - Correct assignment practices in combinational and sequential logic  
  - Pitfalls like incomplete sensitivity lists or wrong assignment type  
- ⚡ **Pro Tip:** Always **simulate RTL + gate-level netlist**, check warnings, and order assignments carefully to prevent functional bugs.  

> In short: Day 4 equips you to **write clean, synthesizable RTL** and **verify it rigorously**, bridging the gap between code and silicon.
**transform into lean, high-speed silicon-ready circuits**.  