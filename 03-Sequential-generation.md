### Introduction

The `seqgen` package contains 4 different implementations for generating random Latin squares. Its methods will be called `SeqGen`, because they fill the matrix in sequential order, from left to right in each row and completing rows from top to bottom. This is simplest method possible, as you would do it with a pencil an a piece of paper. All the 4 method extend class `AbstractSequentialGenerator`, which provides the default functionality of the method generateLS():

  * SeqGenWithBacktracking: sequential generation with backtracking for orders up to 30 approx.
  * SeqGenWithRestartingRow: when a conflict is encountered, the generation of the row begins again (with no track of failed attempts)
  * SeqGenWithRandomSwapping: it completes all the current row and then fixes it by means of random swapping of elements in the row
  * SeqGenWithReplacementGraph: it differs from the previous in the conflict resolution strategy

### Sequential Generation With Backtracking

This method provides a way to generate small Latin Squares up to order 30 approximately. The generation goes by rows sequentially avoiding repetitions with previous rows by means of backtracking. In each step, a random number between 1 and n (order of the LS) is chosen from the "available in column and current row". When a conflict occurs (the intersection between the available in row and column is empty) the last symbol is added to a collection of forbidden symbols for that position and the algorithm tries with another symbol.

The number of conflicts increases exponentially as the order of the generated LS is incremented. The method itself is not useful for cryptographic applications but is the basis of the other two developed algorithms in this section.

See more on this page: [Sequential iterative method with backtracking](03-Sequential-generation).

### Sequential Generation With Restarting Row

When completing a row from left to right, if a conflict occurs, the entire row is erased and the process begins again for that row. The generated LSs are uniformly distributed, but the probability of terminating a row increases exponentially as the order n of the LS grows. For that reason, this method is only useful for minor orders, like for example up to 30.

See more on this page: [Sequential generation with restarting row](03-Sequential-generation).

### Sequential Generation With Random Swapping

This method fills the square by rows and columns sequentially, but without avoiding conflicts: the rows are generated trying not to repeat symbols, but when the repetition is inevitable, the repeated symbol (taken from available in the row) is written anyway, allowing conflicts temporarily. When a row is completed, if there are any conflicts, the method `fixRow()` makes a sequence of random swappings until the row has no conflicts. The swappings are as follows: the algorithm takes a column with a conflict and another (different from the previous one) randomly (equiprobably among the other columns) and makes the swap. If the number of total conflicts is incremented, the swap is made again (undoing the change). This simple procedure converges very fast into a row without conflicts.

The efficiency and uniformity of the results is acceptable. It finishes in n^3 steps and the generated LSs are approximately uniformly distributed. For more on this method go to [method with random-swapping](05-Method-with-random-swapping).

### Sequential Generation With Replacement Graph

This method fills the square by rows and columns sequentially, but when a conflict occurs (no more possibilities on current row) the method selects a previous inserted element (in the current row) and makes a chain of replacements until that element is freed; this way the method allows for the continuation of the generation. For more on this method see [Method with replacement graph](06-Method-with-replacement-graph).