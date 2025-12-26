# 🔄 Smart Retry Strategy

The system implements a mode-specific relaxation logic defined in `HybridOptimizer.relaxParams()`. When the initial optimization fails or produces a price exceeding 110% of the target, the system enters a retry loop (Max 3 attempts).

## Relaxation Logic by Mode

### 1. Price Optimized (Mass Market)
*Goal: Force a solution by sacrificing Flavor quality.*
* **Retry 1:** Relax Flavor Tolerance (+1.0 point).
* **Retry 2:** Relax Price Tolerance (+5%).
* **Retry 3:** Reduce Flavor Penalty Weight by 20% (Prioritize cost over taste matching).

### 2. Quality Optimized (Specialty Market)
*Goal: Maintain quality by sacrificing Budget and Inventory rules.*
* **Retry 1:** Relax Price Tolerance (+10%).
* **Retry 2:** Relax Flavor Tolerance slightly (+0.2 point).
* **Retry 3:** **Deep Relaxation**:
    * Price Tolerance +20%.
    * Expiry Penalty reduced by 50% (Allow using fresher beans if needed).
    * *Evidence:* In the demo, Specialty mode succeeded at **Retry 3** with a price of 176,400 VND (within the +20% buffer of 150,000 VND).

### 3. Balanced Mode
*Goal: Expand the search space evenly.*
* **Retry 1:** Relax Flavor (+0.5).
* **Retry 2:** Relax Price (+5%).
* **Retry 3:** Relax both significantly.

## Retry Trace Example
The system returns a `relaxationTrace` string for debugging:
> "Start: Standard Constraints. Retry #1: Relax Price Tol (+10%). Retry #2: Relax Flavor Tol (+0.2). Retry #3: Relax Price & Expiry."