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

1. removeFirst(): Removes the head node 

        // Removes the first Node
        // Need to conduct reassignment of head
        public ListNode<E> removeFirst () throws NoSuchElementException {
		ListNode<E> remover;
		
		if (head == null) { // an empty list
			throw new NoSuchElementException("Can't remove from empty list");
		} else {
			remover = head;
			head = head.next; // the reassignment of head to its next element
			head.setPrev(tail);
			tail.setNext(head);
			num_nodes--;
		}
    	return remover;
      }

2. removeLast() : Removes the tail node 

        // Removes the last node
        // Conduct reassignment of the tail 
        public ListNode<E> removeLast () throws NoSuchElementException {
    	ListNode<E> remover;
    	
    	if (tail == null) {
    		throw new NoSuchElementException("Can't remove from empty list");
    	} else {
    		// the reassignment of tail
    		remover = tail;
    		tail = tail.prev;
    		tail.setNext(head);
    		head.setPrev(tail);
    		num_nodes--;
    	}
    	return remover;
        }


3. removeAt(int index): Removes node at a particular index 

        // Remove node at a particular index
        public ListNode<E> removeAt(int index) throws NoSuchElementException {
        ListNode<E> remover = head;
    	
    	if (head == null) { // an empty list
			throw new NoSuchElementException("Can't remove from empty list");
		} else { 
			while (--index != 0) {
				remover = remover.next;
			}
			// the remover node now will be the node to remove
			// 2 main cases: removal of head/tail; or removal of other nodes 
			// 1) Deletion of a node that is not head/tail
			// fixing the next pointer 
			if (remover != head) {
				remover.prev.next = remover.next;
			} else { // removal of a head 
				head = remover.next;
				// updatee the prev pointer
				head.setPrev(tail);
				tail.setNext(head);
			}	
			// fixing the prev pointer
			if (remover != tail) {
				remover.next.prev = remover.prev;
			} else { // removal of a tail
				tail = remover.prev;
				// update the previous and next pointers
				tail.setNext(head);
				head.setPrev(tail);
			}
		}
    	return remover;
       }


* Search

1. getNodeAt(int index) - Returns a node object at the index 


         // getNodeAt(index)
         // Pre: A linked list has been initialised  
         // Post: Returns a node object at the index entered
       public ListNode<E> getNodeAt(int index) {
    	ListNode<E> curr = head;
    	
    	while (--index != 0) {
    		curr = curr.next;
    	}
    	
    	return curr;
        }

2. whereIs(String string) - Search/Traverse through the linkedlist. Returns the index of a match, if there is no match, it returns -1. 


        // Remember to manipulate the index if the list is one-based! 
        public int whereIs (String string) {
    	ListNode<E> curr = head;
    	for (int i = 1; i <= num_nodes; i++) {
    		// need to check if curr matches the string
    		Player currPlayer = (Player) curr.getElement();
    		if (currPlayer.getName().equals(string)) {
    			return i; 
    		}
    		
    		curr = curr.next;
    	}
    	
    	// not found
    	return -1;
        }


* Special 
