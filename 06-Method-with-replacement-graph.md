In this method, when a conflict ocurrs at row-column (r,c), the algorithm seeks to free an element from the current row, that is also available in column c. It constructs a graph of possible replacement for every position in the row (per column). A chain of replacements take place until the selected element is freed and there are no repetitions in the row. Example:


```java
             avail. in col 5=[1,2,3,5]
   3 1 5 2 0 4
   2 3 4 1 5 0
   4 5 2 3 1      avail. in row=[0]
```

Graph of possible replacements by position:

```java
    0   --> [0,1,5]
    1   --> [0,2,4]
    2   --> [0,1,3]
    3   --> [0,4,5]
    4   --> [2,3,4]
    5   --> [1,2,3,5]
```

The first chosen element is 2 (randomly chosen from the set avail in col. 5). Then, the 2 element is replace by another symbol available in that position (1):

```java
   3 1 5 2 0 4
   2 3 4 1 5 0
   4 5 1 3 1      avail. in row=[0,2]
       X
```

Now, to eliminate the repetition, the procedure continues from the first 1, and takes another available at random:

```java
   3 1 5 2 0 4
   2 3 4 1 5 0
   4 5 1 3 3      avail. in row=[0,2]
           X
```

The first 3 is replaced by 0:

```java
   3 1 5 2 0 4
   2 3 4 1 5 0
   4 5 1 0 3      avail. in row=[2]
         X
```

Now, the first element (2) is available in the row, and there are no repetitions. So, the generation can proceed:

```java
   3 1 5 2 0 4
   2 3 4 1 5 0
   4 5 1 0 3 2
```

The method is the fastest, but it is not uniform. However, all possible LSs are reachable (some more often than others) and the distribution could be accepted under certain conditions.
