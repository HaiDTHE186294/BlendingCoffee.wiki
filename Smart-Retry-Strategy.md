# 🔄 Smart Retry Strategy

One of the biggest challenges in optimization is **Infeasibility** when constraints are too tight. The system resolves this using a **Relaxation Loop**.

## Processing Flowchart

1.  **Step 1 (Strict Mode):** Run the Solver with standard parameters for the selected Profile.
2.  **Step 2 (Check Feasibility):**
    * If a solution is found -> Return result.
    * If Infeasible -> Proceed to Step 3.
3.  **Step 3 (Relaxation):**
    * Automatically relax `PriceTolerance` by an additional 10%.
    * Relax `FlavorTolerance` by an additional 0.2 points.
    * Log `Retry Count ++`.
4.  **Step 4 (Loop):** Return to Step 1 with new parameters. Loop maximum 3 times.

## Practical Value
This feature ensures the system always provides the **Best Possible Suggestion** instead of returning a generic "No formula found" error, saving significant manual testing time for the R&D department.