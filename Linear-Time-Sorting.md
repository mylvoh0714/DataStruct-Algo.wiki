O Θ Ω
#### \<Background\>
Sorting based on **"Comparison"('<','>')**  
  => Decision Tree : Find lower_bound 2^h >= n!,  
     h = Ω(n*logn)
  
#### Counting Sort
  - No comparisons between elements
```c
for i = 0 to k
  C[i] = 0
for j = 1 to n
  C[A[j]] += 1
for i = 1 to k
  C[i] += C[i-1]
    
```

#### Radix Sort
  - Sorting digit by digit
  - Correctness of radix sort => Stable sort property
