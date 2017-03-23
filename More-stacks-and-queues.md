
Given an unsorted array of integers, design algorithm to transform the array such that the 
integers are replaced by the nearest bigger integer on their right. If there is no bigger integer
on its right, the integer remains the same. For example, the following array of integers
 
2	1	4	5	3	6	7	9	4	8
will become
 
4	4	5	6	6	7	9	9	8	8
your algorithm should have O(n) complexity. You can use one
data structure to help in the algorithm.


> The idea is to traverse the unsorted array of integers from the end. In the process, maintain a stack of previous elements where elements are stored in ascending order from the top to bottom
> For each element in the array, pop() elements from the stack whenever peek() is smaller than the current element. 
> If eventually stack is not empty, store current element in a temporary variable
> Replace the current element with the peek() element
> Push current element into the stack (for both cases)
> Repeat until each element is traversed


public class SortBigArray {
            public static void main(String[] args) {
                
                Stack<Integer> sorting = new Stack<Integer>();
                //pre-cond: shouldn 't be empty
                Scanner sc = new Scanner(System.in);

                while(sc.hasNext()) {
                    sorting.push(sc.nextInt());
                }
                /*for (int i=0; i<10; i++) {
                    sorting.push(sc.nextInt());
                }*/
                
                Stack<Integer> transfer = new Stack<Integer>();
                //so that it can be referenced
                
                Integer store = sorting.pop();
                transfer.push(store);
                Integer prev = new Integer(0);
                //Integer store = first;
                while (!sorting.empty()) {
                    Integer next = sorting.peek();
                    if (next < store) { //if  it's smaller than the stored value
                      if (next > prev) { //so that it knows to find the bigger value 
                        transfer.push(store);                
                        store = next;
                        prev = sorting.pop();
                      }
                      else {
                        transfer.push(prev);  //if not prev is alr bigger so take that
                        store = prev; //store the big next number
                        prev = sorting.pop();
                      }
                    }
                      
                    else { //if the value is bigger than it's before one already
                        transfer.push(next);
                        sorting.pop();
                        store = next;
                        prev = next;
                        //System.out.println(store);
                    }
                }
                System.out.println(print(transfer));
            }
            private static String print(Stack<Integer> show) {
                String ans = "";
                while (!show.empty()) {
                    ans+= " " + Integer.toString(show.pop());
                }
                return (ans.substring(1));
            }
        }
          

        // sorted & output array can be read in automatically using a scanner
        // sentinel can also be added automatically
        int[] sorted = { 1, 2, 3, 4, 5, 6, 100 }, // add a sentinel add the back (must be larger than last element)
               output = { 1, 5, 4, 6, 2, 3 };
        int sortedIndex = 0, outputIndex = 0;
        StringBuilder orderStr = new StringBuilder();
        LinkedList <Integer> stack = new LinkedList <Integer> ();

        while(outputIndex != output.length) {
            if(output[outputIndex] >= sorted[sortedIndex]) {
                stack.push(sorted[sortedIndex]);
                orderStr.append('S');
                sortedIndex++;
            }
            else if(output[outputIndex] < sorted[sortedIndex]) {
                int popped = stack.pop();
                orderStr.append('X');

                if(popped != output[outputIndex]) {
                    orderStr = orderStr.delete(0, orderStr.length()); // return ""
                    break;
                }
                outputIndex++;
            }
        }

        System.out.println(orderStr);



Consider an empty stack of integers.Let the numbers 1,2,3,4,5,6 be pushed on to this stack only in the order they appeared from left to right.Let S indicates a push and X indicate a pop operation.Can they be permuted into the order 325641(output) and order 154623?(if a permutation is possible give the order of operations.

For example, to obtain the output 654321, the order string is 
SSSSSSXXXXXX

        // sorted & output array can be read in automatically using a scanner
        // sentinel can also be added automatically
        int[] sorted = { 1, 2, 3, 4, 5, 6, 100 }, // add a sentinel add the back (must be larger than last element)
               output = { 1, 5, 4, 6, 2, 3 };
        int sortedIndex = 0, outputIndex = 0;
        StringBuilder orderStr = new StringBuilder();
        LinkedList <Integer> stack = new LinkedList <Integer> ();

        while(outputIndex != output.length) {
            if(output[outputIndex] >= sorted[sortedIndex]) {
                stack.push(sorted[sortedIndex]);
                orderStr.append('S');
                sortedIndex++;
            }
            else if(output[outputIndex] < sorted[sortedIndex]) {
                int popped = stack.pop();
                orderStr.append('X');

                if(popped != output[outputIndex]) {
                    orderStr = orderStr.delete(0, orderStr.length()); // return ""
                    break;
                }
                outputIndex++;
            }
        }

        System.out.println(orderStr);