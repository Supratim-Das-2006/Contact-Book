# Telephone Directory Management Software (C++)

Account‑based CLI app to view, add, modify, and delete contacts in a telephone directory. Users can sign up and sign in. Admins can manage the directory with pre‑coded credentials.

> ⚠️ **Important**: Do **not** delete the application data/config files. The program will not recreate them automatically.

---

## Features
- Account system: **Sign Up** and **Login**
- Role‑based access:
  - **User**: view/search contacts
  - **Admin**: add, modify, delete contacts
- Contacts stored as **Name ↔ Phone Number** pairs
- Simple, menu‑driven interface

---

## Admin Credentials
- **Username:** `admin`
- **Password:** `root`

> Admin accounts are hard‑coded. You cannot add new admin accounts from within the app.

---

## Getting Started

### Prerequisites
- C++17 compatible compiler (e.g., **g++ 9+**, **Clang 10+**, **MSVC 2019+**)
- A terminal/command prompt

### Build (quick compile)
If your project is a single source file (e.g., `main.cpp`):
```bash
# Linux / macOS
g++ -std=cpp17 -O2 -o telephone_directory main.cpp

# Windows (MinGW)
g++ -std=gnu++17 -O2 -o telephone_directory.exe main.cpp
```
If there are multiple `.cpp` files:
```bash
# Linux / macOS (compile all .cpp files in src/)
g++ -std=cpp17 -O2 src/*.cpp -o telephone_directory

# Windows (PowerShell)
g++ -std=gnu++17 -O2 (Get-ChildItem src/*.cpp) -o telephone_directory.exe
```

> Optionally, add `-Wall -Wextra -pedantic` during development to see more warnings.

### Run
```bash
# Linux / macOS
./telephone_directory

# Windows
telephone_directory.exe
```

---

## Usage
1. Launch the app.
2. Choose **Login** or **Sign Up** from the main menu.
3. After login:
   - **Users** can: search and view contacts.
   - **Admins** can: add, edit, delete contacts, and view the full directory.
4. Follow on‑screen prompts to navigate; each action returns to the main menu.

---

## Data & Files
- The application expects its data/config files to be present alongside the executable (or in the project’s data folder), depending on how your code is organized.
- **Do not delete** these files; they are **not auto‑recreated** by the program.

> If you want the app to recreate missing files, consider adding an initialization step in `main()` that checks for file existence and creates empty files when absent.

---

## Typical Directory Layout (example)
```
telephone-directory/
├─ src/
│  ├─ main.cpp
│  ├─ auth.cpp / auth.h         # login/signup logic
│  ├─ directory.cpp / directory.h# CRUD for contacts
│  └─ utils.cpp / utils.h
├─ include/                      # headers (if separated)
├─ data/
│  ├─ users.db                   # user accounts (text/binary as implemented)
│  └─ contacts.db                # directory storage
├─ README.md
└─ telephone_directory(.exe)
```
*The actual file names and structure may differ based on your implementation.*

---

## Sample Menu Flow
```
Welcome to Telephone Directory
1) Login
2) Sign Up
3) Exit
> 1

Enter username: admin
Enter password: ******

Admin Menu:
1) Add Contact
2) Modify Contact
3) Delete Contact
4) View All Contacts
5) Search Contact
6) Logout
```

---

## Build Notes
- For Windows + MSVC (Developer Command Prompt):
  ```bat
  cl /std:c++17 /O2 /EHsc /Fe:telephone_directory src\*.cpp
  ```
- If you use file‑based persistence, prefer robust parsing and handle duplicate names or numbers.
- Consider case‑insensitive name matching for search.

---

## Security Notes
- Store passwords **securely** if possible (e.g., hashed). Hard‑coded admin credentials are intended for demo/learning purposes only.
- Validate all input and handle file I/O errors gracefully.

---

## Roadmap / Ideas
- Export/import contacts (CSV/JSON)
- Pagination and sorting
- Better search (partial matches, regex)
- Password hashing and account lockout on repeated failures
- Optional GUI frontend

---

## License
Add your preferred license (e.g., MIT) here.

---

## Acknowledgements
Thanks for checking out this C++ learning project! 🎉

"# Contact-Book" 
