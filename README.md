# Sorting Algorithms

This project implements various sorting algorithms in C, including both array-based and linked list-based sorting methods.

## Overview

Sorting algorithms are fundamental to computer science and are used to arrange elements in a specific order. This project explores different sorting techniques, their time complexities, and trade-offs.

## Algorithms Implemented

### 0. Bubble Sort
- **Files**: `0-bubble_sort.c`, `0-O`
- **Complexity**: O(n) best, O(n²) average, O(n²) worst
- **Description**: Repeatedly steps through the list, compares adjacent elements and swaps them if they are in wrong order

### 1. Insertion Sort (Doubly Linked List)
- **Files**: `1-insertion_sort_list.c`, `1-O`
- **Complexity**: O(n) best, O(n²) average, O(n²) worst
- **Description**: Builds the final sorted list one item at a time by inserting elements into their correct position

### 2. Selection Sort
- **Files**: `2-selection_sort.c`, `2-O`
- **Complexity**: O(n²) best, O(n²) average, O(n²) worst
- **Description**: Divides the list into sorted and unsorted regions, repeatedly selecting the smallest element from unsorted region

### 3. Quick Sort (Lomuto Partition)
- **Files**: `3-quick_sort.c`, `3-O`
- **Complexity**: O(n log n) best, O(n log n) average, O(n²) worst
- **Description**: Divide-and-conquer algorithm that picks a pivot and partitions the array around it

## Helper Files

- `sort.h`: Header file with function prototypes and struct definitions
- `print_array.c`: Helper function to print arrays
- `print_list.c`: Helper function to print doubly linked lists

## Big O Notation Files

Each sorting algorithm has a corresponding `-O` file that contains three lines representing:
1. Best case time complexity
2. Average case time complexity
3. Worst case time complexity

## Compilation

All files are compiled on Ubuntu 20.04 LTS using:
```
gcc -Wall -Werror -Wextra -pedantic -std=gnu89
```

## Usage

Include `sort.h` in your C files and compile with the appropriate sorting algorithm implementation and helper functions.

Example:
```bash
gcc -Wall -Wextra -Werror -pedantic 0-bubble_sort.c print_array.c -o bubble
```