# 📞 Telephone Directory Management Software (C++)

A simple yet powerful **telephone directory system** built in **C++**. Manage contacts with ease through a **menu-driven interface** and **account-based login system**.

> ⚠️ **Note**: Do **not delete** the application’s data files. The program will **not recreate** them if missing.

---

## ✨ Features

✅ Account system: **Sign Up** / **Login**
✅ Role-based access control:

* 👤 **User** → Search & view contacts
* 🛠️ **Admin** → Add, edit, delete, view all contacts
  ✅ File-based storage for contacts & accounts
  ✅ Easy navigation with **menu-driven CLI**
  ✅ Contacts stored as **Name ↔ Phone Number**

---

## 🔑 Admin Credentials

```
Username: admin
Password: root
```

> Admin accounts are **hardcoded** and cannot be created by users.

---

## 🖥️ Screenshots

### 📋 Main Menu

<img width="882" height="586" alt="Screenshot 2025-08-24 175650" src="https://github.com/user-attachments/assets/313a7c5e-2fc0-4a56-be11-18160b3262b0" />


### ➕ Adding a New Contact

<img width="1044" height="676" alt="Screenshot 2025-08-24 175426" src="https://github.com/user-attachments/assets/d45ababf-c051-4543-84dc-5b8fcfd3effd" />

---

## ⚙️ Getting Started

### 📌 Prerequisites

* C++17 or newer
* A terminal/command prompt

### 🚀 Build & Run

```bash
# Compile (Linux/macOS)
g++ -std=c++17 -O2 -o telephone_directory main.cpp

# Run
./telephone_directory
```

```bat
:: Compile (Windows MSVC)
cl /std:c++17 /O2 /EHsc /Fe:telephone_directory.exe main.cpp

:: Run
telephone_directory.exe
```

---

## 📂 Project Structure (example)

```
telephone-directory/
├─ src/
│  ├─ main.cpp              # main logic
│  ├─ auth.cpp / auth.h     # login/signup system
│  ├─ directory.cpp / .h    # CRUD operations
│  └─ utils.cpp / .h        # helper functions
├─ data/
│  ├─ users.db              # user accounts
│  └─ contacts.db           # contacts
├─ README.md
└─ telephone_directory(.exe)
```

---

## 🎮 Usage Flow

```
Welcome to Telephone Directory
1) Login
2) Sign Up
3) Exit
> 1

Enter username: admin
Enter password: ******

--- Admin Menu ---
1) Add Contact
2) Modify Contact
3) Delete Contact
4) View All Contacts
5) Search Contact
6) Logout
```

---

## 🔒 Security Notes

* User passwords should ideally be stored **hashed**, not plain text.
* Hardcoded admin credentials are for **demo purposes only**.
* Input validation & error handling are encouraged.

---

## 🚀 Future Enhancements

* 🔄 Import/Export contacts (CSV/JSON)
* 🔍 Advanced search (partial matches, regex)
* 🔑 Stronger password management
* 🖼️ GUI frontend version

---

## 📜 License

Add your preferred license (MIT, GPL, etc.)

---

## 🙌 Acknowledgements

This project is created for **learning & practice**. 🎉
