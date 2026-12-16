We will discuss how the build heap works, the algorithm and time complexity of build

Heap is a data structure that gives minimum or maximum element in O(1) time. It is a complete binary tree (a complete binary tree: each node has at most two child and the tree is left filled first, so the left nodes are filled first before moving to the right nodes) where the root is the minimum or maximum item in the data structure. In order to achieve it, every parent is greater or equal to its children (in case of max heap) and less or equal than its children (in case of min heap).

How build works:

Heap is build upon an unsorted array in place. I will demonstrate max heap for this tutorial.

``arr = [10,4,34,67,12,39,80,23,56,9,2,0,2,5,57]``

The main operation for building heap from an unordered is **heapify**. It ensures that each parent is greater than or equal to its children. There are n nodes in the tree and if we made the tree first and then wanted to perform heapify operation on each internal node then it would take nlogn time to build the tree where logn is the height of the tree. It works as follows: for a specific node,lets call it parent p, it compares first with its children, if one of the children is greater than the p, then it takes the place of the parent and the parent sift to it child place. Then we need to continue checking if there is any child is greater than the p. This shifting can continue until last level of the tree and at each time we are discarding half of the tree, there are log_2(n) checks for the worst case. It is only for one node and we need to do this for all the nodes, and for n nodes we need nlogn time to do this. Actually do not need to perform heapify on the leaf nodes and we can show exactly how many leaf nodes are there:

We need to first introduce height and level of a tree. The level of a node is the distance from that node to the root and the root is on the level 0 and and the children of the root are in level 1 and it continues. Height is the opposite of level, it is the distance of any node from the leaf nodes. so leaves are at height 0 and root is at the highest height of the tree. 

lets say there are x nodes at height 0. As this a complete binary tree, each upper level has half the nodes and it continues to getting halves until it reaches to the root. 
so at height 0, there are x nodes = x/2^0
      height 1, x/2 nodes         = x / 2^1    
      height 2, (x/2)/2 nodes     = x / 2^2
      height 3, (x/4)/2 nodes     = x / 2^3
      .....
      height log_2(n),            = x / 2^(log_2(n))
      so at each height, the nodes decreases by the power of the height. as we know at root there is only 1 node and root is at height log_2(n):

      x/ 2^(log_2(n) = 1
      => x = 2^(log_2(n))
      2^log_2(n)

        
The main thing why heap is build in O(n) despite being an unordered list is the leaves a
