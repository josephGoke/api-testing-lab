# 📄 API Test Documentation: Students API

## 1. Overview
- **Project:** Students API Testing Practice
- **Objective:** Validate CRUD operations, filtering, sorting, schema integrity, and data-driven test execution against a mock REST API.
- **Tool:** Postman
- **Mock Server:** `json-server` (v0.17.4)
- **Base URL:** `{{base_url}}` → `http://localhost:3000`
- **Data Source:** `students.json`
- **Execution Date:** *[Insert Date]*
- **Tester:** *[Your Name]*

---

## 2. Test Environment & Setup

| Component | Details |
| :--- | :--- |
| **Postman Environment** | `students-api` |
| **Collection** | `Students API` |
| **Data File (CSV)** | `students_data.csv` |
| **Server Command** | `npx json-server@0.17.4 --watch students.json --port 3000` |
| **Authentication** | None (Mock API) |
| **Content-Type** | `application/json` |

---

## 3. Collection Structure

| Folder / Request | Method | Endpoint | Purpose |
| :--- | :--- | :--- | :--- |
| `GetAllStudents` | `GET` | `/students` | Fetch all records, validate schema/types |
| `GetStudent` | `GET` | `/students/1` | Fetch single record |
| `CreateRecord` | `POST` | `/students` | Create record & save `student_id` |
| `UpdateRecord` | `PUT` | `/students/{{student_id}}` | Full replacement |
| `PatchUpdate` | `PATCH` | `/students/{{student_id}}` | Partial update (location only) |
| `DeleteRecord` | `DELETE` | `/students/{{student_id}}` | Delete created record |
| `NameFilter` | `GET` | `/students?name_like=jo` | Case-insensitive partial match |
| `LocationFilter` | `GET` | `/students?location=india` | Exact filter |
| `SortNames` | `GET` | `/students?_sort=name&_order=asc` | Alphabetical sort |
| `DataDriven - CreateStudents` | `POST` | `/students` | CSV-driven batch creation |

---

## 4. Test Summary & Results

### 4.1 Core Collection Run (Sequential)

| Metric | Result |
| :--- | :--- |
| **Iterations** | 1 |
| **Total Requests** | 10 |
| **Total Tests Executed** | 26 |
| **Passed** | 26 (100%) |
| **Failed** | 0 |
| **Errors** | 0 |
| **Avg. Response Time** | 25 ms |
| **Total Duration** | 2s 102ms |

#### Breakdown by Request

| Request | Tests Passed | Tests Failed |
| :--- | :---: | :---: |
| `GetAllStudents` | 5 | 0 |
| `GetStudent` | 3 | 0 |
| `CreateRecord` | 3 | 0 |
| `UpdateRecord` | 2 | 0 |
| `PatchUpdate` | 2 | 0 |
| `DeleteRecord` | 2 | 0 |
| `NameFilter` | 2 | 0 |
| `LocationFilter` | 2 | 0 |
| `SortNames` | 2 | 0 |
| `New Request` / additional | 3 | 0 |

### 4.2 Data-Driven Run (CSV)

| Metric | Result |
| :--- | :--- |
| **Data File** | `students_data.csv` |
| **Iterations** | 5 |
| **Total Tests** | 15 |
| **Passed** | 15 |
| **Failed** | 0 |

---

## 5. Validation Coverage

| Category | What Was Verified |
| :--- | :--- |
| **Status Codes** | `200 OK`, `201 Created`, `404 Not Found` |
| **Headers** | `Content-Type: application/json` |
| **Performance** | Response time `< 500ms` (actual `~25ms` avg) |
| **Schema** | Keys: `id`, `name`, `location`, `phone`, `courses` |
| **Data Types** | `id` → number, `name`/`location`/`phone` → string, `courses` → array |
| **CRUD Integrity** | `POST` creates & auto-generates ID; `PUT` replaces; `PATCH` updates only target field; `DELETE` removes record |
| **Query Params** | `name_like`, `location`, `_sort`, `_order`, `_page`, `_limit` |
| **Chaining** | `student_id` saved from `POST` response and reused in `PUT`/`PATCH`/`DELETE` |
| **Negative Tests** | Non-existent ID → `404`; malformed JSON → `400`; missing/empty course cells handled |

---

## 6. Known Limitations & Observations

- **No Schema Enforcement:** `json-server` accepts missing fields, wrong types (e.g., `courses: "Java"` as a string), and duplicate IDs. All schema/type validation must be enforced in Postman test scripts.
- **Validation Gaps:** Phone number format, non-empty names, and email uniqueness are not natively validated by the mock server.
- **Persistence:** Data mutations write directly to `students.json` on disk. Baseline must be restored (delete added records) between runs to keep assertions on initial record count (`length = 5`) stable.

---

## 7. How to Reproduce

1. Start the mock server:
   ```bash
   npx json-server@0.17.4 --watch students.json --port 3000

2. Import the collection and environment (students-api) into Postman.

3. Core run: Select Students API collection → click Run → Run all requests in order.

4. Data-driven run: Select DataDriven - CreateStudents folder → Data → Select File → students_data.csv → Run.

5. Verify all tests pass (26/26 core, 15/15 CSV).