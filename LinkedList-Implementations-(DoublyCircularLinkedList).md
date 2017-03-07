Basic operations: 
* Add

1. addFront

        // Add item to front of list.
        public void addFirst(E item) {
        ListNode<E> newNode = new ListNode<E>(item, null, null); 
        num_nodes++;

        if (head == null) {
        newNode.setNext(newNode);
        newNode.setPrev(newNode);
        head = newNode;
        tail = newNode;
        }
        else {
        	// tail
    		newNode.setPrev(tail);
    		tail.setNext(newNode);
    		
    		// shifting the previous head
    		head.setPrev(newNode);
    		newNode.setNext(head);
    		
    		head = newNode;
    	     }    
        }

2. addLast


        // Add item to back of list.
        public void addLast(E item) {
    	
    	ListNode<E> newNode = new ListNode<E>(item, null, null);
    	num_nodes++;
    	
        if (head == null) {
        newNode.setNext(newNode);
        newNode.setPrev(newNode);
        head = newNode;
        tail = newNode;
        }
        
        else {
        	// tail
    		newNode.setPrev(tail);
    		tail.setNext(newNode);
    		
    		// shifting the previous head
    		head.setPrev(newNode);
    		newNode.setNext(head);
    		
    		tail = newNode;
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
    	temp2.setPrev(newNode);

    	// point temp1 to newNode
    	temp1.next = newNode;
    	newNode.setPrev(temp1);
        }


4. addAfter (ListNode<E> curr, E item) 


* Delete
* Search
* Special 
