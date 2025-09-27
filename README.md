# ⚡ My RTL Design & Synthesis Journey – *Silicon Saga Edition*  
[Explore the Workshop](https://www.vlsisystemdesign.com/rtl-design-using-verilog-with-sky130-technology/)

Hey there! I’m **Neeharika Chauhan**,  and this repository is my **personal journey through the RTL Design & Synthesis Workshop using the Sky130 PDK**.  

This repo documents **everything I learned**, all the **labs I completed**, and my reflections while building **Verilog designs that are hardware-aware, synthesizable, and optimized**.  

---

## 🌟 Table of Contents

- [🚀 About This Workshop](#about-this-workshop)  
- [🛠 My Prerequisites](#my-prerequisites)  
- [📅 Workshop Timeline](#workshop-timeline)  
- [💡 Day-wise Highlights](#day-wise-highlights)  
- [📌 My Learnings & Reflections](#my-learnings--reflections)  
- [🙏 Acknowledgements](#acknowledgements)  

---

## 🚀 About This Workshop

I joined this  to **bridge the gap between Verilog coding and real hardware understanding**. Here’s what I aimed to achieve:  

- Build **Verilog RTL designs from scratch**  
- Simulate and debug designs using **Icarus Verilog + GTKWave**  
- Understand **timing libraries, flip-flop coding styles, and combinational/sequential optimization**  
- Learn **logic synthesis** using **Yosys + Sky130 PDK**  
- Complete hands-on **labs on loops, generate blocks, and Ripple Carry Adders**  

> ⚡ *Personal Note*: For me, every lab was like a **chapter in my Silicon Saga** – theory became tangible, and every waveform told a story about my design.  

---

## 🛠 My Prerequisites

Before starting, I ensured I had:  

| Requirement | Status / My Notes |
|------------|----------------|
| Digital Logic Knowledge | ✔ Comfortable with gates, flip-flops, MUX/DEMUX |
| Linux Environment | ✔ Used WSL on Windows |
| Tools | ✔ `git`, `iverilog`, `gtkwave`, `yosys`, VS Code |
| Mindset | ✔ Ready to experiment and learn from mistakes |

---

## 📅 Workshop Timeline

| Day | Focus Area | My Key Takeaways |
|-----|-----------|----------------|
| Day 1 | Introduction to Verilog RTL Design & Synthesis | Learned **basic Verilog syntax**, simulations, and testbench writing. My first design came alive on **GTKWave**! |
| Day 2 | Timing Libraries & Efficient Flip-Flop Coding | Explored `.lib` timing libraries, **hierarchical vs flattened synthesis**, and best coding practices. I realized **why synthesis-aware coding matters**. |
| Day 3 | Combinational & Sequential Optimization | Learned to **reduce logic**, optimize sequential circuits, and handle **timing constraints** efficiently. |
| Day 4 | Gate-Level Simulation & Blocking vs Non-Blocking | Saw **how RTL and gate-level simulations differ**. Learned debugging techniques for **synthesis-simulation mismatches**. |
| Day 5 | Optimization in Synthesis | Mastered **if-else pitfalls, inferred latches, for loops, generate blocks**, and built an **8-bit Ripple Carry Adder**. Felt like a real hardware designer! |

> ⚡ *Reflection*: Each day, I tried not just to code, but to **understand the hardware behind the code**..  

---

## 💡 Day-wise Highlights

| Day | My Silicon Saga Summary |
|-----|------------------------|
| **Day 1** | My first steps: I wrote my first **synthesizable Verilog modules** and simulated them successfully. Exciting and a little nerve-wracking! |
| **Day 2** | I understood **timing libraries** and how flip-flop coding style affects the synthesized design. Learned the subtlety of RTL coding. |
| **Day 3** | Optimization felt like solving a puzzle: **reducing logic, improving speed, and minimizing area**. I loved seeing how small changes impacted results. |
| **Day 4** | Gate-level simulation taught me **why non-blocking vs blocking matters**. I debugged my designs and learned the **importance of RTL accuracy**. |
| **Day 5** | Optimization day! I tackled **inferred latches**, explored **for loops and generate blocks**, and built an **8-bit RCA**. It felt like I was designing real silicon. |

---

## 📌 My Learnings & Reflections

- Always **assign values in all paths** to avoid inferred latches  
- Use **generate blocks and loops** for scalable hardware design  
- Understanding **blocking vs non-blocking** is crucial for RTL correctness  
- Simulation & synthesis **must match**, otherwise your design may fail in hardware  
- Labs are more than exercises—they teach **hardware intuition**  

> ⚡ *My Takeaway*: RTL coding isn’t just about writing Verilog; it’s about **thinking like a digital designer**, anticipating hardware behavior, and writing code that’s **robust, scalable, and optimized**.  

---

## 🙏 Acknowledgements

I want to thank:  
* [Kunal Ghosh](https://www.linkedin.com/in/kunal-ghosh-vlsisystemdesign-com-28084836/) – Open-source RTL guidance  
* Open-source tools: **Yosys, Icarus Verilog, GTKWave, Sky130 PDK**  

![Author: Neeharika Chauhan](https://img.shields.io/badge/author-Neeharika%20Chauhan-blue)

---

> ⚡ *Final Thought*: This repository is my **Silicon Saga Chronicle**. Every lab, simulation, and waveform marks my journey from **Verilog beginner to hardware-aware RTL designer**. It’s personal, it’s practical, and it’s my story of conquering digital design.
