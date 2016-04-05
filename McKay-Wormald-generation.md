##McKay Wormald latin rectangle generation method
 
This method is under development, but it can be used already.

It implements the McKay-Wormald method for generating Latin Rectangles of k * n where k=O(n^(1/3)). The usage is like this:

```java
    //given n
    double cubicRoot = Math.pow(n, 1.0/3.0);
    int k = (int)cubicRoot+1;
    
    IRandomLatinSquareGenerator generator = new McKayLRGenerationMethod(k,n);

    ILatinSquare ls = generator.generateLS();

    System.out.println(ls);
```

That gives a ILatinSquare ls that is really a ILatinRectangle.