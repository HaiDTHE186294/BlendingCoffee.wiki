# 🏗️ System Architecture

## Tech Stack
* **Language:** Java 17
* **Framework:** Spring Boot 3.2
* **Solver:** Google OR-Tools (SCIP Backend)
* **Build Tool:** Gradle

## Data Flow & DTOs

1.  **Request (`BlendingRequest.java`):**
    * `batches`: List of `CoffeeBatch` (includes `daysToExpiry`).
    * `target`: `BlendingTarget` (includes `OptimizationMode`, `minRatio`).
    * `params`: `OptimizerParams` (Weights & Tolerances).

2.  **Processing (`HybridOptimizer.java`):**
    * **Pre-filtering:** Batches with `stock > 0.1` are selected.
    * **Auto-Tuning:** If default params are used, the system auto-selects the Profile based on `target.mode`.
    * **Solving:** Executes SCIP Solver with `TimeLimit` defined in params.

3.  **Response (`BlendingResult.java`):**
    * `composition`: Map<String, Double> (The recipe).
    * `retryCount`: Number of retries performed.
    * `relaxationTrace`: Log of constraints relaxed.
    * `similarityScore`: Calculated as $100 - (\frac{TotalDeviation}{TotalTarget} \times 100)$.

## Class Diagram (Summary)

* `BlendingController`: Entry point.
* `HybridOptimizer` (implements `BlendingOptimizer`): Core engine.
* `CoffeeBatch`: DTO representing a coffee batch.
* `OptimizerParams`: DTO containing algorithm configurations (Weights, Penalties).