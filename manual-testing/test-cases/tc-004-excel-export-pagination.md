
# TC-004 — Excel Export with Active Filters and Pagination

## 1. Document Control

| Field | Value |
| :--- | :--- |
| **Test Case ID** | TC-004 |
| **Module** | ERP / Data Export |
| **Feature** | Excel Export, Filtering and Pagination |
| **Test Type** | Functional Testing |
| **Test Focus** | Data Completeness and Pagination |
| **Status** | Ready for Review |

---

## 2. Test Objective

Verify that exporting filtered records to Excel includes all records matching the active filter criteria, regardless of how many pages the filtered results occupy.

---

## 3. Preconditions

1. The user is logged into the ERP system with permission to access the relevant list page.
2. The list page contains enough records to display multiple pages.
3. A filter can be applied to the records.
4. The filtered result set contains records across multiple pages.
5. The Excel export function is available.

---

## 4. Test Scenario

Verify that the Excel export operation includes all filtered records across multiple pages, rather than exporting only the records displayed on the first page.

---

## 5. Test Execution Steps

| Step | Action | Expected Result | Actual Result | Status |
| :---: | :--- | :--- | :--- | :---: |
| 01 | Open the relevant ERP list page. | The list page loads successfully. | Not recorded | Not Executed |
| 02 | Apply a filter that returns records across multiple pages. | All matching records are displayed across the available pages. | Not recorded | Not Executed |
| 03 | Check the total number of filtered records. | The total filtered record count is displayed correctly. | Not recorded | Not Executed |
| 04 | Export the filtered results to Excel. | All records matching the active filter are exported. | Only records from the first page were exported. | Fail |
| 05 | Compare the exported records with the complete filtered result set. | The exported file contains all matching records without missing entries. | Records on subsequent pages were missing. | Fail |

---

## 6. Actual Observation

When a filter was applied and the matching results occupied multiple pages, the Excel export operation included only the records displayed on the first page.

Records matching the same filter criteria on subsequent pages were not included in the exported Excel file.

---

## 7. Potential Impact

- Incomplete data exports.
- Missing records in reports and further analysis.
- Inaccurate business decisions based on incomplete exported data.
- Additional manual effort to collect records from multiple pages.

---

## 8. Expected Behavior

If the export function is intended to export the complete filtered result set, it should include all matching records across every page, independently of the current pagination state.

**Note:** The expected behavior should be confirmed against the relevant business requirement.

---

## 9. Additional Testing Considerations

- Verify export behavior when no filter is applied.
- Verify export behavior when the filtered result fits on a single page.
- Verify export behavior when the filtered result spans multiple pages.
- Verify that no matching records are duplicated or omitted.
- Verify that exported data respects the active filter criteria.

---

## 10. Test Result

**Result:** Fail — Issue Observed

**Finding:** The Excel export operation exported only the first page of filtered results instead of the complete filtered result set.
