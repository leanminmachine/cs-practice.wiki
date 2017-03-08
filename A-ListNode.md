        class ListNode<E> {
	protected E element;
	protected ListNode<E> next;
	protected ListNode<E> prev;

	// Constructors: Default
	public ListNode(E item) {
		element = item;
		next = null;
		prev = null;
	}

	// Constructors
	public ListNode(E item, ListNode<E> n, ListNode<E> p) {
		element = item;
		next = n;
		prev = p;
	}

	// Getters
	public E getElement() {
		return element;
	}

	public ListNode<E> getNext() {
		return next;
	}

	public ListNode<E> getPrev() {
		return prev;
	}

	// Setters
	public void setElement(E item) {
		this.element = item;
	}

	public void setNext(ListNode<E> item) {
		this.next = item;
	}

	public void setPrev(ListNode<E> item) {
		this.prev = item;
	}

	// Printing
	public String toString() {
		return element.toString();
	}

	// Enable Swapping
	public void swap(ListNode<E> other) {
		E curr = element;
		this.setElement(other.getElement());
		other.setElement(curr);
	}

        }