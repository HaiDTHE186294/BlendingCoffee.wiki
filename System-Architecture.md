# 🏗️ System Architecture

## Tech Stack
* **Language:** Java 17
* **Framework:** Spring Boot 3.2
* **Solver:** Google OR-Tools (SCIP Backend)
* **Build Tool:** Gradle

## Data Flow

1.  **Client (JS):** Sends JSON containing `Inventory` and `Target` to the API.
2.  **Controller:** Validates data, selects `OptimizerParams` based on Mode.
3.  **Service (HybridOptimizer):**
    * **Pre-processing:** Filters out batches with Stock < 0.1kg.
    * **Modeling:** Initializes variables $x, y$ and MPConstraints.
    * **Solving:** Calls `solver.solve()`.
4.  **Native Layer:** Java invokes the C++ SCIP library via JNI.
5.  **Response:** Returns `BlendingResult` containing Composition and Score.

## Class Diagram (Summary)

* `BlendingController`: Entry point.
* `HybridOptimizer` (implements `BlendingOptimizer`): Core engine.
* `CoffeeBatch`: DTO representing a coffee batch.
* `OptimizerParams`: DTO containing algorithm configurations (Weights, Penalties).