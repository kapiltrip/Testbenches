# Task vs Function in Verilog

| Aspect | Task | Function | Why this difference exists |
| --- | --- | --- | --- |
| **Basic role** | A task is a **general procedural subroutine**. It can perform multi-step behavior and support multiple goals. | A function is a **value-producing procedural subroutine**. Its stated purpose is to take input(s) and return a **single value**. | The Verilog standard says a function "shall return a single value," while a task "shall not return a value," and it says a task can support multiple goals and compute multiple result values. |
| **How you use it** | You invoke a task as a **statement** using a task-enable statement, like `do_it(a,b,c);`. | You invoke a function as part of an **expression**, like `y = f(a,b);`. | The standard says a task is enabled from a statement, while "a function call is an operand within an expression." |
| **Return style** | No direct return value; results come back through **output/inout arguments**. | Returns one value through the **function name / return value**. | The standard explicitly contrasts these two result mechanisms. |
| **Time behavior** | A task **may consume simulation time**. It may contain time controls such as `#`, `@`, or waits. | A function must execute in **one simulation time unit** and must not contain time-controlled statements like `#`, `@`, or `wait`. | This is the most important semantic difference in pure Verilog. |
| **Calling other subroutines** | A task can call **other tasks and functions**. | A function **cannot enable a task**. | The standard gives this as a direct distinguishing rule. |
| **Arguments (pure Verilog)** | A task can have **zero or more** arguments, and may use **input, output, inout**. | A function must have **at least one input** and may **not** have output or inout arguments. | This is a pure-Verilog restriction; SystemVerilog later relaxes it. |
| **Allowed assignments inside body** | Tasks may use normal procedural statements, including nonblocking assignments, subject to the usual language rules. | A function shall not contain **nonblocking assignments** or **procedural continuous assignments**. | The restriction exists because the function is meant to behave like a clean expression-valued computation. |
| **Event triggers** | A task may include event-related behavior. | A function shall not have **event triggers**. | Again, functions are deliberately more restricted than tasks. |
| **Reentrancy / storage** | A task may be **static** or **automatic**; automatic tasks get fresh storage for each invocation. | A function may also be **static** or **automatic**; automatic functions are reentrant and can support recursion. | Verilog-2001/2005 added `automatic`; without it, task/function storage is shared across calls. |
| **Best mental model** | Think: **procedure** or **mini-algorithm / action sequence**. | Think: **computation** or **expression helper**. | This matches exactly how the standard defines their invocation and restrictions. |

## Source

- IEEE Std 1364-2005 (Bucknell mirror): https://www.eg.bucknell.edu/~csci320/2016-fall/wp-content/uploads/2015/08/verilog-std-1364-2005.pdf

## Recommended Add-ons

- Add a short **example code** section showing one task and one function side by side.
- Add a **"common interview traps"** section, especially around timing controls and return values.
- Add a **SystemVerilog note** explaining where function/task rules differ from pure Verilog.
