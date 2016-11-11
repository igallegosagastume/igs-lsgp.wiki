<p align="center">
<img src="http://s18.postimg.org/91kbfsxqh/30_11.png" alt="Mixed Incidence Cube"/>
</p>

<!--   ![Mixed Incidence Cube](http://s18.postimg.org/91kbfsxqh/30_11.png)   -->


#Welcome to igs-lsgp (*) !!

Within this project, you will find a bunch of **Java** methods that address the problem of **generating random Latin Squares that are approximately uniformly distributed**. For example, [two implementations](the-jacomatt-package) of the Jacobson & Matthews' method: one that seeks efficiency and the other that presents the results and the generation process in a graphical form (using OpenGL). This graphical process is useful for educational purposes.

Apart from the J&M's implmentation, there are another methods I developed. Their efficiency is better than this version of J&M and the uniformity of the elements in the square is acceptable.

Other attempts to solve the problem of generation of random Latin squares with various results are presented in the package:

* [Simple iterative method](Simple generation) with backtracking (slow and infeasible for orders greater than 30)
* Koscielny product of two LSs (very fast but not uniformly distributed)
* Simple generation with restarting row: useful for small orders (less than 30), and uniformly distributed
* Various swapping methods: Simple generation with swapping, cycle-swapping (deprecated)
* The [method with random-swapping](Method with random swapping): The method is fast with a not uniform but acceptable distribution for orders greater than 30
* [Method with replacement graph](Method with replacement graph): Very fast generation with a not uniform but acceptable distribution for orders greater than 30
* Selvi's modified version of O'Carroll's algorithm

(*) igs-lsgp stands for "Ignacio Gallego Sagastume's Latin Square-Generation Package"