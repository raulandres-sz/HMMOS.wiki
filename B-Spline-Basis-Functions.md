# Introduction

## Shortcomings of one polynomial or rational segment

* a high degree is required in order to satisfy a large number of constraints;
* a high degree is required to accurately fit some complex shapes;
* single-segment curves are not well-suited to interactive shape design;

 The solution is to use curves which are _piecewise polynomial_, or _piecewise rational_.  
Any of the standard polynomial forms can be used to represent piecewise polynomial,![](https://latex.codecogs.com/gif.latex?C_i%28u%29).  
 This makes it clear that storing and manipulating the individual polynomial segments of a piecewise polynomial curve is not the ideal method for handling such curve. First, redundant data must be stored; Second, for the Bezier form the continuity of ![](https://latex.codecogs.com/gif.latex?C%28u%29) depends on the positions of the control points, hence there is little flexibility in positioning control points while maintaining continuity. Third, determining the continuity of a curve requires computation.

## Relationship between continuity and basis function

 We want a curve representation of the form

![](https://latex.codecogs.com/gif.latex?C%28u%29%20%3D%20%5Csum_%7Bi%3D0%7D%5E%7Bn%7D%7Bf_i%28u%29%20P_i%7D)

where the ![](https://latex.codecogs.com/gif.latex?P_i) are _control points_, and the ![](https://latex.codecogs.com/gif.latex?%5C%7B%20f_i%28u%29%2C%20i%20%3D%200%2C%20...%20%2C%20n%20%5C%7D) are _piecewise polynomial functions_ forming a basis for the vector space of all piecewise polynomial functions of the desired degree and continuity (for a fixed breakpoint sequence, ![](https://latex.codecogs.com/gif.latex?U%20%3D%20%5C%7Bu_i%5C%7D%2C%200%20%5Cleq%20i%20%5Cleq%20m) ).  
Note that continuity is determined by the basis functions, hence the control points can be modified without altering the curve's continuity. Furthermore, the ![](https://latex.codecogs.com/gif.latex?%5C%7Bf_i%5C%7D) should have the 'usual' nice analytic properties.  
This ensures that the curves defined by this equation have nice geometric properties similar to Bezier curves, e.g., convex hull, variation diminishing, transformation invariance. Another important property that we seek in our basis functions is that of _local supprot_; this implies that each ![](https://latex.codecogs.com/gif.latex?f_i%28u%29) is nonzero only on a limited number of subintervals, not the entire domain, ![](https://latex.codecogs.com/gif.latex?%5C%5Bu_0%2C%20u_m%5C%5D). Since ![](https://latex.codecogs.com/gif.latex?P_i) is multiplied by ![](https://latex.codecogs.com/gif.latex?f_i%28u%29), moving ![](https://latex.codecogs.com/gif.latex?P_i) affects curve shape only on the subintervals, where ![](https://latex.codecogs.com/gif.latex?f_i%28u%29) is nonzero.


# Definition and Properties of B-spline Basis Functions

 There are a number of ways to define the B-spline basis functions and to prove their important properties, e.g., by divided differences of truncated power functions, by blossoming, and by a recurrence formula due to deBoor, Cox, and Mansfield. We use the recurrence formula, since it is the most useful for computer implementation.  
 Let ![](https://latex.codecogs.com/gif.latex?U%20%3D%20%5C%7Bu_0%2C%20...%20%2C%20u_m%5C%7D) be a nondecreasing sequence of real numbers, i.e., ![](https://latex.codecogs.com/gif.latex?u_i%20%5Cleq%20u_%7Bi&plus;1%7D%2C%20i%20%3D%200%2C%20...%20%2C%20m-1). The ![](https://latex.codecogs.com/gif.latex?u_i) are called _knots_, and ![](https://latex.codecogs.com/gif.latex?U) is the _knot vector_. The _i_ th  B-spline basis function of _p_-degree (_order p+1_), denoted by ![](https://latex.codecogs.com/gif.latex?N_%7Bi%2Cp%7D%28u%29), is defined as 

![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Baligned%7D%20N_%7Bi%2C%200%7D%28u%29%20%26%3D%20%5Cbegin%7Bcases%7D%201%20%26%20%5Cquad%20%5Ctext%7Bif%20%7D%20u_i%20%5Cleq%20u%20%3C%20u_%7Bi&plus;1%7D%5C%5C%200%20%26%20%5Cquad%20%5Ctext%7Botherwise%7D%20%5Cend%7Bcases%7D%5C%5C%20N_%7Bi%2C%20p%7D%28u%29%20%26%3D%20%5Cfrac%7Bu-u_i%7D%7Bu_%7Bi&plus;p%7D-u_i%7DN_%7Bi%2Cp-1%7D%28u%29%20&plus;%20%5Cfrac%7Bu_%7Bi&plus;p&plus;1%7D-u%7D%7Bu_%7Bi&plus;p&plus;1%7D-u_%7Bi&plus;1%7D%7DN_%7Bi&plus;1%2Cp-1%7D%28u%29%20%5Cend%7Baligned%7D)

Note that

* ![](https://latex.codecogs.com/gif.latex?N_%7Bi%2C0%7D%28u%29) is a step function, equal to zero everywhere except on the half-open interval ![](https://latex.codecogs.com/gif.latex?u%20%5Cin%20%5C%5Bu_i%2C%20u_%7Bi&plus;1%7D%5C%29);
* for ![](https://latex.codecogs.com/gif.latex?p%20%3E%200%2C%20N_%7Bi%2C%20p%7D%28u%29) is a linear combination of two (_p-1_)-degree basis functions;
* computation of a set of basis functions requires specification of a knot vector, _U_, and the degree, _p_;
* Equation of B-spline basis function can yield the quotient; we define this quotient to be zero;
* the ![](https://latex.codecogs.com/gif.latex?N_%7Bi%2C%20p%7D%28u%29) are piecewise polynomials, defined on the entire real line; generally only the interval ![](https://latex.codecogs.com/gif.latex?%5C%5Bu_0%2C%20u_m%5C%5D) is of interest;
* the half-open interval, ![](https://latex.codecogs.com/gif.latex?%5C%5Bu_i%2C%20u_%7Bi&plus;1%7D%5C%29), is called the _ith knot span_; it can have zero length, since knots need not be distinct;
* the computation of the _p_ th-degree functions generates a truncated triangular table

For brevity we often write ![](https://latex.codecogs.com/gif.latex?N_%7Bi%2Cp%7D) insted of ![](https://latex.codecogs.com/gif.latex?N_%7Bi%2Cp%7D%28u%29).
