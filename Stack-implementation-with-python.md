# Functions are associated with stack
* push(x): it is used to insert the element 'x' at the end of stack
* pop(): it is used to remove the topmost /last element of the stack
* size(): gives us the size or the length of the stack
* top(): gives reference of last element present in stack
* empty(): returns true for an empty stack

For function time complexity is constant O(1)

Several ways of implementation stack in python 
1. list
2. collection dequeue
3. Queue LifoQueue

#### Implementation using list
list in python can be used as stack
append() - it is used to insert the element
pop()- it is used to remove last element

please have a look at code by stacklistimp.py  

### implementation stack by using dque 
In this case we need to import dque  from collections
dque is faster than list

### Implementation using queue:
* queue module contains the LIFO queue
* It is having some additional function and works same as stack
* get() function is used to remove the element
* put() function is used to add element in to stack

1. get() - it is used to remove the element from the queue
2. maximize() - used to put the maximum number of item allowed in queue
3. empty()- it returns true, when queue is empty else false
4. full() - when queue is full returns true
5. put(x) - it is used to insert x in queue
6. qsize() - gives the size of a queue

for that need to  from queue import LifoQueue

Advantages of Stack:
* Maintain data in LIFO manner
* Last element is readily available for use
* All operations of O(1) complexity

Disadvantages:
* Manipulation is restricted to the top of stack
* Its not much flexible




* 


 


