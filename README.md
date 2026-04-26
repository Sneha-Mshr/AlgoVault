# 🧠 DSA Study Notes

> A structured reference for Data Structures & Algorithms — patterns, techniques, and problem types.

---

## 📚 Table of Contents

1. [Complexity Cheat Sheet](#complexity-cheat-sheet)
2. [Arrays & Strings](#arrays--strings)
3. [Linked Lists](#linked-lists)
4. [Stacks & Queues](#stacks--queues)
5. [Trees](#trees)
6. [Graphs](#graphs)
7. [Heaps / Priority Queue](#heaps--priority-queue)
8. [Hashing](#hashing)
9. [Sorting Algorithms](#sorting-algorithms)
10. [Searching Algorithms](#searching-algorithms)
11. [Recursion & Backtracking](#recursion--backtracking)
12. [Dynamic Programming](#dynamic-programming)
13. [Greedy Algorithms](#greedy-algorithms)
14. [Sliding Window Pattern](#sliding-window-pattern)
15. [Two Pointers Pattern](#two-pointers-pattern)
16. [Fast & Slow Pointers](#fast--slow-pointers)
17. [Merge Intervals](#merge-intervals)
18. [Cyclic Sort](#cyclic-sort)
19. [BFS & DFS Patterns](#bfs--dfs-patterns)
20. [Bit Manipulation](#bit-manipulation)

---

## ⏱️ Complexity Cheat Sheet

| Operation | Array | Linked List | Stack | Queue | Hash Map | BST (avg) | Heap |
|-----------|-------|-------------|-------|-------|----------|-----------|------|
| Access    | O(1)  | O(n)        | O(n)  | O(n)  | O(1)     | O(log n)  | O(n) |
| Search    | O(n)  | O(n)        | O(n)  | O(n)  | O(1)     | O(log n)  | O(n) |
| Insert    | O(n)  | O(1)        | O(1)  | O(1)  | O(1)     | O(log n)  | O(log n) |
| Delete    | O(n)  | O(1)        | O(1)  | O(1)  | O(1)     | O(log n)  | O(log n) |

---

## 🔢 Arrays & Strings

### Key Concepts
- Contiguous memory, O(1) access by index
- Dynamic arrays (ArrayList/vector) double in size → amortized O(1) push

### Common Patterns
- **Prefix Sum** — precompute cumulative sums for range queries
- **Kadane's Algorithm** — maximum subarray sum in O(n)
- **Two Pointers** — used for sorted arrays, palindromes
- **Sliding Window** — subarray/substring problems

### Classic Problems
| Problem | Technique | Difficulty |
|---------|-----------|------------|
| Two Sum | Hash Map | Easy |
| Best Time to Buy & Sell Stock | Kadane's | Easy |
| Maximum Subarray | Kadane's | Medium |
| Longest Substring Without Repeating | Sliding Window | Medium |
| Container With Most Water | Two Pointers | Medium |
| 3Sum | Two Pointers + Sort | Medium |
| Trapping Rain Water | Stack / Two Pointers | Hard |
| Minimum Window Substring | Sliding Window | Hard |

---

## 🔗 Linked Lists

### Key Concepts
- Node = value + pointer(s)
- Singly vs Doubly linked
- No random access — traverse from head

### Common Patterns
- **Runner Technique** (fast/slow pointers)
- **Reverse in place** — use `prev`, `curr`, `next`
- **Dummy Node** — simplifies edge cases at head

### Classic Problems
| Problem | Technique | Difficulty |
|---------|-----------|------------|
| Reverse a Linked List | Iterative / Recursive | Easy |
| Detect Cycle | Fast & Slow Pointers | Easy |
| Merge Two Sorted Lists | Two Pointers | Easy |
| Find Middle of Linked List | Fast & Slow Pointers | Easy |
| Remove Nth Node From End | Two Pointers | Medium |
| Reorder List | Find Middle + Reverse | Medium |
| Copy List With Random Pointer | Hash Map | Medium |
| LRU Cache | Doubly LL + Hash Map | Hard |

---

## 📦 Stacks & Queues

### Key Concepts
- **Stack** — LIFO (Last In First Out)
- **Queue** — FIFO (First In First Out)
- **Monotonic Stack** — maintains increasing/decreasing order

### Classic Problems
| Problem | Technique | Difficulty |
|---------|-----------|------------|
| Valid Parentheses | Stack | Easy |
| Implement Queue Using Stacks | Two Stacks | Easy |
| Min Stack | Stack with min tracking | Medium |
| Daily Temperatures | Monotonic Stack | Medium |
| Largest Rectangle in Histogram | Monotonic Stack | Hard |
| Sliding Window Maximum | Deque | Hard |

---

## 🌳 Trees

### Key Concepts
- **Binary Tree** — each node has ≤ 2 children
- **BST** — left < root < right
- **Height** — longest path from root to leaf
- **Balanced** — height difference ≤ 1 for all nodes

### Traversals
```
Inorder   → Left, Root, Right   (BST gives sorted order)
Preorder  → Root, Left, Right   (used for copying trees)
Postorder → Left, Right, Root   (used for deletion)
Level-order → BFS using queue
```

### Classic Problems
| Problem | Technique | Difficulty |
|---------|-----------|------------|
| Max Depth of Binary Tree | DFS/BFS | Easy |
| Same Tree | DFS | Easy |
| Invert Binary Tree | DFS | Easy |
| Lowest Common Ancestor | DFS | Medium |
| Binary Tree Level Order Traversal | BFS | Medium |
| Validate BST | Inorder / DFS with range | Medium |
| Serialize & Deserialize Binary Tree | BFS/DFS | Hard |
| Binary Tree Maximum Path Sum | DFS | Hard |

---

## 🕸️ Graphs

### Key Concepts
- **Directed vs Undirected**
- **Weighted vs Unweighted**
- Representations: Adjacency List, Adjacency Matrix
- **Connected Components**, **Cycles**, **Topological Sort**

### Algorithms
| Algorithm | Use Case | Time |
|-----------|----------|------|
| BFS | Shortest path (unweighted) | O(V+E) |
| DFS | Connected components, cycles | O(V+E) |
| Dijkstra's | Shortest path (weighted, non-neg) | O(E log V) |
| Bellman-Ford | Shortest path (negative edges) | O(VE) |
| Kruskal's / Prim's | Minimum Spanning Tree | O(E log V) |
| Topological Sort | DAG ordering | O(V+E) |
| Union-Find (DSU) | Connected components, cycles | O(α(n)) |

### Classic Problems
| Problem | Technique | Difficulty |
|---------|-----------|------------|
| Number of Islands | DFS/BFS | Medium |
| Clone Graph | BFS + Hash Map | Medium |
| Course Schedule | Topological Sort | Medium |
| Pacific Atlantic Water Flow | DFS from both sides | Medium |
| Word Ladder | BFS | Hard |
| Alien Dictionary | Topological Sort | Hard |

---

## 🔺 Heaps / Priority Queue

### Key Concepts
- **Min-Heap** — root is minimum
- **Max-Heap** — root is maximum
- Insert / Delete → O(log n)
- Peek → O(1)

### Classic Problems
| Problem | Technique | Difficulty |
|---------|-----------|------------|
| Kth Largest Element | Min-Heap of size k | Medium |
| Top K Frequent Elements | Max-Heap / Bucket Sort | Medium |
| Find Median from Data Stream | Two Heaps | Hard |
| Merge K Sorted Lists | Min-Heap | Hard |
| Task Scheduler | Max-Heap + Greedy | Medium |

---

## 🗂️ Hashing

### Key Concepts
- HashMap: O(1) average insert, delete, lookup
- HashSet: for fast existence checks
- Collision handling: chaining, open addressing

### Classic Problems
| Problem | Technique | Difficulty |
|---------|-----------|------------|
| Group Anagrams | Hash Map (sorted key) | Medium |
| Valid Anagram | Frequency Count | Easy |
| Longest Consecutive Sequence | Hash Set | Medium |
| Subarray Sum Equals K | Prefix Sum + Map | Medium |

---

## 🔃 Sorting Algorithms

| Algorithm | Best | Average | Worst | Space | Stable |
|-----------|------|---------|-------|-------|--------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | ✅ |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | ❌ |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | ✅ |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ |
| Counting Sort | O(n+k) | O(n+k) | O(n+k) | O(k) | ✅ |

---

## 🔍 Searching Algorithms

### Binary Search
- Works on **sorted** arrays
- Time: O(log n)

```
Template:
  lo, hi = 0, len(arr) - 1
  while lo <= hi:
      mid = (lo + hi) // 2
      if arr[mid] == target: return mid
      elif arr[mid] < target: lo = mid + 1
      else: hi = mid - 1
```

### Classic Problems
| Problem | Technique | Difficulty |
|---------|-----------|------------|
| Binary Search | Standard BS | Easy |
| Search in Rotated Sorted Array | Modified BS | Medium |
| Find Minimum in Rotated Array | Modified BS | Medium |
| Koko Eating Bananas | BS on answer | Medium |
| Median of Two Sorted Arrays | BS | Hard |

---

## 🌀 Recursion & Backtracking

### Key Concepts
- **Recursion** — function calls itself with smaller input
- **Backtracking** — explore all paths, undo choice if invalid
- Always define: base case + recursive case

### Classic Problems
| Problem | Technique | Difficulty |
|---------|-----------|------------|
| Fibonacci | Recursion / Memoization | Easy |
| Permutations | Backtracking | Medium |
| Subsets | Backtracking | Medium |
| Combination Sum | Backtracking | Medium |
| N-Queens | Backtracking | Hard |
| Word Search | DFS + Backtracking | Medium |
| Palindrome Partitioning | Backtracking + DP | Medium |

---

## 💡 Dynamic Programming

### Key Concepts
- Break problem into subproblems
- Store results (memoization / tabulation)
- **Top-Down** → Recursion + Memo
- **Bottom-Up** → Iterative DP table

### Common Patterns
- **1D DP** — fibonacci, climbing stairs
- **2D DP** — grid paths, edit distance
- **Interval DP** — matrix chain multiplication
- **Knapsack** — 0/1, unbounded, subset sum
- **LCS/LIS** — subsequence problems

### Classic Problems
| Problem | Pattern | Difficulty |
|---------|---------|------------|
| Climbing Stairs | 1D DP | Easy |
| House Robber | 1D DP | Medium |
| Coin Change | Unbounded Knapsack | Medium |
| Longest Common Subsequence | 2D DP | Medium |
| Longest Increasing Subsequence | DP + BS | Medium |
| 0/1 Knapsack | Knapsack | Medium |
| Edit Distance | 2D DP | Hard |
| Word Break | DP | Medium |
| Burst Balloons | Interval DP | Hard |
| Regular Expression Matching | 2D DP | Hard |

---

## 🤑 Greedy Algorithms

### Key Concepts
- Make locally optimal choice at each step
- Works when local optimal → global optimal
- Prove correctness via exchange argument

### Classic Problems
| Problem | Technique | Difficulty |
|---------|-----------|------------|
| Jump Game | Greedy | Medium |
| Gas Station | Greedy | Medium |
| Meeting Rooms II | Greedy + Heap | Medium |
| Minimum Number of Arrows | Greedy + Sort | Medium |
| Partition Labels | Greedy | Medium |
| Activity Selection | Greedy | Medium |

---

## 🪟 Sliding Window Pattern

### When to Use
- Contiguous subarray/substring problems
- "Maximum/minimum length subarray with condition"

### Template
```
left = 0
for right in range(len(arr)):
    # expand window
    window.add(arr[right])
    
    while window is invalid:
        window.remove(arr[left])
        left += 1
    
    # update answer
    ans = max(ans, right - left + 1)
```

### Problems
| Problem | Difficulty |
|---------|------------|
| Maximum Sum Subarray of Size K | Easy |
| Longest Substring Without Repeating | Medium |
| Fruits Into Baskets | Medium |
| Minimum Size Subarray Sum | Medium |
| Minimum Window Substring | Hard |
| Longest Repeating Character Replacement | Medium |

---

## 👉👈 Two Pointers Pattern

### When to Use
- Sorted arrays
- Find pair with target sum
- Remove duplicates
- Palindrome checks

### Template
```
left, right = 0, len(arr) - 1
while left < right:
    if condition:
        # found answer
    elif need_bigger:
        left += 1
    else:
        right -= 1
```

### Problems
| Problem | Difficulty |
|---------|------------|
| Two Sum (sorted) | Easy |
| Remove Duplicates from Sorted Array | Easy |
| Valid Palindrome | Easy |
| 3Sum | Medium |
| Container With Most Water | Medium |
| Trapping Rain Water | Hard |

---

## 🐢🐇 Fast & Slow Pointers

### When to Use
- Cycle detection in linked list / array
- Find middle of linked list
- Find start of cycle

### Template
```
slow = head
fast = head
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
    if slow == fast:
        # cycle detected
```

### Problems
| Problem | Difficulty |
|---------|------------|
| Linked List Cycle | Easy |
| Find Middle of Linked List | Easy |
| Happy Number | Easy |
| Find Cycle Start | Medium |
| Find Duplicate Number | Medium |

---

## 📅 Merge Intervals

### When to Use
- Overlapping intervals
- Scheduling problems

### Template
```
intervals.sort(key=lambda x: x[0])
merged = [intervals[0]]
for start, end in intervals[1:]:
    if start <= merged[-1][1]:
        merged[-1][1] = max(merged[-1][1], end)
    else:
        merged.append([start, end])
```

### Problems
| Problem | Difficulty |
|---------|------------|
| Merge Intervals | Medium |
| Insert Interval | Medium |
| Non-overlapping Intervals | Medium |
| Meeting Rooms | Easy |
| Meeting Rooms II | Medium |

---

## 🔄 Cyclic Sort

### When to Use
- Array with numbers in range `[1, n]`
- Find missing / duplicate numbers

### Template
```
i = 0
while i < len(nums):
    j = nums[i] - 1
    if nums[i] != nums[j]:
        nums[i], nums[j] = nums[j], nums[i]
    else:
        i += 1
```

### Problems
| Problem | Difficulty |
|---------|------------|
| Missing Number | Easy |
| Find All Duplicates | Medium |
| Find the Duplicate Number | Medium |
| First Missing Positive | Hard |

---

## 🌊 BFS & DFS Patterns

### BFS (Level-by-Level)
```
from collections import deque
queue = deque([root])
while queue:
    node = queue.popleft()
    for neighbor in node.neighbors:
        queue.append(neighbor)
```
→ Use for: shortest path, level-order, connected components

### DFS (Go Deep First)
```
def dfs(node, visited):
    if node in visited: return
    visited.add(node)
    for neighbor in node.neighbors:
        dfs(neighbor, visited)
```
→ Use for: cycle detection, topological sort, connected components

---

## 🔢 Bit Manipulation

### Key Operations
| Operation | Symbol | Example |
|-----------|--------|---------|
| AND | `&` | `5 & 3 = 1` |
| OR | `\|` | `5 \| 3 = 7` |
| XOR | `^` | `5 ^ 3 = 6` |
| NOT | `~` | `~5 = -6` |
| Left Shift | `<<` | `5 << 1 = 10` |
| Right Shift | `>>` | `5 >> 1 = 2` |

### Tricks
```
x & (x-1)    → clear lowest set bit
x & (-x)     → isolate lowest set bit
x ^ x = 0   → XOR of same numbers cancels
n & 1        → check if odd
```

### Classic Problems
| Problem | Technique | Difficulty |
|---------|-----------|------------|
| Single Number | XOR | Easy |
| Number of 1 Bits | Bit count | Easy |
| Reverse Bits | Bit shifting | Easy |
| Missing Number | XOR / Math | Easy |
| Sum of Two Integers | Bit manipulation | Medium |
| Counting Bits | DP + bits | Easy |

---

## 🗺️ Problem-Solving Framework

```
1. UNDERSTAND — Clarify input/output, constraints, edge cases
2. EXAMPLES  — Walk through 2-3 examples by hand
3. APPROACH  — Brute force first, then optimize
4. CODE      — Clean, modular implementation
5. TEST      — Edge cases: empty, single element, duplicates
6. COMPLEXITY — State Time & Space complexity
```

---

## ⚡ Quick Pattern Recognition

| If you see... | Think... |
|---------------|----------|
| Sorted array + target | Binary Search / Two Pointers |
| Subarray / substring | Sliding Window |
| Linked list + cycle | Fast & Slow Pointers |
| Tree traversal | DFS / BFS |
| Shortest path | BFS (unweighted), Dijkstra (weighted) |
| All combinations / subsets | Backtracking |
| Optimization + overlapping subproblems | Dynamic Programming |
| Interval overlap | Merge Intervals / Greedy |
| Top K elements | Heap |
| Frequency count | Hash Map |
| Numbers 1 to n | Cyclic Sort |
| XOR / bit tricks | Bit Manipulation |

---

*Happy Coding! 🚀*
