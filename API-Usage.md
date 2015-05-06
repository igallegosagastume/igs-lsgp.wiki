## Usage of the Package

### Simple Generation 

The basic usage of the API is as follows:

```java
    LatinSquare ls = new SimpleGen(n).genLS();
    try {
      ls.writeToFile("c:\\latinSquare.txt");
    } catch (Exception e) {
      System.out.println("Could not write to file");
    }
    System.out.println(ls);//prints LS in console
```

### Jacobson & Matthews method implementation

The basic use of the [jacomatt package](the jacomatt package) is as follows:

```java
    IncidenceCube ic = new IncidenceCube(256);

    //shuffle makes n^3 +/-1-moves
    int i = ic.shuffle();
		
    System.out.println("Iterations: "+i);
    System.out.println(ic);//prints the resulting Latin square to console
```

Alternatively, you can view the results in 3D, with the OpenGL drawing method:

```java
    IncidenceCube ic = new IncidenceCube(30);
    //shuffle makes n^3 +/-1-moves
    int i = ic.shuffle();
    ic.drawIncidenceCube();//draw the Incidence Cube in a new Window.
```

Key reference:
  * SPACE BAR: Makes a +-1-move
  * PAGE_UP:   Zoom-out
  * PAGE_DOWN: Zoom-in
  * ARROW KEY UP: Decrease rotational speed in x-axis
  * ARROW KEY DOWN: Increase rotational speed in x-axis
  * ARROW KEY LEFT: Decrease rotational speed in y-axis
  * ARROW KEY RIGHT: Increase rotational speed in y-axis
  * LETTER "A": Toggle show axis letters

### Efficient Generation

Or you can use de fast generation classes the following way:

```java
    EfficientIncidenceCube ic = new EfficientIncidenceCube(256);
    //shuffle makes n^3 +/-1-moves
    int i = ic.shuffle();      
    System.out.println("Iterations: "+i);
    System.out.println(ic);
```
To compute how fast this scheme is, you can call the following method in the Main class of the package jacomatt.main :

```java
    public static void computeICTimeForEfficientLS(int n) {
      long startTime = System.nanoTime();
      EfficientIncidenceCube ic = new EfficientIncidenceCube(n);
    
      //shuffle makes n^3 +/-1-moves
      int i = ic.shuffle();
      System.out.println("Iterations: "+i);
      long endTime = System.nanoTime();
      long duration = endTime - startTime;
      double secs = duration/1000000000d;
      System.out.println("LS generated in: "+secs+" seconds.");
      System.out.println(ic);
    } 
```

### Step by Step Generation

From the main method you can call `debugIncidenceCube(15)` for example; a new window will open and you can follow a step by step generation (by pressing the space bar key), from a initially cyclic cube.

```java
    public static void debugIncidenceCube(int n) {
      IncidenceCubeWithDebugging ic = new IncidenceCubeWithDebugging(n);
      ic.drawIncidenceCube();
    }
```

The key reference will be the same as above except for the space bar behaviour:

  * SPACE BAR: Makes half a +-1-move (first select subcube, then make a move)