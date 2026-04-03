# Verilog Description Styles: Structural, Dataflow, Behavioral

## Standard-grounded note

The IEEE 1364 Verilog standard mainly defines **language constructs**, not a single formal table called "structural, dataflow, behavioral styles."  
So the mapping below is an **interview-friendly inference from the standard**:

- **Structural** maps to **gate instantiation** and **module instantiation**.
- **Dataflow** maps to **continuous assignments**.
- **Behavioral** maps to **procedural statements** inside `initial` and `always`.

## Best Interview Answer

In Verilog, **structural modeling** describes a circuit by **instantiating gates or submodules and wiring them together**.  
**Dataflow modeling** describes a circuit by **writing continuous equations and expressions** that drive nets.  
**Behavioral modeling** describes **what the design does over time** using procedural blocks such as `always` and `initial`.

If you want the shortest interview line:

**Structural = connections, Dataflow = equations, Behavioral = procedures.**

## Definitions Table

| Style | Standard-backed construct | Interview definition | Typical syntax | Best way to say it in an interview |
| --- | --- | --- | --- | --- |
| **Structural** | Gate instantiation, module instantiation | You describe the hardware as a **collection of connected components**. The code mirrors the circuit structure or hierarchy. | `and g1(y, a, b);`<br>`full_adder u1(.a(a), .b(b), .sum(sum));` | "Structural modeling means I build the design by instantiating gates or modules and wiring them together." |
| **Dataflow** | Continuous assignment | You describe **how data moves from inputs to outputs** using expressions, without explicitly instantiating gates. | `assign y = (a & b) | c;` | "Dataflow modeling means I express the logic as equations or continuous assignments." |
| **Behavioral** | Procedural statements in `initial` / `always` | You describe **the behavior of the system**, often with sequencing, conditions, cases, loops, and event control. | `always @(posedge clk) q <= d;` | "Behavioral modeling means I describe what the hardware does using procedural blocks." |

## Slightly Better Interview Version

If the interviewer wants a more polished answer, say:

> In Verilog, structural modeling focuses on **how the hardware is built**, dataflow modeling focuses on **what expression drives a signal**, and behavioral modeling focuses on **how the design behaves over time** using procedural logic.

## How the Standard Supports This Mapping

- **Structural**: The standard defines **gate instance declarations** and says a gate or switch instance declaration begins with a gate or switch primitive keyword. It also defines **module instantiation**, where one module incorporates a copy of another module into itself.
- **Dataflow**: The standard defines the **continuous assignment statement**, which places a continuous assignment on a net. It further says such assignments are continuous and automatic, meaning the right-hand side is reevaluated whenever an operand changes.
- **Behavioral**: The standard says behavioral models contain **procedural statements** inside procedures, and that activity starts at the control constructs `initial` and `always`.

## Quick Comparison

| Point | Structural | Dataflow | Behavioral |
| --- | --- | --- | --- |
| Main idea | Build from blocks | Write logic equations | Write procedures |
| Closest question it answers | "How is it connected?" | "What drives this signal?" | "What does it do?" |
| Common use | Gate-level or hierarchical composition | Combinational logic expressions | RTL and testbench-style procedural description |
| Main keywords | gate types, module names | `assign` | `always`, `initial` |

## Minor But Important Distinctions

### Structural vs Gate-Level

- **Structural** is the broader idea.
- **Gate-level** is usually a **specific kind of structural modeling**.
- If you instantiate `and`, `or`, `not`, `buf`, etc., that is both **gate-level** and **structural**.
- If you instantiate bigger building blocks such as `alu`, `mux4`, or `full_adder`, that is still **structural**, but not usually called **gate-level**.

Best interview line:

> Gate-level modeling is usually a subset of structural modeling. Structural means "connecting components," while gate-level means those components are actual logic primitives or a synthesized netlist.

### Structural vs Hierarchical

- **Hierarchical modeling** emphasizes building a design from **submodules**.
- In practice, hierarchical code is usually also called **structural** because you are still describing interconnection.
- So in interviews, treating **hierarchical modeling** as a common form of **structural modeling** is safe.

### Dataflow vs Behavioral

- **Dataflow** uses **continuous assignments** like `assign y = a & b;`.
- **Behavioral** uses **procedural blocks** like `always @(*) y = a & b;`.
- Both can describe the **same combinational logic**, but the style and semantics differ.
- Dataflow feels more like an equation; behavioral feels more like a procedure.

Memory hook:

> If it looks like math, it is usually dataflow. If it looks like a program block, it is usually behavioral.

### Behavioral vs RTL

- **Behavioral** is a **style of writing** with procedural statements.
- **RTL** is an **abstraction level**, not just a syntax style.
- Most synthesizable RTL is written using **behavioral** `always` blocks, and sometimes **dataflow** assignments too.
- So **behavioral** and **RTL** are related, but they are **not identical terms**.

Best interview line:

> RTL is an abstraction level about registers and combinational transfer between them; behavioral is the procedural style often used to write RTL.

### Behavioral vs Testbench-Style Behavioral

- Not all behavioral Verilog is synthesizable.
- A clocked `always @(posedge clk)` block can be RTL.
- An `initial` block with delays like `#10` is usually **testbench-style behavioral**, not synthesizable design RTL.

### Dataflow vs RTL

- Dataflow code can be part of RTL when it describes synthesizable combinational logic.
- But **dataflow alone** does not capture the full RTL picture when registers and clocked behavior matter.
- So a short safe statement is: **dataflow can be used inside RTL, but RTL is broader**.

## Fast Memory Notes

- **Structural**: think **parts and wires**.
- **Gate-level**: think **actual gates**.
- **Hierarchical**: think **modules inside modules**.
- **Dataflow**: think **equations**.
- **Behavioral**: think **procedures**.
- **RTL**: think **registers plus data movement between them**.

## Safe Interview Phrases

- "Structural is the broad connection-based style; gate-level is the lower-level version of that style."
- "Dataflow is expression-driven, usually with `assign`."
- "Behavioral is procedure-driven, usually with `always` or `initial`."
- "RTL is not exactly one of the classic three styles; it is an abstraction level, often written behaviorally."

## Recommended Add-ons

- Add one **small code example per style** using the same circuit, such as a `2:1 mux`.
- Add an **"RTL vs gate-level"** note, since interviewers often connect behavioral/dataflow answers to RTL.
- Add a **"can styles be mixed?"** note, because many practical Verilog modules combine multiple constructs.

## Sources

- IEEE Std 1364-2005 PDF mirror: https://www.eg.bucknell.edu/~csci320/2016-fall/wp-content/uploads/2015/08/verilog-std-1364-2005.pdf
- IEEE SA standard page for IEEE 1364-2005: https://standards.ieee.org/standard/1364-2005.html

## Clauses Used

- Continuous assignment: IEEE 1364-2005, Clause `6.1.2`
- Gate instantiation: IEEE 1364-2005, Clause `7.1.1`
- Behavioral model overview: IEEE 1364-2005, Clause `9.1`
- `initial` / `always` procedures: IEEE 1364-2005, Clause `9.9`
- Module instantiation: IEEE 1364-2005, Clause `12.1.2`
