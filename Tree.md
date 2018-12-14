A tree is a very imp topic from interview perspective for the following reasons
1. Variety of programs an interviewer can ask around Tree to judge programming skills.
2. Most tree programs can be written in less than 15 lines of code and in less than 15 minutes of time, which is a perfect thing for an interview from the time perspective.


Introduction to Tree: https://www.youtube.com/watch?v=qH6yxkw0u78

Binary Tree: https://www.youtube.com/watch?v=H5JubkIy_p8

Binary Search tree: https://www.youtube.com/watch?v=pYT9F8_LFTM

**In the real world, even though HashMap gives O(1) for insert, delete and find elements, there are some situations when BST is used instead of HashMap https://www.geeksforgeeks.org/advantages-of-bst-over-hash-table/**
 
**Muscle memory on following BST things**
***
* Construct BST : search, insert, delete from BST
* BST traversals (https://www.youtube.com/watch?v=9RHO6jU--GU&t=4s)
* * DFS transversals (https://www.youtube.com/watch?v=gm8DUJJhmY4)

* * * Pre-order
* * * In-order
* * * Post-order
* * * All above things traversals without recursion (iterative with auxiliary stack)
            
* * BFS/ Level Order traverse (https://www.youtube.com/watch?v=86g8jAQug04)
        
* LCA for BST - https://www.geeksforgeeks.org/lowest-common-ancestor-in-a-binary-search-tree/
* LCA for BT- https://www.geeksforgeeks.org/lowest-common-ancestor-binary-tree-set-1/
* Depth of node is number of nodes on a search path not including that node.
* Hight (i.e max depth) of Binary tree / tree / hight of node - takes o(n)
* Diameter / width of binary tree - https://www.geeksforgeeks.org/diameter-of-a-binary-tree/
* Count leaf nodes in a binary tree - https://www.geeksforgeeks.org/write-a-c-program-to-get-count-of-leaf-nodes-in-a-binary-tree/
* count/print all paths of BST/BT - https://www.geeksforgeeks.org/given-a-binary-tree-print-out-all-of-its-root-to-leaf-paths-one-per-line/
* Build BST from sorted array - https://www.geeksforgeeks.org/sorted-array-to-balanced-bst/
* Build BT if given array of in order and preorder elements / in order and postorder elements / in order and level order elements - https://www.geeksforgeeks.org/construct-tree-from-given-inorder-and-preorder-traversal/

**Types of binary trees**

***

_**Full Binary Tree**_: All nodes have 2 children except leaf nodes. number of leaf nodes = number of internal nodes + 1

_**Complete Binary Tree**_: All level are completely filled except for the last level. Used in Binary heap https://www.geeksforgeeks.org/binary-heap/

_**Perfect Binary Tree**_: All internal nodes have 2 children and all leaves are at the same level. For hight h there are 2^h -1 nodes. 

_**Balanced Binary Tree**_

_Why do we need a balanced tree_? If the tree is not balanced, worst case for tree operations can be O(n)
To avoid this, we can balance the tree - https://www.quora.com/Why-do-we-need-a-binary-search-tree-which-is-height-balanced

>Two famous strategies to make tree balanced


_**Red black tree**_: https://www.youtube.com/watch?v=qvZGUFHWChY&t=1s

_**AVL tree**_: https://www.youtube.com/watch?v=jDM6_TnYIqE

Imp program : 

How to determine if a binary tree is height-balanced? https://www.geeksforgeeks.org/how-to-determine-if-a-binary-tree-is-balanced/


**Reference** : https://www.geeksforgeeks.org/binary-tree-set-3-types-of-binary-tree/