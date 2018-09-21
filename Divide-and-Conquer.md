O Θ Ω  

### < MergeSort >  
- Divide  : trivial  
- Conquer :   
- Combine : ★

### < QuickSort >  
Sorts "in place" (like insertion sort, but not like merge sort)  
  
- Divide : ★ aka. <b>Partition </b>  
<b>Fix</b> one element by one divide.(=<b>pivot</b> element)  
- Conquer :  
- Combine : 

### < Binary Search >  
- Divide  :  
- Conquer  :  
- Combine  :  

### < Powering a Number >  
T(n) = T(n/2) + Θ(1) => T(n) = Θ(log n)  

### < Fibonacci >   
Naive recursion : Ω( x^n ) where x = (1 + root(n)^2 )
--> Bottom-up

### < Matrix multiplication >  
Naive : n^4 -> n^3(memoization)  
--> n x n matrix = 2 x 2 matrix of (n/2)x(n/2) submatrices  
    T(n) = 8*(T/2) + Θ(n^2), by master method : Still O(n^3)  
  
--> Strassen's idea  
Multiply 
T(n) = 7*T(n/2) + Θ(n^2), by master method : case1 => T(n) = Θ(n^log7)
 