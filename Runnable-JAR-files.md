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

