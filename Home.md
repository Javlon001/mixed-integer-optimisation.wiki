# Welcome to the Mixed-Integer Optimization Wiki! 

This wiki provides comprehensive resources and insights on solving **mixed-integer optimization problems**, we hope this wiki will be your go-to resource.

---

## Getting Started

In this wiki you will learn about Mixed-Integer Optimization Problem's:
- Decision Variables
- Objective Functions
- Contraints 


---

## Core Concepts in Mixed-Integer Optimization

### 1. **Decision Variables**
Decision variables represent the quantities that need to be determined in the optimization process. In mixed-integer problems, these variables can take on:
- **Continuous values** (e.g., `x ∈ ℝ`).
- **Integer values** (e.g., `y ∈ ℤ`).
- **Binary values** (`0` or `1`) for decisions like "yes/no" or "on/off."

#### Example:
- `x1`: Number of products to manufacture.
- `x2`: Whether to open a factory (`1 = open`, `0 = closed`).

---

### 2. **Objective Function**
The objective function defines what you aim to optimize:
- **Minimize** (e.g., costs, risks, energy usage).
- **Maximize** (e.g., profits, efficiency, output).

#### Example:
For a cost-minimization problem:
 **Minimize** Z = c<sub>1</sub> x<sub>1</sub> + c<sub>2</sub> x<sub>2</sub>
Where:
- \( c<sub>1</sub>, c<sub>2</sub> \): Cost coefficients.
- \( x<sub>1</sub>, x<sub>2</sub> \): Decision variables.

---

### 3. **Constraints**
Constraints impose restrictions on the decision variables, ensuring feasible solutions. These can be:
- **Linear inequalities** (e.g., \( ax + by ≤ c \)).
- **Equality constraints** (e.g., \( ax + by = c \)).
- **Bounds** (e.g., \( x ≥ 0, y ≤ 10 \)).

#### Example:
- Resource constraints: \( 3x<sub>1</sub> + 2x<sub>2</sub> ≤ 100 \)
- Logical constraints: \( x<sub>1</sub> + x<sub>2</sub> ≤ 1 \) (at most one factory can open).

---

## Contributing

We value your contributions! If you have expertise in mixed-integer optimization, here’s how you can help improve this wiki:

- **Add detailed explanations** on key concepts like decision variables, constraints, or algorithms.
- **Share real-world applications** or case studies.
- **Fix inaccuracies** or propose alternative approaches.

To contribute:
1. Fork the repository.
2. Make your changes.
3. Submit a pull request.

Together, let's build a reliable and practical resource for mixed-integer optimization!
