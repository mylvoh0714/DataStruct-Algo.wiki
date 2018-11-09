An **amortized analysis** is any strategy for analyzing a sequence of operations  
to show that the average cost per operation is small, even though a single operation  
within the sequence might be expensive.  
 ex) Dynamic tables (if table is full -> doubling!)  

**Amortized Analysis : 분할상환분석**  
 -> Complexity를 더 tight하게 구하는 것.  
 -> worst case analysis.

**method**
 - aggregate method : 그냥 정확하게 다 계산해서 구함
 - accounting method : 은행 accounting처럼 고정 잔고를 여유롭게 배치해 두고 분석.(저축) 마지막 시그마 계산할때 퉁칠수있는지를 봄.
 - **★potential method** : account를 potential energy로 사용, potential function을 정의.  
  
**accounting method vs potential method**   
 -> 유사하긴한데 계산의 편의 때문에 potential이 더 좋은듯?  

**Understanding potentials**  
 -> 수식이 너무많아 책으로...  




