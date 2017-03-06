Basic operations: 
* Add

1. addFront

        public void addFirst(E item) {
        head = new ListNode<E>(item, head, tail); // point head to the new node created at front
        num_nodes++; // increase number of nodes 
        if (num_nodes == 1) {
    		tail = head;
    	}
        }


2. addLast


        public void addLast(E item) {
    	if (head != null) { // if the list is not empty
    		tail.setNext(new ListNode<E>(item)); // set the current tail to point to a new listnode item
    		tail = tail.getNext(); // the new tail is the next element
    		tail.next = head;  // point the tail's next link to head
    		num_nodes++;
    	} else {
    		tail = new ListNode<E>(item);
    		head = tail;
    		num_nodes++;
    	}
        }


3. addToIndex (add item to k-th position)


        public void addToIdx (E item, int k) {
    	ListNode<E> temp1 = head;
    	
    	// traverse through the linkedlist until the right index is found
    	while (--k != 0) {
    		temp1 = temp1.next;
    	}
    	
    	// AT this point, specified index is found
    	// tenp1 is before insertion point, temp2 is insertion point
    	ListNode<E> temp2 = temp1.next;
    	
    	// Creates a new listNode
    	ListNode<E> newNode = new ListNode<E> (item);
    	
    	// Point newNode to temp2
    	newNode.next = temp2;
    	
    	// point temp1 to newNode
    	temp1.next = newNode;
        }


4. addAfter (ListNode<E> curr, E item) 


* Delete
* Search
* Special 
