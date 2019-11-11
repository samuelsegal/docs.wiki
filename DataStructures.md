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

			//Use spread operator to push each node of the child as an individual child 
                        //rather than pushing children as an array.
			//Similar to if we looped through the children array and added each child to the arr.
			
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

			//Use spread operator to unshift each node of children to beginning of array of the child 
                        //as an individual child rather than unshifting children as an array.
			//Similar to if we looped through the children array and added each child to the arr.
			
                        arr.unshift(...node.children);
			
                        //apply the given function to this node.
			fn(node);
		}
	}
}
``` 
### Tree Traversal  
#### Breadth First Traversal
* Traverse left to right from the top row to the bottom row.
#### Depth First Traversal  
* Traverse Top to bottom left to right  

### References  
* https://visualgo.net/en  