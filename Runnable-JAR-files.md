As an entry point to every implementation in the igs-lsgp package, you can generate runnable JAR files from any of the `Main` classes. The usage of the JAR is for example, from the `Main` class of the `jacomatt` Java package:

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

![Initial Latin square](https://lh3.googleusercontent.com/sCNc-xPijzjBvri6yeUShBwgC-1vVtuibC7N92M94D6e67HGfPdoUAgsUsNDHAE_Jw3m=s156)

Pressing the space bar, a +/- 1 move is made:

![Intermediate Latin square](https://lh3.googleusercontent.com/gAs6qNZ10stWmOpVL_rLvxkO97cvczJ7fx5LpAhyhegpSC67Nn0cIcNgM-tAKaAcNHxT=s86)

Resulting in a shuffled LS:

![Final Latin square](https://lh3.googleusercontent.com/gutjbw2et5HFm9lBPozZqURnMCWvnHlLE6vgGkslNR63KdvVt08fR99yR9FM_xq5hPKoi7s=s88)

For the `basicImpl` package:

    C:\Users\igallego\igs-lsgp>java -jar basicGen.jar
    
    Usage: <method> <LS order> [write <path>]
    Where <method> ::= simple | product | swapping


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


