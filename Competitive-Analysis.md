**Online algorithm**  
 -> input data를 알고 있지 않음. 입력을 차례로 받아들이면서 처리하는 알고리즘(나중에 보면 optimal이 아닐 확률이 높음).  
 ex) caching algorithm(replacement policy),Tetris game  

**Offline algorithm**
 -> input data를 알고 있음. 즉, 한번에 optimal 한 solution을 제공 함.  

**Self-organizing lists**(LRU랑 비슷)  
 -> List L of n elements  
ACCESS(x) costs rankL(x) = distance of x from the head of L.  
 : Access를 하면 List의 접근 시간을 줄이기위해 맨 앞으로 당김 -> cost : 2*rankL(x)  

**Competitive analysis**  
CLRS Exercise 17-5..
