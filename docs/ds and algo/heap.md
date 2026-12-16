We will discuss how the build heap works, the algorithm and time complexity of build

Heap is a data structure that gives minimum or maximum element in O(1) time. It is a complete binary tree (a complete binary tree: each node has at most two child and the tree is left filled 
first, so the left nodes are filled first before moving to the right nodes) where the root is the minimum or maximum item in the data structure. In order to achieve
it, every parent is greater or equal to its children (in case of max heap) and less or equal than its children (in case of min heap).

How build works:

Heap is build upon an unsorted array in place. I will demonstrate max heap for this tutorial.

arr = [10,4,34,67,12,39,80,23,56,9,2,0,2,5,57]

The main operation for building heap from an unordered is heapify. it maintains that each parent is greater than or equal to its children. There are n nodes in the tree
The main thing why heap is build in O(n) despite being an unordered list is the leaves a
