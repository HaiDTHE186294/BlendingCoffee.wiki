# 🧠 Business Logic & Optimization Strategy

The system solves not just a mathematical problem, but a business problem through the following mechanisms:

## 1. FEFO (First Expired, First Out) via Shadow Cost
Instead of a rigid rule ("Must pick the oldest batch"), the system uses **Shadow Cost** to soften the decision-making process.

* **Formula:** $ShadowCost = DaysToExpiry \times PenaltyPerDay$
* **Mechanism:**
    * Batch A (300 days remaining): Incurs a virtual penalty of +30,000 VND.
    * Batch B (10 days remaining): Incurs a virtual penalty of only +1,000 VND.
    * **Result:** The Solver perceives Batch B as "cheaper" than Batch A, thus prioritizing Batch B to clear inventory, unless Batch A offers irreplaceable sensory quality.

## 2. Market Profiles
The system defines three distinct business strategies:

| Strategy | Characteristics | Technical Parameters |
| :--- | :--- | :--- |
| **Mass Market** | Price priority, flavor deviation accepted. | `FlavorTol`: High (±1.5)<br>`PriceTol`: Low |
| **Balanced** | Optimal trade-off point. | `FlavorTol`: Medium (±0.5)<br>`ExpiryPenalty`: High (Clear Stock) |
| **Specialty** | Quality is king, price is secondary. | `FlavorTol`: Very Low (±0.2)<br>`Retry`: On |

## 3. Masking Effect
Based on Sensory Science, Bitterness often masks other flavors.
* The system assigns **Weight Bitter = 3.0**, while **Weight Sweet = 1.0**.
* **Implication:** The algorithm strives to reduce Bitterness error 3x more aggressively than Sweetness error, ensuring the coffee is palatable.