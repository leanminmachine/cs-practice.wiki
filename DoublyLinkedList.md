* Basics

               // Data attributes
                private ListNode<E> head;
                private ListNode<E> tail;
                private int num_nodes;

                public TailedLinkedList() {
                    this.head = null;
                    this.tail = null;
                    this.num_nodes = 0;
                }

                // Return true if list is empty; otherwise return false.
                public boolean isEmpty() {
                    return (num_nodes == 0);
                }

                // Return number of nodes in list.
                public int size() {
                    return num_nodes;
                }

                // Return value in the first node.
                public E getFirst() throws NoSuchElementException {
                    if (head == null)
                        throw new NoSuchElementException("can't get from an empty list");
                    else
                        return head.getElement();
                }

                // Return true if list contains item, otherwise return false.
                public boolean contains(E item) {
                    for (ListNode<E> n = head; n != null; n = n.getNext())
                        if (n.getElement().equals(item))
                            return true;

                    return false;
                }


                // Return reference to first node.
                public ListNode<E> getHead() {
                    return head;
                }

                // Return reference to last node of list.
                public ListNode<E> getTail() {
                    return tail;
                }


* Add

1. addFirst

                // Add item to front of list.
                public void addFirst(E item) {
                    head = new ListNode<E>(item, head);
                    num_nodes++;
                    if (num_nodes == 1) tail = head;
                }

2. addLast


                // Add item to end of list.
                public void addLast(E item) {
                    if (head != null) {
                        tail.setNext(new ListNode<E>(item));
                        tail = tail.getNext();
                    } else {
                        tail = new ListNode<E>(item);
                        head = tail;
                    }
                    num_nodes++;
                }


3. addAt(int index)


                // Add item to k-th position of list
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

4. addLast(ListNode<E> curr)

                // Add item to end of list.
                public void addLast(E item) {
                    if (head != null) {
                        tail.setNext(new ListNode<E>(item));
                        tail = tail.getNext();
                    } else {
                        tail = new ListNode<E>(item);
                        head = tail;
                    }
                    num_nodes++;
                }

* Remove
1. removeFirst

                // Remove first node of list.
                public E removeFirst() throws NoSuchElementException {
                    return removeAfter(null);
                }

2. removeLast

3. removeAt(int index)

4. removeAfter(ListNode<E> curr)

                // Remove node after node referenced by current
                public E removeAfter(ListNode<E> current) throws NoSuchElementException {
                    E temp;
                    if (current != null) {
                        ListNode<E> nextPtr = current.getNext();
                        if (nextPtr != null) {
                            temp = nextPtr.getElement();
                            current.setNext(nextPtr.getNext());
                            num_nodes--;
                            if (nextPtr.getNext() == null) // last node is removed
                                tail = current;
                            return temp;
                        } else
                            throw new NoSuchElementException("No next node to remove");
                    } else { // if current is null, we want to remove head
                        if (head != null) {
                            temp = head.getElement();
                            head = head.getNext();
                            num_nodes--;
                            if (head == null)
                                tail = null;
                            return temp;
                        } else
                            throw new NoSuchElementException("No next node to remove");
                    }
                }

5. remove(ListNode<E> curr)

                // Remove item from list
                public E remove(E item) throws NoSuchElementException {
                    ListNode<E> current = head;
                    if (current == null) {
                        throw new NoSuchElementException("No node to remove");
                    }
                    if (current.getElement().equals(item)) {
                        return removeAfter(null);
                    }
                    while (current.getNext().getElement() != null) {
                        if (current.getNext().getElement().equals(item)) {
                            return removeAfter(current);
                        }
                        current = current.getNext();
                    }
                    throw new NoSuchElementException("No node to remove");
                }

* Search
1. getNodeAt(int index)

            // Return node in index passed in 
            public ListNode<E> getNodeAt(TailedLinkedList<E> tailedLinkedList, int position) {
            	ListNode<E> curr = head; //start off by pointing curr reference to head node
            	ListNode<E> temp = null;
            	
            	int i = 1;
            	
            	while (i < position) {
            		temp = curr;
            		curr = curr.next;
            		curr.prev = temp;
            		i++;
            	}
            	
            	return curr;
            	
            }

2. whereIs(String string) 

                    public int containsString(String string) {
                    	
                    	int count = 1;
                    	
                    	 for (ListNode<E> n = head; n != null; n = n.getNext()) {
                    		 if ( ((Card) n.getElement()).getName().equals(string) ){
                    			 return count;
                    		 }
                    	 count++;
                    	 }
                    	 
                    	 return -1;
                    		 
                    }

3. boolean contains(E item)

                // Return true if list contains item, otherwise return false.
                public boolean contains(E item) {
                    for (ListNode<E> n = head; n != null; n = n.getNext())
                        if (n.getElement().equals(item))
                            return true;

                    return false;
                }

* Special 
1. printList()

                        public void printList () {
                	
                	//System.out.println("Contents of " + toString());

                	
                	ListNode<E> current = head;
                	
                	while (current != null && current != tail) {
                		System.out.print(current.toString() + " ");
                		current = current.getNext();
                	}
                	
                
                	System.out.print(tail.toString());
                        }

2. Split list (using tortoise & hare pointers)

            public TailedLinkedList<E> splitList(TailedLinkedList<E> linkedList) {
            	
            	ListNode<E> curr = head;
            	
            	ListNode<E> slow = head;
            	
            	ListNode<E> fast = head;
            	
            	TailedLinkedList<E> newList = new TailedLinkedList<E>();
            	
            	if (curr == null || curr.next == null) {
            		return linkedList;
            	}
            	
            	while (fast != null)  {

            		fast = fast.next;
            	
            		if (fast != null && fast.next != null) {
            			slow = slow.next;
            			fast = fast.next;
            		}
            	}
            
            	linkedList.head = head;
            	linkedList.tail = slow;
            	newList.head = slow.next; 
            	linkedList.tail.next = null;
            	// do i need to set newList.tail?
            		
            	return newList;
            	
            }
            
            public void merge (TailedLinkedList<E> newList) {
            	ListNode<E> firstNext, firstCurr = head;
            	ListNode<E> secondNext, secondCurr = newList.head;
            	// Start at each lists head.
            	// Curr refers to iterator node 
            	
            	while (firstCurr != null && secondCurr != null) {
            		
            		// Save next pointers 
            		firstNext = firstCurr.next;
            		secondNext = secondCurr.next;
            		
            		// point second list node to first list node next and vice versa
            		firstCurr.setNext(secondCurr);
            		secondCurr.setNext(firstNext);
            		secondCurr.setPrevious(firstCurr);
            		
            		
            		if (firstNext == null) {

                		firstCurr.setNext(secondCurr);
                		secondCurr.setNext(null);
                		tail = secondCurr;
                	}
            		
            		// update current pointers for the next iteration
            		firstCurr = firstNext;
            		secondCurr = secondNext;
            		
            		//System.out.println(firstCurr + "firstcurr");
            		//System.out.println(secondCurr + "secondcurr");
            		

                	
            	}


3. pairWiseSwap. For example, if the linked list is 1->2->3->4->5 then the function should change it to 2->1->4->3->5, and if the linked list is 1->2->3->4->5->6 then the function should change it to 2->1->4->3->6->5. 

	    public void pairWiseSwap() {
	        ListNode<E> temp = head;
	 
	        /* Traverse only till there are atleast 2 nodes left */
	        while (temp != null && temp.next != null) {
	 
	            /* Swap the data */
	            E k = temp.element;
	            temp.element = temp.next.element;
	            temp.next.element = k;
	            temp = temp.next.next;
	         }
	    }

4. clone (deep clone)

	    // Creates a copy
	    public TailedLinkedList<E> copy(TailedLinkedList<E> original) {
	    	
	    	TailedLinkedList<E> newList = new TailedLinkedList<E>();
	    	ListNode<E> curr = head;
	    	
	    	while (curr != null) {
	    		ListNode<E> newNode = new ListNode<E> (curr.getElement());
	    		newList.addLast(newNode);
	    		curr = curr.next;
	    	}
	    	
		return newList;
	    }