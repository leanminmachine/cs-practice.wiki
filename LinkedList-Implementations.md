Basic operations: 
* Add

1. addFront

2. addLast

3. addToIndex
`// Add item to k-th position of list`
    `public void addToIdx (E item, int k) {`
    	`ListNode<E> temp1 = head;`
    	
    	`// traverse through the linkedlist until the right index is found`
    	`while (--k != 0) {`
    		`temp1 = temp1.next;`
    	`}`
    	
    	`// AT this point, specified index is found`
    	`// tenp1 is before insertion point, temp2 is insertion point`
    	`ListNode<E> temp2 = temp1.next;`
    	
    	`// Creates a new listNode`
    	`ListNode<E> newNode = new ListNode<E> (item);`
    	
    	`// Point newNode to temp2`
    	`newNode.next = temp2;`
    	
    	`// point temp1 to newNode`
    	`temp1.next = newNode;`
    	
    `}`

4. addAfter (ListNode<E> curr, E item) 


* Delete
* Search
* Special 
