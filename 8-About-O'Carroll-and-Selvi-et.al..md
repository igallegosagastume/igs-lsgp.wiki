### Introduction

In 1963, O'Carroll developed an algorithm for generation of random Latin squares. However, the method would fail for some cases. The distribution was uniform and the performace very good (O(n^3) approximately).

In 2014, Selvi et.al. provided a modified version of O'Carroll's method, that added backtracking to explore other paths of the solution.

In the igs-lsgp library, the O'Carroll's and Selvi's methods were implemented, together with a method of my own, that improves Selvi's algorithm.

