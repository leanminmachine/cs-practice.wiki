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