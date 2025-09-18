# My Interactive Library Catalog

A simple command-line app written in Dart that lets you manage a personal library of books.  
You can add, remove, and list books with ease, while preventing duplicates and enforcing a maximum book limit.

## Features
- **Add Books** – Title, author, and year.
- **Prevent Duplicates** – Same book cannot be added twice.
- **Remove Books** – Delete by title.
- **List Books** – Displays the entire catalog.
- **Configurable Limit** – Maximum number of books set via `LibraryConfig`.

## Example Run
```bash
Welcome to My Interactive Library Catalog

Choose an option:
1. Add a book
2. Remove a book
3. List all books
4. Exit
Enter choice: 1
Enter book title: Clean Code
Enter author: Robert C. Martin
Enter year: 2008
✅ Added: "Clean Code" by Robert C. Martin (2008)
