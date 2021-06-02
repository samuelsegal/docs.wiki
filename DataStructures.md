# Big-O Notation
* Constant Time: O(1)
* Logarithmic Time: O(log(n)
* Linear Time: O(n)
* Linearithmic Time: O(nlog(n))
* Quadric Time: O(n2)
* Cubic Time: O(n3) 
* Exponential Time: O(bn), b > 1
* FactorialTime: O(n!)

# Examples: 
ᗇᗇᗇ  https://github.com/samuelsegal/docs/tree/master/typescript/dataStructures

# Linked List  
An object that contains a head node. Each node itself contains a data property and a pointer to the next node. When inspecting individual nodes it is common to have 2 pointers. Both pointing at the head node. Then one will move in front of the other at some interval until there is no 'Next' node
### A super simple example: 
```
class Node {
	constructor(data, next = null) {
		this.data = data;
		this.next = next;
	}
}

class LinkedList {
	constructor() {
		this.head = null;
	}
	insertAt(data, index) {
		if (index === 0) {
			this.head = new Node(data, this.head);
			return;
		}
		let prev = this.getAt(index - 1) || this.getLast();

		prev.next = new Node(data, prev.next);
	}
	getLast() {
		if (!this.head) {
			return null;
		}
		let node = this.head;
		while (node) {
			if (!node.next) {
				return node;
			}
			node = node.next;
		}
		return node.head;
	}
}
```  
# Trees  
```
           Top 
           / \
     ChildA  ChildB
          \    \
        ChildD  ChildF
```  
A Node is an object that has a data property and array of children nodes. A Tree typically is an object that contains a Root Node.  
```
class Node {
	constructor(data) {
		this.data = data;
		this.children = [];
	}
	add(data) {
		const node = new Node(data);
		this.children.push(node);
	}
	remove(data) {
		this.children = this.children.filter(node => node.data !== data);
	}
}

class Tree {
	constructor() {
		this.root = null;
	}
	/**
	 * Bread First Traversal
	 * @param {Fucntion} fn - functino to apply to each node
	 */
	traverseBF(fn) {
		let arr = [this.root];
		while (arr.length) {
			const node = arr.shift();
                        arr.push(...node.children);
                        
			//apply the given function to this node.
			fn(node);
		}
	}
	/**
	 * Depth First Traversal
	 * @param {Function} fn - Function apply to each node
	 */
	traverseDF(fn) {
		let arr = [this.root];
		while (arr.length) {
			const node = arr.shift();	
                        arr.unshift(...node.children);
			
                        //apply the given function to this node.
			fn(node);
		}
	}
}
``` 

### Binary Trees  
* Full Binary Tree - every tree has 0 or 2 nodes.  
* Perfect Binary Tree - Every child has both a mother and a father.  
* Balanced Binary Tree - Minimum possible height or depth.    

### Tree Traversal  
#### Breadth First Traversal
* Traverse left to right from the top row to the bottom row.
#### Depth First Traversal  
* Traverse Top to bottom left to right  


# Graphs
* An ordered pair of a  set of vertices and a set of edges representing a domain we'd want to search or traverse.  
  - Graph = (Vertices, Edges)  
  - Edges can be uni-directional and/or bi-directional
#### Graph Data Structures
* Edge Lists  
  - Array of edges (point->point) i.e. [[0,1],[1,2],[2,3][3,0]]
  - O(n) search
* Adjacency Matrix   
  - A matrix of 0's and 1's. Put the 1 on connecting points, otherwise it's a 0.  
  - O(1) lookup.  
  - Not space efficient, due to all the 0's where points do not connect.
* Adjacency Lists   
  - Store all connecting neighbors of a point in an array of arrays
  - i.e. 0->4, 0->1, 4->3, 3->1 = [0,[1,4]], [4,[3]], [3,[1]], [1,[0]]  
  - Fastest lookup, easy to find neighbors.  

### Searching Graphs  
* BFS - Breadth First Search  
  - Start in middle and expand out - Finding nearest neighbor  
  - Social graphs, recommendations, nearest neighbors  
  - Basically start with one node and add it to a FIFO queue. Then add all its neighbors to the queue, then dequeue one from queue and add all its neighbors, the dequeue again  over and over till all have been visited.  
* DFS - Depth First Search 
  - Follow one node to the end in one direction to the end without checking all neighbors.  
  - PathFinding, Unique solutions, Cycle detection.  

### Self Balancing Binary Search Trees
#### AVL Tree  
* Balances a skewed tree - If a tree is higher on onside then the other, we rotate accordingly.  
* Named after inventors Adelson-Velsky and Landis  

#### Red-Black Tree  
* AVL tree, however it does not rotate on every modification of tree. THis is so we do not adjust on all insert/delete ops. Can be more performant in cases where there is a large amount of insert/deletes.
* Every node is either red or black.  
* Root of tree is always black. No 2 adjacent nodes can be red.
* Every path from top to bottom has to have same number of black nodes.

### References  
* https://visualgo.net/en  