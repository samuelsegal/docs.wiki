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
A Node is an object that has a data property and array of children nodes. A Tree typically is an object that contains a Root Node.  
```

``` 
### Tree Traversal  
#### Breadth First Traversal
* Traverse left to right from the top row to the bottom row.
#### Depth First Traversal  
* Traverse Top to bottom left to right