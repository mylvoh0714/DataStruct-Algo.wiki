An amortized analysis is any strategy for analyzing a sequence of operations  
to show that the average cost per operation is small, even though a single operation  
within the sequence might be expensive.

Amortized Analysis : 분할상환분석  
 -> Complexity를 더 tight하게 구하는 것.  
 -> worst case analysis.

method
 - aggregate method : 그냥 정확하게 다 계산해서 구함
 - accounting method : 은행 accounting처럼 고정 잔고를 여유롭게 배치해 두고 분석. 마지막 시그마 계산할때 퉁칠수있는지를 봄.
 - potential method : 
