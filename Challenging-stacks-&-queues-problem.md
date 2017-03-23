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
In this challenge, you must implement a simple text editor. Initially, your editor contains an empty string, . You must perform  operations of the following  types:

append - Append string  to the end of .
delete - Delete the last  characters of .
print - Print the  character of .
undo - Undo the last (not previously undone) operation of type  or , reverting  to the state it was in prior to that operation.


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



Poisonous Plants
Each plant must contain less or equal amount of pesticide than the plant to it's left in order to survive. Maintain a stack where every element on the stack contains the following information about a plant:
the amount of pesticide contained in the plant
the number of days that have passed.
Initially, push  onto the stack, where  is the amount of pesticide contained in the -th plant.
Then iterate over the plants from left to right. Suppose that the -th plant is now being considered. If the stack isn't empty, pop the top element from the stack and compare it with .
If  is greater than this value, then the -th plant will die on the first day. So add  to the stack.
Otherwise, pop as long as the value in the top of the stack is greater than or equal to . Update the answer with the second integer of the pair pushed onto the stack. If the stack becomes empty then add  to the stack otherwise add .

Largest Rectangle

Balanced Brackets
Define {, (, and [ as opening brackets and }, ), and ] as closing brackets.
Whenever an opening bracket appears, we push it onto the stack. Whenever a closing bracket appears, we check if it matches the opening bracket at the top of the stack. If it does, we continue analyzing the string; we can infer that the string is not balanced, and we print NO. After processing the string completely and the stack is empty, the string is balanced, and we print YES. Else, we print NO.

    bool isOpen(char c)
    {
    if(c == '(' || c == '{' || c == '[')
        return true;
    return false;
    }

    bool isBalanced(char popped, char now)
    {
    if(popped == '(' && now ==')')
        return true;
    if(popped == '[' && now ==']')
        return true;
    if(popped == '{' && now =='}')
        return true;
    return false;
    }

    int main()
    {
    int t;
    cin>>t;
    while(t--)
    {
        stack<char> s;
        string str;
        cin>>str;
        int no = 0;
        for(int i = 0; i < str.length(); i++)
        {
            char now = str[i];
            if(isOpen(now))
                s.push(now);
            else
            {
                char popped;
                if(s.size() > 0)
                {
                    popped = s.top();
                    s.pop();
                }
                else
                {
                    no = 1;
                    break;
                }
                if(isBalanced(popped, now))
                    continue;
                else
                {
                    no = 1;
                    break;
                }
            }
        }
        if(s.size() != 0)
            no = 1;
        if(no)
            cout<<"NO\n";
        else
        {
            cout<<"YES\n";
        }
    }
    return 0;
    }



Equal Stacks
You have three stacks of cylinders where each cylinder has the same diameter, but they may vary in height. You can change the height of a stack by removing and discarding its topmost cylinder any number of times.

Find the maximum possible height of the stacks such that all of the stacks are exactly the same height. This means you must remove zero or more cylinders from the top of zero or more of the three stacks until they're all the same height, then print the height. The removals must be performed in such a way as to maximize the height.

Observe that the three stacks are not all the same height. To make all stacks of equal height, we remove the first cylinder from stacks  and , and then remove the top two cylinders from stack  (shown below).

![](https://s3.amazonaws.com/hr-challenge-images/21404/1465645312-e48f85c176-piles2.png)

> Start by calculating the initial height of each stack, marking the numbers of the topmost cylinders.
> If all three heights are equal, then you have your answer (i.e., the current height is the maximal height).
> If the heights are not equal, then remove the top cylinder from whichever stack is tallest.
> Now that one of the heights has changed, repeat the above steps until you have an answer.

      void solution() {
       int n1, n2, n3, h, sum1=0, sum2=0, sum3=0, d1, d2, d3;
       cin >> n1 >> n2 >> n3;

       for(int i=0; i<n1; i++) {
        cin>>arr1[i];
        sum1+=arr1[i];
       }
       d1 = 0;

       for(int i=0; i<n2; i++) {
        cin>>arr2[i];
        sum2+=arr2[i];
       }
       d2 = 0;

       for(int i=0; i<n3; i++) {
        cin>>arr3[i];
        sum3+=arr3[i];
       }
       d3 = 0;

        while(1) {
        if(d1 == n1 || d2 == n2 || d3 == n3) {
            h = 0;
            break;
        }

        if(sum1 == sum2 && sum2 == sum3) {
            h = sum1;
            break;
        }

        // If height op pile one is highest
        if(sum1 >= sum2 && sum1 >= sum3) {
            sum1 -= arr1[d1];
            d1++;
        }
        // If height op pile two is highest
        else if(sum2 >= sum1 && sum2>=sum3) {
           sum2 -= arr2[d2];
           d2++;
        }
        // If height op pile three is highest
        else if(sum3 >= sum2 && sum3 >= sum1) {
            sum3 -= arr3[d3];
            d3++;
        }
    }
    cout << h << endl;
    }

    int main () {
    solution();
    return 0;
    }
