### Generator interface

As an entry point to every implementation in the igs-lsgp package, you can generate runnable JAR files from any of the `Main` classes. For example, the class `GeneratorJar` provides an access for all the generators in the framework:

    C:\Users\igallego\Blue Montag Software>java -jar generator.jar
    ________________________________________________________________________________
    igs-lsgp (Ignacio Gallego Sagastume's Latin Square generation package).
    © 2014-2016 by Mg. Ignacio Gallego Sagastume.
    ________________________________________________________________________________
    Usage: <method> <order> [WRITE <path> | REPEAT <times> [VERBOSE <TRUE|FALSE> ] ]
    
    Where <method> ::= back       |
                       product    |
                       swapping   |
                       restart    |
                       graph      |
                       jm         |
                       mckay      |
                       ocarrollr  |
                       selvi
    ________________________________________________________________________________

Here, the option "ocarrollr" is "O'Carroll with restart", and "selvi" is "O'Carroll with backtracking".

As an example on how to use the random-swapping method to generate a LS of order 10, consider the following console I/O:

    C:\Users\igallego\Blue Montag Software>java -jar generator.jar swapping 10 write c:\ls.txt
    
    Latin square of order 10:
    6   1   0   8   4   2   7   5   9   3
    0   6   7   4   8   1   3   2   5   9
    9   3   5   1   0   4   6   8   7   2
    2   5   3   6   9   8   1   7   4   0
    7   2   8   0   3   9   5   1   6   4
    4   8   9   5   1   6   2   3   0   7
    3   7   1   9   6   5   0   4   2   8
    5   0   6   7   2   3   4   9   8   1
    8   4   2   3   7   0   9   6   1   5
    1   9   4   2   5   7   8   0   3   6

    LS written to path: c:\ls.txt
    LS generated in: 0.830639125 seconds. Generation method: Random swapping.

### Jacobson & Matthews executable jar

If you execute the `JacoMattJar` class of the `jacomatt` Java package:

    C:\Users\igallego\igs-lsgp>java -jar jacomatt64.jar
    
    Available options are:
    debug   ic        <LS order>                 |
    debug   shuffle   <LS order>                 |
    draw    ic        <LS order>                 |
    draw    shuffle   <LS order>                 |
    compute ic        <LS order> [write <path>]  |
    compute efficient <LS order> [write <path>]
    ----------------------------------------------
    Example 1: debug ic 25
    Example 2: compute efficient 256

Using the first example:

    C:\Users\igallego\igs-lsgp>java -jar jacomatt64.jar debug ic 25

will open a window with an incidence cube of J&M's implementation ready to be shuffled. Use the keyboard keys specified in [Usage](API usage) section to rotate, zoom and make +/- 1 moves on the square.

![Initial Latin square](http://i.imgur.com/T1XvDpU.png)

Pressing the space bar, a +/- 1 move is made:

![Intermediate Latin square](http://i.imgur.com/map4wVM.png)

Resulting in a shuffled LS:

![Final Latin square](http://i.imgur.com/tFPpaCU.png)

### Statistical tests

There are also two statistic tests that run on the Random-Swapping algorithm and over Jacobson & Matthews: the Kolmogorov-Smirnov and Chi-Square tests. You can run any test indicating the number of generations (very large number compared to L(n), the number of different LSs of order n) and the order of the generated LSs (4 or 5).

For the Kolmogorov-Smirnov test class:

    C:\Users\igallego\igs-lsgp>java -jar KSTest.jar
    
    Usage: [ RS | JM ] <generations> <LS order>
    Example 1: RS 1000000 4
    Example 2: JM 10000000 5

For the Chi-Square test class:

    C:\Users\igallego\igs-lsgp>java -jar Chi2Test.jar
    
    Usage: [ RS | JM ] <generations> <LS order>
    Example 1: RS 1000000 4
    Example 2: JM 10000000 5