Algorithm to detect stock span

> 1. Initialize span of day 1 as 1.
> 2. Put day 1 on to stack. 
> 3. For all days starting from day 2, repeat following steps. 
>    3.1 If price of stock on day at top of stack is less than price of stock on current day, Pop the index from stack. 
>    3.2 If price of stock on the day on top of stack is greater than price of stock on current day, calculate span as current day - day at top of stack. 
>    3.3 Push current day index on to stack.

![](http://2.bp.blogspot.com/-a8_GLFNDtZ0/VQDwy8lokLI/AAAAAAAABiw/BIrBRgANnVw/s1600/stock_span.png)

    /**
    * Created by Sangar on 24-08-2015.
    */
    public class StockSpanDemo {
    public static void main(String[] args){
        List<Integer> stockPriceList = new ArrayList<Integer>();
        stockPriceList.add(100);
        stockPriceList.add(60);
        stockPriceList.add(70);
        stockPriceList.add(65);
        stockPriceList.add(80);
        stockPriceList.add(85);
  
        List<Integer> stockSpanList = getStockSpan(stockPriceList);
        System.out.println(stockSpanList);
  
    }
    static List<Integer> getStockSpan(List<Integer> stockPriceList){
        List<Integer> stockSpanList = new ArrayList<Integer>();
  
        stockSpanList.add(0,1);
        Stack s = new Stack();
        s.push(0);
  
        for(int i=1; i<stockPriceList.size(); i++){
  
            while(!s.isEmpty() && 
                 stockPriceList.get(s.top())< stockPriceList.get(i)){
                s.pop();
            }
            stockSpanList.add(i, i-s.top());
  
            s.push(i);
        }
        return stockSpanList;
    }
    }


Text Editor
> Multi-Stack Implementation
> Maintain a stack representing string .
> For a type 1 query, perform a simple push on the stack.
> For a type 2 query, simply pop the top  characters of the stack and store the popped string.
> For a type 3 query, get the  character by indexing it into the stack.
> For a type 4 query, maintain another stack of queries and get the top of that stack (i.e., the value of the last query). If that query was of type 1, perform a type 2 query on the main stack, otherwise, perform a type 1 query on the main stack.


    public class Solution {
    private static String current;
    private static Deque<String> stack;
    
    public Solution() {
        current = "";
        stack = new ArrayDeque<String>();
        stack.push(current);
    }
    
    private void append(String w) {
        current += w;
        stack.push(current);
    }
    
    private void delete(int k) {
        current = current.substring(0, current.length() - k);
        stack.push(current);
    }

    private void print(int k) {
        System.out.println(current.charAt(k - 1));
    }
    
    private void undo() {
        stack.pop();
        current = stack.peek();
    }
    
    public static void main(String[] args) {
        Scanner scan = new Scanner(System.in);
        int n = scan.nextInt();
        Solution solution = new Solution();
        
        for(int i = 0; i < n; i++) {
            int q = scan.nextInt();
            switch(q) {
                case 1:
                    solution.append(scan.next());
                    break;
                case 2:
                    solution.delete(scan.nextInt());
                    break;
                case 3:
                    solution.print(scan.nextInt());
                    break;
                case 4:
                    solution.undo();
                    break;
                default:
                    System.err.println("Invalid operation: " + q);
                    break;
            }
        }
        scan.close();
    }
    }