# Performance

Below is a plot showing the code's performance using this set of initial conditions:

Left pressure = 1000, right pressure = 0.01

Left and right density = 1.0

Left and right velocity along the grid = 0.0

Left and right velocity perpencidular to the grid = 0.0

NOTE: Analytic solution created with the program here:
 https://github.com/cberard14/Python_SpecialRelativistic_RiemannCodes/blob/master/SR_Riemann_AnalyticSolution.py

**Above: pressure, middle: density, below: velocity along the grid. Horizontal axis is position along the grid.**

![](https://s15.postimg.org/tye8vho5n/hydrocppout_nosideflow.png)

This is a challenging problem, albeit less so than the second plot below. As can be seen, with relatively low resolution (~5,000 grid cells) we can closely approximate the structure of the analytic solution in cyan.

A more challenging problem:

Left pressure = 1000, right pressure = 0.01

Left and right density = 1.0

Left and right velocity along the grid = 0.0

Left and right velocity perpencidular to the grid = 0.99 (or 99% light speed - it is standard practice to normalize units such that the speed of light, c, is equal to 1.0)

**Above: velocity along the grid, below: velocity perpendicular to the grid. Horizontal axis is space along the grid.**

![](https://s4.postimg.org/pjob9ojp9/cpphydrocode.png)

This is a very challenging problem for the highly relativistic flow; as can be seen, our solution improves with resolution, and >15,000 particle cells are needed to closely match the analytic line (cyan). This is typical of this problem, and is what drove the parallelization with OpenMP -- soon to come is parallelization with MPI (message passing interface) so that multiple cores on distributed machines can be leveraged to solve this problem, and others, with significantly higher resolution.