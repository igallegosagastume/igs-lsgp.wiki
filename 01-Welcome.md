<p align="center">
<img src="http://s18.postimg.org/91kbfsxqh/30_11.png" alt="Mixed Incidence Cube"/>
</p>

<!--   ![Mixed Incidence Cube](http://s18.postimg.org/91kbfsxqh/30_11.png)   -->

# Welcome to igs-lsgp library !!

This project is a free library (see [Copyright notice](02-Copyright-notice)), a **Java** framework that address the problem of **generating random Latin Squares that are approximately uniformly distributed**. For example, [two implementations](07-The-jacomatt-package) of the Jacobson & Matthews' method: one that seeks efficiency and the other that presents the results and the generation process in a graphical form (using OpenGL). This graphical process is useful for educational purposes.

Apart from the J&M's implmentation, there are another methods I developed. Their efficiency is better than this version of J&M and the uniformity of the elements in the square is acceptable.

Other methods to solve the problem of generation of random Latin squares with various results are presented in the package:

* [Sequential iterative method with backtracking](03-Sequential-generation): slow and infeasible for orders greater than 30
* [Sequential generation with restarting row](03-Sequential-generation): useful for small orders (less than 30), and uniformly distributed
* [Koscielny product](04-Koscielny-product) of two LSs (very fast but not uniformly distributed)
* The [method with random-swapping](05-Method-with-random-swapping): The method is fast with a not uniform but acceptable distribution for orders greater than 30
* [Method with replacement graph](06-Method-with-replacement-graph): Very fast generation with a not uniform but acceptable distribution for orders greater than 30
* [McKay-Wormald](08-McKay-Wormald-generation): Method for generating Latin rectangles
* [Selvi's modified version of O'Carroll's algorithm](09-About-O'Carroll-and-Selvi-et.al.): A small note about these implementations

If you like to see more specific details about the methods here presented, you can download the papers on the subject I published from 2012 to 2016, you can go to my [professional blog](http://bluemontagsoftware.blogspot.com.ar/).