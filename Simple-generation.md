### Simple generation with backtracking

The basic generation `basicImpl` package contains 3 different implementations for generating random Latin squares:

  * `SimpleGen`: sequential generation with backtracking for orders up to 30 approx.
  * Koscielny product of smaller Latin squares, to generate LSs up to order 256 (multiplying two LSs of orders 16)
  * Simple generation with random swapping