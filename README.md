# student-management-system
Intelligent File System – A web-based project for managing student information, academic records, and institutional data efficiently.
# INTELLIGENT FILE SYSTEM AND DIRECTORY MANAGEMENT

## 1. Project Overview

The Intelligent File System and Directory Management is a menu-driven application developed using the C programming language as part of the Advanced Data Structures course.

The project simulates a computer file management system that helps users create, manage, search, delete, restore, and organize files and directories efficiently.

It uses advanced data structures such as N-ary Trees, Hash Tables, Tries, Stacks, Queues, and Doubly Linked Lists to improve file management and searching operations.

The system also provides automatic file categorization, duplicate detection, recently opened files, and storage reports.

## 2. Features

- Create files and directories.
- Navigate between directories.
- Display directory structure using a tree.
- Search files using exact-name search.
- Search files using prefix-based autocomplete.
- Detect duplicate file names.
- Delete files and directories.
- Restore deleted files using the Recycle Bin.
- Maintain recently opened files.
- Automatically categorize files based on extensions.
- Automatically organize files into category folders.
- Generate storage reports.
- Save and reload directory information.

## 3. Services

The project provides the following services:

- **File Management:** Create, open, list, and delete files.
- **Directory Management:** Create folders and navigate through directories.
- **Search Service:** Find files using Hash Tables and Tries.
- **Recycle Bin Service:** Restore recently deleted files and directories.
- **Auto-Organization Service:** Organize files into Documents, Images, Code, Media, Archives, and Others.
- **Storage Analysis:** Display directory statistics and storage information.
- **Recent Files Service:** Maintain the five most recently opened files.
- **Data Persistence:** Save and reload directory information using file handling.

## 4. Data Structures and Concepts

The project uses the following advanced data structures:

1. **N-ary Tree:** Represents the hierarchical directory structure.
2. **Hash Table:** Provides efficient exact-name searching and duplicate detection.
3. **Trie:** Supports prefix-based searching and autocomplete.
4. **Stack:** Implements the Recycle Bin and directory navigation history.
5. **Queue:** Performs level-order traversal and generates storage reports.
6. **Doubly Linked List:** Maintains recently opened files using the LRU (Least Recently Used) principle.

Other concepts include:
- Structures and pointers.
- Dynamic memory allocation.
- Recursion.
- File handling.
- Searching and traversal algorithms.

## 5. Requirements

### Hardware Requirements
- Computer or laptop.
- Minimum 4 GB RAM.
- Basic storage space.

### Software Requirements
- Operating System: Windows / Linux.
- Programming Language: C.
- Compiler: GCC.
- Code Editor: VS Code / Code::Blocks / Dev-C++.
- Terminal or Command Prompt.

## 6. Compile and Run

Follow these steps to compile and execute the project.

### Step 1: Install GCC
Install a C compiler such as GCC.

### Step 2: Open the project folder
Open the folder containing the C source code.

### Step 3: Compile the program

Run the following command:

```bash
gcc intelligent_file_system.c -o ifs
```

### Step 4: Execute the program

On Windows:

```bash
ifs.exe
```

On Linux:

```bash
./ifs
```

The main menu will appear in the terminal.

**Note:** Keep `fs_data.txt` in the program's working directory when using saved project data.

## 7. Menu

The application provides the following menu options:

| Option | Operation |
|---|---|
| 1 | Create Directory |
| 2 | Create File |
| 3 | Change Directory |
| 4 | Go Back |
| 5 | List Directory |
| 6 | Display Tree |
| 7 | Search (Exact) |
| 8 | Search (Prefix) |
| 9 | Open File |
| 10 | Recent Files |
| 11 | Delete to Bin |
| 12 | Restore Last Deleted |
| 13 | View Recycle Bin |
| 14 | Auto-Organize Directory |
| 15 | Storage Report |
| 16 | Save and Exit |

## 8. Queue Working Principle

A Queue follows the FIFO (First In, First Out) principle.

In this project, the queue is used for level-order traversal of the directory tree.

### Working Process

1. Insert the root directory into the queue.
2. Remove the front element from the queue.
3. Display the current directory or file.
4. Insert its child nodes into the queue.
5. Continue until the queue becomes empty.
6. Calculate the total number of files, directories, and storage size.

This process helps generate a level-wise storage report efficiently using Breadth-First Search (BFS).

## 9. Project Team

**Project Title:** Intelligent File System and Directory Management

**Course:** Advanced Data Structures

**Institution:** Geethanjali College of Engineering and Technology

**Academic Year:** 2026–2027

### Team Members

1. Sai Shashank – 25R11A6256
2. K. Sri Abhishek – 25R11A6227
3. C. Shiva Rama Krishna – 25R11A6208

**Project Guide:** Ms. D. Subhashini  
Sr. Assistant Professor, Cyber Security

## 10. Future Scope

The project can be enhanced with the following improvements:

1. **Content-Based Duplicate Detection:** Use SHA-256 hashing to identify duplicate files based on their contents.
2. **Real File System Integration:** Connect the application to actual computer directories using system-level file operations.
3. **Graphical User Interface:** Develop a user-friendly graphical interface instead of a console-based menu.
4. **Security Features:** Introduce user authentication, access permissions, and folder encryption.
5. **Advanced Search:** Add more search filters and improved file indexing.
6. **Cloud Integration:** Extend the system to support cloud-based file management.

## Conclusion

The Intelligent File System and Directory Management project demonstrates the practical implementation of advanced data structures in C.

By combining trees, hash tables, tries, stacks, queues, and linked lists, the application provides an organized and efficient approach to managing file and directory information.

The project improves understanding of data structures, algorithms, memory management, pointers, recursion, and file handling.

---

**Technologies Used:** C Programming | Advanced Data Structures | GCC | File Handling

**Project Type:** Academic Project-Based Learning (PBL)
