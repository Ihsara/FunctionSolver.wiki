# Writing a fraction header file 

##What have been done? 
Writing a fraction definition, basic mathematical operations within INT data type for both numerator and denominator.
mRoot is an addition mathematical function 'return a if n = a^k (a,n,k in N*) else NOT_FOUND`.
###Difficulties 
`#include "*.c"` file is a bad practice. Raise `"function redefinition"`.'#ifndef in "*.h" files solved this problem. 

`scanf` is not allowed to be used. Have to use `scanf_s` for security. 

`typedef struct` is much more convenient in this scenario than `struct`. 
##What could not be done? 
N/a
##What will be done 
write a framework for sqrt and cbrt as well. After that is the combination of `struct \frac{\sqrt}{INT}`, `struct frac{\cbrt}{INT}`, etc.

Write a function to check for INT root of a cubic function. Since INT is used as a data type, brute force could be an option but won't be the immediate answer for this problem. 

