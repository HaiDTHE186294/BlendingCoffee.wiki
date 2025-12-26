# Welcome to Smart Coffee ERP Wiki ☕

This Wiki provides detailed technical documentation for **CoffeeBlend.AI** - An Intelligent Coffee Blending Optimization System.

## Documentation Table of Contents

### 1. For Evaluation Board & Instructors
* **[Mathematical Model (MILP)](Mathematical-Model):** Detailed explanation of the Objective Function $Z$, Decision Variables, and the System of Constraints.
* **[Business Logic](Business-Logic):** How the system handles FEFO (First Expired, First Out) inventory management and Sensory Masking Effects.

### 2. For Developers
* **[System Architecture](System-Architecture):** Data flow diagrams from Spring Boot down to the SCIP Solver.
* **[OR-Tools Setup](OR-Tools-Setup):** Instructions for loading Native C++ libraries on Windows/Linux.

---
> **Note:** This project utilizes a **Hybrid Optimization** algorithm, combining Mixed-Integer Linear Programming (MILP) with Heuristic Search to ensure response times of < 500ms.