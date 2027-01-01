# 🧩 LeetCode Solutions in Java

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![LeetCode](https://img.shields.io/badge/LeetCode-Top_Interview_150-FFA116?logo=leetcode&logoColor=black)
![Problems](https://img.shields.io/badge/Problems-101-blue)
![Status](https://img.shields.io/badge/Status-In_Progress-yellow)

My Data Structures & Algorithms practice in **Java**, built around LeetCode’s [Top Interview 150](https://leetcode.com/studyplan/top-interview-150/), with extra practice problems along the way.

---

## 📊 Overview

| Topic | Problems |
|---|---:|
| Arrays & Matrix | 21 |
| Strings | 8 |
| Two Pointers & Sliding Window | 9 |
| Hashing & Intervals | 15 |
| Stack, Queue & Design | 12 |
| Linked Lists | 13 |
| Binary Trees & BST | 15 |
| Graphs & Dynamic Programming | 8 |
| **Total** | **101** |

---

## Arrays & Matrix

| # | Problem | Technique |
|---:|---|---|
| 26 | [Remove Duplicates from Sorted Array](./Remove%20dupicate%20from%20the%20sorted%20array) | Write pointer |
| 27 | [Remove Element](./Remove%20Element%28DAY-1%29) | Write pointer |
| 36 | [Valid Sudoku](./valid%20suduko) | Boolean tables |
| 42 | [Trapping Rain Water](./Trapping%20Rain%20Water) | Prefix and suffix maximums |
| 45 | [Jump Game II](./Jump%20game%202) | Greedy |
| 48 | [Rotate Image](./Rotate%20image) | Flip + transpose |
| 54 | [Spiral Matrix](./spiral%20matrix) | Direction simulation |
| 55 | [Jump Game](./Jump%20game) | Greedy |
| 73 | [Set Matrix Zeroes](./Set%20matrix%20zeros) | Row and column markers |
| 80 | [Remove Duplicates from Sorted Array II](./Remove%20duplicate%20from%20sorted%20array%202) | Write pointer |
| 88 | [Merge Sorted Array](./Merge%20Sorted%20Array%28DAY-1%29) | Three pointers from the end |
| 121 | [Best Time to Buy and Sell Stock](./Best%20time%20to%20buy%20and%20sell%20stock) | Running minimum |
| 122 | [Best Time to Buy and Sell Stock II](./Best%20time%20to%20buy%20and%20sell%202) | Greedy |
| 134 | [Gas Station](./Gas%20Station) | Circular greedy |
| 135 | [Candy](./Candy) | Two passes |
| 169 | [Majority Element](./Majority%20Element) | Boyer-Moore voting |
| 189 | [Rotate Array](./Rotate%20Array) | Triple reversal |
| 238 | [Product of Array Except Self](./Product%20of%20Array%20Except%20Self) | Prefix and suffix products |
| 289 | [Game of Life](./Game%20of%20life) | In-place state encoding |
| 380 | [Insert Delete GetRandom O(1)](./Insert%20Delete%20GetRandom%20O%281%29) | Hash map + list |
| 2352 | [Equal Row and Column Pairs](./practice%20rs%204) | Brute-force comparison |

## Strings

| # | Problem | Technique |
|---:|---|---|
| 6 | [Zigzag Conversion](./ZigZag%20Conversation) | Row simulation |
| 12 | [Integer to Roman](./Integer%20To%20Roman) | Greedy |
| 13 | [Roman to Integer](./Roman%20to%20Integer) | Hash map |
| 14 | [Longest Common Prefix](./Longest%20common%20prefix) | Vertical scan |
| 28 | [Find the Index of the First Occurrence](./First%20the%20indec%20of%20the%20first%20occurence%20in%20a%20string) | Two pointers |
| 58 | [Length of Last Word](./Length%20of%20Last%20Word) | Reverse scan |
| 68 | [Text Justification](./Text%20Justification) | Greedy line packing |
| 151 | [Reverse Words in a String](./Reverse%20words%20in%20a%20string) | Word parsing |

## Two Pointers & Sliding Window

| # | Problem | Technique |
|---:|---|---|
| 3 | [Longest Substring Without Repeating Characters](./Longest%20Substring%20without%20Repeating%20Charactors) | Sliding window |
| 11 | [Container With Most Water](./Container%20With%20Most%20Water) | Two pointers |
| 15 | [3Sum](./3Sum) | Sort + two pointers |
| 30 | [Substring with Concatenation of All Words](./Substring%20with%20concatenation%20of%20all%20words) | Sliding window |
| 76 | [Minimum Window Substring](./Minimun%20window%20substring) | Sliding window |
| 125 | [Valid Palindrome](./Valid%20Palindrome) | Two pointers |
| 167 | [Two Sum II](./Two%20Sum%20II%20-%20Input%20Array%20Is%20Sorted) | Binary search |
| 209 | [Minimum Size Subarray Sum](./Mininum%20size%20subarray%20sum) | Prefix sum + binary search |
| 392 | [Is Subsequence](./Is%20subsequence) | Two pointers |

## Hashing & Intervals

| # | Problem | Technique |
|---:|---|---|
| 1 | [Two Sum](./Two%20Sums) | Hash map |
| 49 | [Group Anagrams](./Group%20Anagrams) | Sorted-string key |
| 56 | [Merge Intervals](./Merge%20Intervals) | Sorting |
| 57 | [Insert Interval](./Insert%20Intervals) | Sort + merge |
| 128 | [Longest Consecutive Sequence](./Longest%20Consecutive%20Sequence) | Hash set |
| 202 | [Happy Number](./Happy%20Number) | Cycle detection with a set |
| 205 | [Isomorphic Strings](./Isomorphic%20Strings) | Two hash maps |
| 219 | [Contains Duplicate II](./Contains%20Duplicate%20II) | Last-seen index |
| 228 | [Summary Ranges](./Summary%20Ranges) | Linear scan |
| 242 | [Valid Anagram](./Valid%20anagram) | Frequency count |
| 290 | [Word Pattern](./Word%20pattern) | Two hash maps |
| 383 | [Ransom Note](./Rabsom%20Note) | Frequency count |
| 1207 | [Unique Number of Occurrences](./practice%20qs%202) | Frequency count |
| 1657 | [Determine if Two Strings Are Close](./practice%20qs%203) | Frequency count |
| 2215 | [Find the Difference of Two Arrays](./practice%20question) | Hash sets |

## Stack, Queue & Design

| # | Problem | Technique |
|---:|---|---|
| 20 | [Valid Parentheses](./valid%20parentheses) | Stack |
| 71 | [Simplify Path](./simplify%20path) | Stack |
| 146 | [LRU Cache](./LRU%20cache) | Hash map + doubly linked list |
| 150 | [Evaluate Reverse Polish Notation](./Evaluate%20Reverse%20polish%20Notation) | Stack |
| 155 | [Min Stack](./Min%20Stack) | Two stacks |
| 224 | [Basic Calculator](./Basic%20Calculator) | Stack |
| 394 | [Decode String](./practice%20qs%209) | Two stacks |
| 649 | [Dota2 Senate](./practice%20qs%2011) | Two queues |
| 735 | [Asteroid Collision](./practice%20qs%207) | Stack |
| 933 | [Number of Recent Calls](./practice%20qs%2010) | Queue |
| 1268 | [Search Suggestions System](./practice%20qs) | Trie |
| 2390 | [Removing Stars From a String](./practice%20ws%208) | StringBuilder as stack |

## Linked Lists

| # | Problem | Technique |
|---:|---|---|
| 2 | [Add Two Numbers](./Add%20two%20numbers) | Carry propagation |
| 19 | [Remove Nth Node From End](./Remove%20Nth%20Node%20from%20the%20End%20of%20the%20list) | Fast and slow pointers |
| 21 | [Merge Two Sorted Lists](./Merge%20Two%20sorted%20list) | Recursion / merge |
| 25 | [Reverse Nodes in k-Group](./Reverse%20Nodes%20in%20K%20Groups) | Pointer reversal |
| 61 | [Rotate List](./Rotate%20List) | Pointer relinking |
| 82 | [Remove Duplicates from Sorted List II](./Remove%20duplicate%20from%20the%20sorted%20list%20II) | Dummy node |
| 86 | [Partition List](./Partition%20List) | Two lists |
| 92 | [Reverse Linked List II](./Reverse%20LInked%20list%20II) | Pointer reversal |
| 138 | [Copy List with Random Pointer](./copy%20list%20with%20random%20pointer) | Node mapping |
| 142 | [Linked List Cycle II](./Linked%20List%20Cycle) | Fast and slow pointers |
| 206 | [Reverse Linked List](./practice%20qs%2015) | Pointer reversal |
| 328 | [Odd Even Linked List](./practice%20qs%2014) | Pointer relinking |
| 2095 | [Delete the Middle Node](./practice%20qs%2012) | Fast and slow pointers |

## Binary Trees & BST

| # | Problem | Technique |
|---:|---|---|
| 100 | [Same Tree](./Same%20Tree) | DFS |
| 101 | [Symmetric Tree](./Sysmetric%20tree) | DFS |
| 104 | [Maximum Depth of Binary Tree](./Maximum%20depth%20of%20binary%20tree) | DFS |
| 106 | [Construct Tree from Inorder and Postorder](./Construct%20Binary%20tree%20from%20inorde%20and%20postorder%20traversal) | Recursion + hash map |
| 112 | [Path Sum](./path%20sum) | DFS |
| 114 | [Flatten Binary Tree to Linked List](./flatten%20binary%20tree%20to%20linked%20list) | Pointer rewiring |
| 117 | [Populating Next Right Pointers II](./populating%20next%20right%20pointer%20in%20each%20row%20II) | Level traversal |
| 129 | [Sum Root to Leaf Numbers](./sum%20root%20of%20leaf%20number) | DFS |
| 173 | [BST Iterator](./Binary%20search%20tree%20iterator) | Inorder traversal |
| 226 | [Invert Binary Tree](./Invert%20binary%20tree) | DFS |
| 236 | [Lowest Common Ancestor](./practice%20qs%2016) | DFS |
| 437 | [Path Sum III](./practice%20qs%2017) | DFS + prefix sums |
| 872 | [Leaf-Similar Trees](./practice%20qs13) | DFS |
| 1161 | [Maximum Level Sum](./practice%20qs%2020) | BFS |
| 1448 | [Count Good Nodes](./practice%20qs%2021) | DFS |

## Graphs & Dynamic Programming

| # | Problem | Technique |
|---:|---|---|
| 5 | [Longest Palindromic Substring](./Longest%20Palindromic%20Substring) | 2D DP |
| 63 | [Unique Paths II](./Unique%20Paths%20II) | Memoized DFS |
| 72 | [Edit Distance](./Edit%20Distance) | 2D DP |
| 97 | [Interleaving String](./Interleaving%20String) | Memoized DFS |
| 123 | [Best Time to Buy and Sell Stock III](./Best%20time%20to%20buy%20and%20sell%20stock%20III) | State DP |
| 188 | [Best Time to Buy and Sell Stock IV](./best%20time%20to%20buy%20and%20sell%20stock%20IV) | Memoized DFS |
| 221 | [Maximal Square](./maxmimal%20square) | 2D DP |
| 1926 | [Nearest Exit from Entrance in Maze](./practice%20qs%2019) | BFS |

---

## 🚀 How to Use

1. Pick a problem from the tables above.
2. Copy its `class` into the matching LeetCode editor and submit.
3. To run locally, save it as a `.java` file, add the imports (such as `import java.util.*;`) and write a `main` method.

---

## 👨‍💻 Author

**Mohammad Shoheb**

[GitHub](https://github.com/shohebzain) · [LinkedIn](https://www.linkedin.com/in/mohammad-shoheb-2a0494297/) · [Email](mailto:shohebzain745@gmail.com)

⭐ Star this repo if it helps your interview prep.
