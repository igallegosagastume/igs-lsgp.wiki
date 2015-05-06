### Introduction

The basic generation `basicImpl` package contains 3 different implementations for generating random Latin squares:

  * Simple generation with backtracking: sequential generation with backtracking for orders up to 30 approx.
  * Koscielny product of smaller Latin squares: to generate LSs up to order 256 (multiplying two LSs of orders 16)
  * Simple generation with random swapping

### Simple generation with backtracking

Implemented in the class `SimpleGen`, this method provides a way to generate small Latin Squares up to order 30 approximately. The generation goes by rows sequentially avoiding repetitions with previous rows by means of backtracking. In each step a random number between 1 and n (order of the LS) is chosen from the available in column and current row. When a collission occurs (the intersection between the available in row and column is empty) the last symbol is added to a collection of forbiden symbols for that position and the algorithm tries with another symbol.

The number of collissions increases exponentially as the order of the generated LS is incremented. The method itself is not useful for cryptographic applications, but is the basis of the other two developed algorithms in this section.

### Koscielny product of two smaller LSs

### Simple generation with random swapping