# Homework 4: OOP in TypeScript – Library Management System
## Define Core Models
1. Create an abstract class LibraryItem with:
```JavaScript
id: number
title: string
isAvailable: boolean = true
Method checkout(): void → sets isAvailable = false.
Method returnItem(): void → sets isAvailable = true.
Abstract method getInfo(): string.
```
2. Create two subclasses:
* Book (adds author: string, pages: number)
* Magazine (adds issueNumber: number)
## Interfaces & Polymorphism
* Create a Library class with:
```JavaScript
items: LibraryItem[]
Method addItem(item: LibraryItem): void
Method listAvailable(): void → logs available items.
Method findByTitle(title: string): LibraryItem | undefined
```
## Main Program
1. In main.ts:
* Import everything.
* Create a Library.
* Add at least 2 books and 1 magazine.
* Checkout a book, list available items, return the book.
* Use getInfo() to display details of each item.

## Submit your source code