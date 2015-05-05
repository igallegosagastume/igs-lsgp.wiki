#summary The jacomatt package

= The {{{jacomatt}}} package =

In this package you will find the classes related to the Jacobson & Matthews method for generating Latin squares.

Basically, it is composed by 3 main classes:
  * {{{IncidenceCube}}}
  * {{{IncidenceCubeWithDebugging}}}
  * {{{EfficientIncidenceCube}}}

The first is the most clear implementation, to understand J&M and implements the graphical generation {{{drawIncidenceCube()}}} in OpenGL. The second implements the step-by-step graphical generation. The third is the optimized version of the first, to generate Latin squares as fast as it is possible.

All three classes implement the method {{{shuffle()}}} to mix the incidence cube until it is randomly distributed. Also, they implement the method {{{toString()}}}, to see the internal structure of the incidence cube in 2D (as Latin squares), being it proper or improper. Last, the three classes implement also the method {{{writeToFile()}}}, that writes the LS into a text file.