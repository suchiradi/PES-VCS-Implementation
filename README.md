# PES-VCS (Version Control System in C)

PES-VCS is a simplified version control system implemented in C that replicates core concepts of Git such as object storage, trees, commits, and staging. The project demonstrates how version control systems work internally using POSIX file operations.

---

## Overview

This project was developed to understand the internal design of Git by building a minimal version control system from scratch. It implements content-addressable storage, directory trees, a staging area, and commit history tracking.

The system uses SHA-256 hashing and stores data in a structured format similar to Git.

---

## Features

- Initialize a repository
- Add files to staging
- Track file status
- Create commits
- View commit history
- Content deduplication using hashing
- Atomic file operations to ensure data integrity
- Tree-based directory structure representation

---

## Core Concepts

### Object Storage

All data is stored as objects (blobs, trees, commits). Each object consists of a header and content, hashed using SHA-256. Objects are stored in a sharded directory structure:

.pes/objects/XX/YY...

This ensures efficient storage and avoids duplication of identical content.

---

### Tree Objects

Tree objects represent directories. Each tree contains entries of the form:

mode name\0hash

Trees are built recursively from the staging area and are sorted to ensure deterministic structure regardless of insertion order.

---

### Index (Staging Area)

The index stores information about files staged for commit. It is located at:

.pes/index

Each entry contains file metadata such as mode, hash, timestamp, size, and path.

Main functions:
- index_load
- index_save
- index_add

The index is written atomically using temporary files to prevent corruption.

---

### Commits and History

A commit represents a snapshot of the project. It contains:

- Root tree hash
- Parent commit (if any)
- Author information
- Timestamp
- Commit message

Branch references are stored in:

.pes/refs/heads/

The HEAD file points to the current branch. Commit history can be viewed using the log functionality.

---

## Project Structure

```
.
├── object.c
├── tree.c
├── index.c
├── commit.c
├── .pes/
│   ├── objects/
│   ├── refs/
│   ├── HEAD
│   └── index
```

---

## Example Workflow

```bash
$ ./pes init
Initialized empty PES repository in .pes/

$ echo "hello" > file1.txt
$ echo "world" > file2.txt

$ ./pes add file1.txt file2.txt

$ ./pes status
Staged changes:
  file1.txt
  file2.txt

$ ./pes commit -m "Initial commit"

$ ./pes log
```

---

## Advanced Concepts

### Checkout (Conceptual)

- Updates HEAD to a new branch
- Loads the corresponding commit
- Reconstructs the working directory from the tree

---

### Dirty Working Directory Detection

Detects changes by comparing:
- File timestamps
- File sizes

Identifies:
- Modified files
- Deleted files
- Untracked files

---

### Detached HEAD

Occurs when HEAD points directly to a commit instead of a branch. New commits can be created, but they may become unreachable if not referenced.

---

### Garbage Collection

Uses a mark-and-sweep approach:
- Mark reachable objects from branches
- Delete unreferenced objects

This helps in cleaning unused data and managing storage efficiently.

---

## Limitations

- Code execution not demonstrated (outputs are simulated)
- Checkout functionality is conceptual
- No support for branching and merging
- Minimal error handling

---

## Learning Outcomes

- Understanding Git internals
- Content-addressable storage
- POSIX file system operations
- Atomic file writing
- Tree traversal and recursion

This project provides a strong foundation for understanding real-world version control systems.

---

## Author

Suchir Reddy Adi  
PES2UG24AM163  
PES University  

---

## Future Improvements

- Implement checkout functionality
- Add branching and merging support
- Improve command-line interface
- Add diff functionality
- Implement compression and pack files