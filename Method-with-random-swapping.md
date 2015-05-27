In this method, when a collision ocurrs, the row is completed using the elements available in the row (possibly causing collisions in some columns). The row will have no repetitions, but some elements will be repeated in some columns with previous generated rows. The set "columns with repetitions" is created, indicating which columns have repetitions. Then, a process "fixRow()" is ran, that performs random swappings in this way:

```java
   repeat
     //take an index i from "columns with repetitions"
     //take another index j (i different from j)
     //swap i and j elements in current row (last generated)
     if (columnsWithRepetitions.size() is greater that before) {
       //swap again i and j (undoing the change)
     }
   until (columnsWithRepetitions.size()==0)

```