Welcome to the "Ignacio Gallego Sagastume's Latin Square Generation Package" (**igs-lsgp** for short).

Within this project, you will find a bunch of methods that address the problem of generating random Latin Squares that are approximately uniformly distributed. For example, [two implementations](the-jacomatt-package) of the Jacobson & Matthews' method: one that seeks efficiency and the other that presents the results and the generation process in a graphical form (using OpenGL). This graphical process is useful for educational purposes.

Apart from the J&M's implmentation, there is another method I have developed that I called "[simple generation with random swapping](ggg)". Its efficiency is very good and the uniformity of the elements in the square is acceptable.

Other attempts to solve the problem of generation of random Latin squares with various results are presented in the package:

* [Simple iterative method](Simple generation) with backtracking (slow)
* Koscielny product of two LSs (not uniformly distributed)
* Various swapping methods: cycle-swapping (can loop forever), etc.
