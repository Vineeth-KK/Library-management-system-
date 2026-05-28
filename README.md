🔍 About the ProjectThe Library Management System is a terminal-based application that automates and streamlines the day-to-day operations of a library. It helps librarians and members efficiently manage book cataloging, borrowing, returning, reservations, fine calculation, and report generation.All core data structures and algorithms are implemented from scratch — no external libraries used — making this project a strong demonstration of computer science fundamentals.✨ FeaturesFeatureDescription📖 Book CatalogAdd, update, remove, and search books👤 Member ManagementRegister members and manage their profiles🔄 Borrow & ReturnIssue and return books with due-date tracking🔁 Book RenewalRenew active loans if no waitlist exists📋 ReservationsAutomatic FIFO waitlist for unavailable books💰 Fine CalculationAuto-calculate overdue fines at ₹5/day📊 ReportsInventory, member stats, overdue list, popular books💾 Data PersistenceAll data saved to JSON — nothing lost on exit📁 Project Structurelibrary_management_system/
│
├── main.py                   ← Entry point — run this to start
│
├── src/
│   ├── __init__.py
│   ├── models.py             ← Book, Member, Transaction classes
│   ├── data_structures.py    ← LinkedList, HashTable, BST, Trie, Queue
│   ├── algorithms.py         ← MergeSort, QuickSort, BinarySearch, LinearSearch
│   └── library.py            ← Core library engine (all operations)
│
├── tests/
│   ├── __init__.py
│   └── test_library.py       ← 46 unit tests (all passing ✅)
│
├── data/
│   └── library.json          ← Auto-generated data file (created on first run)
│
├── docs/
│   └── design.md             ← Architecture and design decisions
│
├── requirements.txt          ← No external dependencies needed
└── README.md                 ← You are here🏗️ Data Structures UsedAll data structures are implemented from scratch in src/data_structures.pyData StructureUsed ForTime ComplexityLinked ListOrdered book catalogO(1) append, O(n) searchHash TableFast ISBN and member ID lookupO(1) averageBinary Search TreeSorted title index + prefix searchO(log n)TrieAuthor name autocompleteO(m) where m = prefix lengthQueue (FIFO)Book reservation waitlistO(1) enqueue/dequeue⚙️ Algorithms UsedAll algorithms are implemented from scratch in src/algorithms.pyAlgorithmUsed ForTime ComplexityMerge SortSorting books by title or authorO(n log n) stableQuick SortSorting by year, copies, borrow countO(n log n) averageBinary SearchFast lookup in sorted arraysO(log n)Linear SearchPartial-match search in unsorted dataO(n)🚀 Getting StartedPrerequisites
Python 3.8 or above
No external packages required
Check your Python version
bashpython3 --versionStep 1 — Extract the ZIP
bashunzip library_management_system.zipStep 2 — Navigate to the project folder
bashcd library_management_systemStep 3 — Run the program
bashpython3 main.py
Note for Windows users: Use python main.py if python3 is not recognized.
🖥️ How to UseWhen you run the program, you will see the main menu:══════════════════════════════════════════════════════════════
              📚  LIBRARY MANAGEMENT SYSTEM  📚
══════════════════════════════════════════════════════════════
  1. Book Management
  2. Member Management
  3. Circulation (Borrow / Return)
  4. Reports & Statistics
  0. Exit
══════════════════════════════════════════════════════════════📖 Book Management

View all books in the catalog
Add a new book (ISBN, title, author, genre, year, copies)
Remove a book from the catalog
Update book details
Search by ISBN, title, author, or genre
Sort by title, author, year, or availability
👤 Member Management

View all registered members
Register a new member
Remove a member
Update member details
Search members by name, email, or ID
Pay outstanding fines
🔄 Circulation

Borrow a book — enter Member ID and ISBN
Return a book — fines auto-calculated if overdue
Renew a loan — extends due date by 14 days
View all active loans for a member
📊 Reports

Inventory Report — total titles, copies, availability by genre
Member Report — total members, active borrowers, total fines
Overdue Report — list of all overdue books with fine amounts
Popular Books — most borrowed books ranked by borrow count
Transaction Log — full history of all borrow/return/renew actions
✅ Running TestsUsing Python's built-in unittest
bashpython3 tests/test_library.pyUsing pytest (optional)
bashpip install pytest
pytest tests/ -vExpected output
test_add_book ... ok
test_borrow_and_return ... ok
test_fine_calculation ... ok
...
----------------------------------------------------------------------
Ran 46 tests in 0.036s

OK🗃️ CRUD OperationsBooks
OperationActionCreateAdd a new book with ISBN, title, author, genre, year, copiesReadView all books or search by ISBN / title / author / genreUpdateEdit title, author, genre, year, or total copiesDeleteRemove a book (only if no copies are currently borrowed)Members
OperationActionCreateRegister with ID, name, email, phone, membership typeReadView all members or search by name / email / IDUpdateEdit contact details or membership typeDeleteRemove member (only if no active loans)
