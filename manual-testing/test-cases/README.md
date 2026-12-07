# Manual Testing — Test Cases

This folder contains manual test cases based on real ERP and business logic scenarios, documented with industry-standard QA methodologies (Equivalence Partitioning, Boundary Value Analysis, and Positive/Negative Validation).

---

## Test Cases Index

| ID | Test Case | Technique / Focus | Result |
| :---: | :--- | :--- | :---: |
| **TC-001** | [Show Obsolete Products](./tc-001-show-obsolete-products.md) | UI State & Filtering | Pass |
| **TC-002** | [Stock Consumption Integer Validation](./tc-002-stock-consumption-integer-validation.md) | Boundary & Data Type Validation | **Fail (Bug Found)** |
| **TC-003** | [Discount Rate Input Validation](./tc-003-discount-rate-equivalence-partitioning.md) | Equivalence Partitioning & BVA | Ready |
| **TC-004** | [Excel Export with Active Filters and Pagination](./tc-004-excel-export-pagination.md) | Filtering & Pagination | Fail (Issue Observed) |
