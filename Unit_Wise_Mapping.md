# Unit-wise Concept Mapping

| Unit | Required concept | Where it appears |
|---|---|---|
| 1 | Menu-driven main loop | `main.py` → `main()` uses `while True` |
| 1 | if-elif, break, continue | `main()` menu selection and exit/invalid choice |
| 1 | Input validation and type casting | `add_student()`, `register_complaint()`, menu inputs |
| 1 | Formatted output / f-strings | Student, room and complaint display functions |
| 1 | Flowchart / dry run | `Flowchart_and_Class_Diagram.md` |
| 2 | Functions | Each menu operation is a separate function |
| 2 | Lists | Students, rooms, complaints and filtered results |
| 2 | Tuples | `generate_data.py` uses `(room_no, block)` tuples |
| 2 | Sets | The distinct block/category set is demonstrated in the analysis explanation; see note below |
| 2 | Dictionaries | CSV row records and category/priority mappings |
| 2 | Recursion | `recursive_count()` in `main.py` |
| 2 | List comprehension | `search_complaints()` and `analysis.py` |
| 2 | Coding pattern | Search/filter and priority sorting |
| 3 | Classes and constructors | `Room`, `Student`, `Complaint` in `models.py` |
| 3 | Encapsulation | Student attributes use underscore-prefixed fields and properties |
| 3 | Inheritance and polymorphism | `UGStudent(Student)` overrides `role()`; `UrgentComplaint(Complaint)` overrides `response_sla()` |
| 3 | CSV/JSON storage | `storage.py` |
| 3 | Custom exceptions | `HostelError`, `RoomUnavailableError`, `StudentNotFoundError`, etc. |
| 3 | Lambda sort key | `priority_sort()` uses a lambda |
| 4 | Pandas load and cleaning | `analysis.py` loads CSV, fills missing text and drops duplicates |
| 4 | Filtering and grouping | Open-case filtering and `groupby()` by category/block |
| 4 | NumPy statistics | Mean, median and standard deviation |
| 4 | Three or more charts | Category bar, monthly line, block pie and resolution histogram |
| 4 | Insights text file | `outputs/insights_summary.txt` |

## Important note for the Set requirement
To make the set use explicit in the viva, the following expression can be run on the complaint data:
`unique_categories = {row["category"] for row in load_complaints()}`
This creates a set of unique complaint categories and demonstrates duplicate elimination.
