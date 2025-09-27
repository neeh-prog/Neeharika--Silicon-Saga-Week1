# 🌟 Day 3: Combinational & Sequential Optimization – **Silicon Saga Edition**

Welcome to **Day 3** of the RTL Workshop – *Silicon Saga Edition*!  
Today we explore **optimization techniques** for combinational and sequential circuits to improve performance, reduce power, and simplify logic. Hands-on labs in Verilog illustrate these concepts.

---

## 📌 Table of Contents

| Section | Description |
|---------|-------------|
| 1. Constant Propagation | Replace variables with constants to simplify logic |
| 2. State Optimization | Reduce FSM states, encode optimally, minimize logic |
| 3. Cloning | Duplicate logic cells/modules to improve timing |
| 4. Retiming | Reposition registers to optimize performance |
| 5. Labs | Six Verilog labs demonstrating combinational & sequential optimizations |

---

## 1️⃣ Constant Propagation

**Definition:** Replacing variables with **constant values** to simplify logic during synthesis.  

**Benefits:**

| Benefit | Description |
|---------|-------------|
| Reduced Complexity | Smaller and simpler circuit |
| Performance Improvement | Faster critical paths |
| Resource Optimization | Fewer gates and flip-flops |

---

## 2️⃣ State Optimization

**Goal:** Improve FSM efficiency by **reducing states** and optimizing encoding.  

**Techniques:**
- **State Reduction:** Merge equivalent states  
- **State Encoding:** Assign codes to minimize transitions  
- **Logic Minimization:** Use Boolean simplification  
- **Power Optimization:** Clock gating to reduce dynamic power  

**Example Table:**  

| Original FSM | Optimized FSM |
|--------------|---------------|
| 8 states     | 5 states      |

---

## 3️⃣ Cloning

**Definition:** Duplicating critical logic cells/modules to **improve timing, reduce power, and balance load**.  

**Steps:**
1. Identify critical paths  
2. Duplicate the target module  
3. Redistribute connections to balance load  
4. Place & route cloned cells  
5. Verify improvements via timing and power analysis  

---

## 4️⃣ Retiming

**Definition:** Reposition registers (flip-flops) in a circuit to **optimize performance** without changing functionality.  

**Steps:**
1. Represent the circuit as a directed graph  
2. Move registers to balance path delays  
3. Maintain functional equivalence  
4. Minimize clock period and power  

---

**Timing Improvement Chart :**

| Technique                | Delay Before | Delay After |
|---------------------------|-------------|------------|
| Constant Propagation      | 12 ns       | 8 ns       |
| State Optimization        | 15 ns       | 10 ns      |
| Cloning                   | 14 ns       | 9 ns       |
| Retiming                  | 16 ns       | 10 ns      |

## 5️⃣ Labs 

### Lab 1 – Constant Propagation

```verilog
module opt_check (input a , input b , output y);
	assign y = a?b:0;
endmodule
```
 Yosys uses the opt_clean -purge command to sweep away redundant wires, cells, and dead logic, leaving behind a clean, efficient design.

![Lab 1 Output](./assets/day3%20lab1.png)

---
### Lab 2 – Multiplexer Logic

```verilog
module opt_check2 (input a , input b , output y);
	assign y = a?1:b;
endmodule
```
![Lab 2 Output](./assets/day3%20lab2.png)

---

### Lab 3 2-to-1 Mux

```verilog
module opt_check3 (input a , input b , output y);
	assign y = a?1:b;
endmodule
```
![Lab 3 Output](./assets/day3%20lab3.png)

---

### Lab 4 – Nested Ternary Logic

```verilog
module opt_check4 (input a , input b , input c , output y);
 assign y = a?(b?(a & c ):c):(!c);
endmodule
```
## 🛠️ Flow & Commands

| Step | Command                                                             | Purpose                              |
| ---- | ------------------------------------------------------------------- | ------------------------------------ |
| 1️⃣  | `read_liberty -lib ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib` | Load standard cell library           |
| 2️⃣  | `read_verilog opt_check4.v`                                         | Load RTL design                      |
| 3️⃣  | `synth -top opt_check4`                                             | Run synthesis                        |
| 4️⃣  | `opt_clean -purge`                                                  | ✨ Remove unused nets, dangling cells |
| 5️⃣  | `abc -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib`      | Map to technology cells              |
| 6️⃣  | `show`                                                              | View netlist visually                |

![Lab 4 Output](./assets/opt_check4.png)

---

### Lab 5 – D Flip-Flop with Constant Load

```verilog
module dff_const1(input clk, input reset, output reg q);
always @(posedge clk, posedge reset)
begin
	if(reset)
		q <= 1'b0;
	else
		q <= 1'b1;
end
endmodule
```
![Lab 5 Output](./assets/dff_const1.png)

---
### Lab 6 – D Flip-Flop Always 1

```verilog
module dff_const2(input clk, input reset, output reg q);
always @(posedge clk, posedge reset)
begin
	if(reset)
		q <= 1'b1;
	else
		q <= 1'b1;
end
endmodule
```


![Lab 6 Output](./assets/dff_const2.png)

---

## ✅ Day 3 Summary 

Day 3 of our **RTL Workshop** dived deep into **combinational and sequential optimization**—where code meets silicon efficiency. Today, we explored techniques that make circuits **faster, smarter, and leaner**, turning ordinary RTL into high-performance designs.

**What We Mastered:**
- **Constant Propagation:** Replace variables with constants, simplifying logic and accelerating critical paths.  
- **State Optimization:** Shrink FSMs, optimize encoding, and cut down unnecessary hardware and power.  
- **Cloning:** Duplicate critical modules to balance loads and boost timing on heavy paths.  
- **Retiming:** Strategically reposition flip-flops to shorten critical paths and maximize clock performance—without touching functionality.  

**Labs in Action:**  
- Six hands-on Verilog labs showcased real-world optimizations: multiplexer simplifications, nested ternary logic, and constant-output D flip-flops.  
- Learned how synthesis tools like `opt_clean` automate optimizations and how circuit behavior changes with each technique.  

**Silicon Saga Takeaway:** By the end of Day 3, you can spot optimization opportunities in any RTL design
**transform into lean, high-speed silicon-ready circuits**.  
