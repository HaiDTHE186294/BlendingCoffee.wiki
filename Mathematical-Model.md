# 🧮 Mathematical Model

The core engine of the system is built upon **Mixed-Integer Linear Programming (MILP)**.  
The blending problem is modeled as follows:

## 1. Decision Variables

- **\(x_i\)** *(Continuous)* — Percentage proportion of batch \(i\) in the final formula \((0.0 \le x_i \le 1.0)\).
- **\(y_i\)** *(Binary)* — Binary variable; \(y_i = 1\) if batch \(i\) is selected, otherwise \(y_i = 0\).
- **\(d_k^+, d_k^-\)** *(Continuous)* — Slack variables representing the positive/negative deviation of sensory attribute \(k\) from the target.

## 2. Objective Function

The system **minimizes** the total cost function \(Z\), which comprises **Real Cost**, **Shadow Cost**, and **Sensory Penalty Cost**:

$$
\min Z = \sum_{i=1}^{n} (Price_i + ExpiryCost_i) \cdot x_i + \sum_{k \in K} Weight_k \cdot (d_k^+ + d_k^-)
$$

Where:

- **\(Price_i\)** — Actual cost of the coffee batch.  
- **\(ExpiryCost_i\)** — Inventory penalty cost (FEFO Logic). Newer batches (longer shelf life) incur higher penalties to prioritize older stock.  
- **\(Weight_k\)** — Priority weight for attribute \(k\) (e.g., Bitterness has a higher weight than Sweetness due to masking effects).

> **Technical Implementation Note:**
> To ensure numerical stability for the SCIP solver (avoiding floating-point errors with large currency numbers), all coefficients in the objective function are scaled by a factor of $\alpha = 0.001$.
> $$Z_{solver} = Z_{actual} \times 0.001$$

## 3. System of Constraints

### a. Composition & Inventory Constraints

The total proportion must equal 100%, and usage must not exceed available stock:

$$
\sum_i x_i = 1.0
$$

$$
x_i \le \frac{Stock_i}{TotalOutput}
$$

### b. Logic Constraints (Big-M Formulation)

Link the selection variable (\(y_i\)) with the proportion variable (\(x_i\)):
If selected, the batch must meet the **Minimum Ratio** \((MinRatio)\):

$$
MinRatio \cdot y_i \le x_i \le y_i
$$

### c. Sensory Constraints (Hybrid Hard/Soft)

Uses **Goal Programming** to handle sensory deviations:

$$
\sum_i (A_{k,i} \cdot x_i) - d_k^+ + d_k^- = Target_k
$$

$$
0 \le d_k^+, d_k^- \le Tolerance_k
$$

> **Key Feature:** `Tolerance_k` is a dynamic parameter.  
> In *Price Optimized* mode, this parameter is relaxed.  
> In *Specialty* mode, it is strictly tightened.
