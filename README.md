# 💻 Data Structures and Algorithms Lab (CS-203F)

<div align="center">

![Language](https://img.shields.io/badge/Language-C-blue?style=for-the-badge&logo=c)
![Course](https://img.shields.io/badge/Course-CS--203F-success?style=for-the-badge)
![Experiments](https://img.shields.io/badge/Experiments-50%20Completed-orange?style=for-the-badge)
![University](https://img.shields.io/badge/Lingaya's%20Vidyapeeth-B.Tech%20CSE-darkred?style=for-the-badge)

*Official Laboratory Record & C Implementations for Data Structures and Algorithms (Semester III)*

[Academic Info](#-academic-details) • [Live Preview](#-preview) • [List of Experiments](#-list-of-experiments) • [Repository Structure](#-repository-structure)

</div>

---

## 🎓 Academic Details

| Attribute | Details |
| :--- | :--- |
| **University** | Lingaya’s Vidyapeeth, Faridabad *(Deemed to be University u/s 3 of UGC Act, 1956)* |
| **Department** | Department of Computer Science and Engineering |
| **Course Name & Code** | Data Structures and Algorithms Lab (`CS-203F`) |
| **Program & Semester** | B.Tech CSE — Semester III |
| **Academic Session** | August – December (2026–27) |
| **Submitted By** | **Kanish Kushwaha** (Roll No: `25CS118`) |
| **Submitted To** | **Mrs. Stuti Tandon Mahendra** *(Associate Professor)* |

---

## 📸 Preview

Here is a preview of the lab file document and sample console outputs from the C programs included in this repository:

```text
=================================================================
  LINGAYA'S VIDYAPEETH | DSA LAB (CS-203F) — CONSOLE PREVIEW
=================================================================

[Experiment 30: Menu-Driven Array Operations]
1.Insert 2.Delete 3.Search 4.Sort 5.Display 6.Exit
Choice: 1
Enter position (1 to 1): 1
Enter element: 50
Inserted.
Choice: 5
Array: 30 50

[Experiment 50: Linked List-Based Polynomial Addition]
Poly 1: 5x^3 + 4x^2 + 2x^0
Poly 2: 3x^3 + 1x^1 + 6x^0
Sum:    8x^3 + 4x^2 + 1x^1 + 8x^0
=================================================================
```

> 📄 **Lab Document Included:** [`Lab_file.pdf`](./Lab_File.pdf)

---

## 📋 List of Experiments

This lab file covers **50 foundational experiments** implemented in **C**, divided into **Arrays** (Exp. 1–30) and **Linked Lists** (Exp. 31–50).

### 🔹 Part I: Array Operations & Algorithms (Experiments 1 – 30)

| Exp. No. | Title of Experiment | Key Concept |
| :---: | :--- | :--- |
| **01** | Read N Integers into an Array and Display All Elements | Basic Traversal & I/O |
| **02** | Find the Sum and Average of Elements of an Array | Aggregation |
| **03** | Find the Largest and Smallest Element in an Array | Linear Scan |
| **04** | Count the Number of Even and Odd Elements in an Array | Conditional Counting |
| **05** | Count the Positive, Negative, and Zero Elements in an Array | Sign Classification |
| **06** | Reverse an Array Without Using a Second Array | In-Place Two Pointers |
| **07** | Copy One Array into Another Array and Display Both | Array Copying |
| **08** | Search for an Element Using Linear Search | Sequential Search $O(n)$ |
| **09** | Search for an Element Using Binary Search | Divide & Conquer $O(\log n)$ |
| **10** | Sort Array in Ascending Order Using Bubble Sort | Comparison Sorting $O(n^2)$ |
| **11** | Sort Array in Descending Order | Comparison Sorting |
| **12** | Find the Second Largest Element in an Array | Single-Pass Tracking |
| **13** | Find the Second Smallest Element in an Array | Single-Pass Tracking |
| **14** | Count the Frequency of Each Element in an Array | Visited Array Tracking |
| **15** | Remove Duplicate Elements from an Array | In-Place Shifting |
| **16** | Find and Display All Duplicate Elements in an Array | Duplicate Detection |
| **17** | Insert an Element at a Specified Position in an Array | Right Shifting |
| **18** | Delete an Element from a Specified Position in an Array | Left Shifting |
| **19** | Merge Two Arrays into a Third Array | Concatenation |
| **20** | Find the Common Elements Between Two Arrays | Nested Matching |
| **21** | Check Whether Two Arrays Are Equal or Not | Element-wise Comparison |
| **22** | Find the Union and Intersection of Two Arrays | Set Operations |
| **23** | Separate Even and Odd Elements into Two Arrays | Partitioning |
| **24** | Rotate an Array to the Left by One Position | Cyclic Shift |
| **25** | Rotate an Array to the Right by K Positions | Reversal Algorithm |
| **26** | Find the Missing Number from 1 to N | Mathematical Summation |
| **27** | Find Pair of Elements Whose Sum Equals a Given Number | Two-Sum Pair Finding |
| **28** | Find Maximum and Minimum Difference Between Two Elements | Sorting & Adjacent Diff |
| **29** | Rearrange Array: Negatives Before Positives | Two-Pointer Partition |
| **30** | Menu-Driven Program for Array Operations | CRUD + Search & Sort |

### 🔹 Part II: Linked List Data Structures (Experiments 31 – 50)

| Exp. No. | Title of Experiment | Key Concept |
| :---: | :--- | :--- |
| **31** | Create and Display a Singly Linked List | Dynamic Memory (`malloc`) |
| **32** | Insert a Node at the Beginning of a Singly Linked List | Head Pointer Update |
| **33** | Insert a Node at the End of a Singly Linked List | Tail Traversal |
| **34** | Insert a Node at a Given Position in a Singly Linked List | Positional Linking |
| **35** | Delete a Node from the Beginning of a Singly Linked List | Memory Deallocation (`free`) |
| **36** | Delete a Node from the End of a Singly Linked List | Previous Pointer Tracking |
| **37** | Delete a Node from a Given Position in a Singly Linked List | Node Bypassing |
| **38** | Search an Element in a Singly Linked List | Linear Node Traversal |
| **39** | Count the Number of Nodes in a Singly Linked List | Length Calculation |
| **40** | Find Maximum and Minimum Elements in a Singly Linked List | Node Value Comparison |
| **41** | Reverse a Singly Linked List | Iterative 3-Pointer Reversal |
| **42** | Sort a Singly Linked List in Ascending Order | Bubble/Selection Data Swap |
| **43** | Remove Duplicate Nodes from a Singly Linked List | Runner Pointer Technique |
| **44** | Merge Two Singly Linked Lists | List Concatenation |
| **45** | Merge Two Sorted Singly Linked Lists | Dummy Node Merging |
| **46** | Find the Middle Node of a Singly Linked List | Slow & Fast Pointers |
| **47** | Detect a Loop in a Singly Linked List | Floyd’s Cycle-Finding Algo |
| **48** | Doubly Linked List Operations (Menu-Driven) | `prev` & `next` Pointers |
| **49** | Circular Linked List Operations (Menu-Driven) | Tail-to-Head Linking |
| **50** | Linked List-Based Polynomial Addition | Algebraic Term Merging |

---

## 🗂️ Repository Structure

```text
DSA-Lab-CS203F/
├── 📄 DSA_Lab_File_Anuj_Kumar_Thakur.docx   # Complete formatted lab manual (Aim, Code, Output)
└── 📄 README.md                             # Project documentation & experiment index
```

---

## ⚙️ How to Compile & Run Any Experiment

If you extract any of the C programs from `DSA_Lab_File_Anuj_Kumar_Thakur.docx` into a `.c` file (e.g., `exp01.c`), you can compile and run it using GCC:

```bash
# Compile the C program
gcc exp01.c -o exp01

# Run the executable
./exp01
```

---

<div align="center">
  <sub>Submitted in partial fulfillment of the requirements for <b>B.Tech CSE (Semester III)</b> at <b>Lingaya’s Vidyapeeth, Faridabad</b>.</sub>
</div>