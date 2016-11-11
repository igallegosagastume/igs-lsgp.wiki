This method was developed by me, in my Master thesis work in 2015.

In this method, when a collision ocurrs, the row is completed using the elements available in the row (possibly causing collisions in some columns). The row will have no repetitions, but some elements will be repeated in some columns (with previous generated rows and the current row). The set "columnsWithRepetitions" is created, indicating which columns have repetitions. Then, a process "fixRow()" is run, that performs random swappings in this way:

```java
   repeat
     //take an index i at random from "columnsWithRepetitions"
     //take another index j at random (i different from j)
     //swap i and j elements in current row (last generated)
     if (columnsWithRepetitions.size() is greater than before) {
       //swap again elements i and j (undoing the change)
     }
   until (columnsWithRepetitions.size()==0)

```

This simple procedure converges rapidly to a row without repetitions. The algorithm can be used to generate random latin squares up to order 256. The method, however, is not uniform, but with an acceptable distribution.