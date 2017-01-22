In this page, we will cover:

1) Why should I use tlmbht?

2) What can I solve with it?

# 1) Why should I use tlmbht?

The TLM method is a numerical method used to solve partial differential equations. It is based on using transmission-lines and circuit elements to represent the geometry of a problem. Then, the solution of the electrical circuit is equivalent to the solution of the partial differential equation. The transformation from the real problem to its electrical circuit equivalent provides advantages for the TLM, which are, in general:
    
a) Stable calculation when solving problems in the time-domain.

b) Fast calculations because the solutions are obtained using matrix multiplications (instead of inverting matrices as some numerical methods do).

c) Accurate results.

Git it a try. Download now the software for free (see how [here](https://github.com/hugomilan/tlmbht/blob/master/README.md)) and go to the [validation and tutorial](https://github.com/hugomilan/tlmbht/wiki/Validation-and-Tutorial) to see how fast and accurate the TLM can be.

# 2) What can I solve with it?

You can solve:

1) Heat transfer in 1D, 2D, and 3D.

2) Bio-heat transfer in 1D, 2D, and 3D.

3) Diffusion in 1D, 2D, and 3D.

The numerical solution is based on a mesh of geometrical elements (or control volumes) that can be created using the [Gmsh software](http://www.gmsh.info). The geometrical elements currently supported are based on my research on TLM (see the reference file for citation to the original papers) and are:

1) One-dimension.

 1.1) Line in Cartesian coordinates.
 
2) Two-dimensions.

 2.1) Triangle in Cartesian coordinates.
 
3) Three-dimensions.

 3.1) Tetrahedron in Cartesian coordinates.

