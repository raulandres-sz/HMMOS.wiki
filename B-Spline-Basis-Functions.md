# Introduction

## Shortcomings of one polynomial or rational segment

* a high degree is required in order to satisfy a large number of constraints;
* a high degree is required to accurately fit some complex shapes;
* single-segment curves are not well-suited to interactive shape design;

 The solution is to use curves which are _piecewise polynomial_, or _piecewise rational_.  
Any of the standard polynomial forms can be used to represent piecewise polynomial,![](https://latex.codecogs.com/gif.latex?C_i%28u%29).  
 This makes it clear that storing and manipulating the individual polynomial segments of a piecewise polynomial curve is not the ideal method for handling such curve. First, redundant data must be stored; Second, for the Bezier form the continuity of ![](https://latex.codecogs.com/gif.latex?C%28u%29) depends on the positions of the control points, hence there is little flexibility in positioning control points while maintaining continuity. Third, determining the continuity of a curve requires computation.

 We want a curve representation of the form

![](https://latex.codecogs.com/gif.latex?C%28u%29%20%3D%20%5Csum_%7Bi%3D0%7D%5E%7Bn%7D%7Bf_i%28u%29%20P_i%7D)

where the ![](https://latex.codecogs.com/gif.latex?P_i) are _control points_, and the ![](https://latex.codecogs.com/gif.latex?%5C%7B%20f_i%28u%29%2C%20i%20%3D%200%2C%20...%20%2C%20n%20%5C%7D) are _piecewise polynomial functions_ forming a basis for the vector space of all piecewise polynomial functions of the desired degree and continuity (for a fixed breakpoint sequence, ![](https://latex.codecogs.com/gif.latex?U%20%3D%20%5C%7Bu_i%5C%7D%2C%200%20%5Cleq%20i%20%5Cleq%20m) ).  
Note that continuity is determined by the basis functions, hence the control points can be modified without altering the curve's continuity. Furthermore, the ![](https://latex.codecogs.com/gif.latex?%5C%7Bf_i%5C%7D) should have the 'usual' nice analytic properties.  
This ensures that the curves defined by this equation have nice geometric properties similar to Bezier curves, e.g., convex hull, variation diminishing, transformation invariance. Another important property that we seek in our basis functions is that of _local supprot_; this implies that each ![](https://latex.codecogs.com/gif.latex?f_i%28u%29) is nonzero only on a limited number of subintervals, not the entire domain, ![](https://latex.codecogs.com/gif.latex?%5C%5Bu_0%2C%20u_m%5C%5D). Since ![](https://latex.codecogs.com/gif.latex?P_i) is multiplied by ![](https://latex.codecogs.com/gif.latex?f_i%28u%29), moving ![](https://latex.codecogs.com/gif.latex?P_i) affects curve shape only on the subintervals, where ![](https://latex.codecogs.com/gif.latex?f_i%28u%29) is nonzero.