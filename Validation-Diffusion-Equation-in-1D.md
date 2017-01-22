Here, I will walk you through in how to use the TLM method to solve the Diffusion equation in 1D with the element Line and we will also validated the tlmbht predictions using an analytical solution.

Everything you need is available in the folder /validation/generalDiffusion/1D/LineNode. This folder was downloaded when you download the source files. If you did not download the source files, you can download it from [here](https://github.com/hugomilan/tlmbht/tree/master/validation/generalDiffusion/1D/LineNode). If you do not want to, you do not need to download or install anything--all the relevant outputs will be shown here. If you want to download tlmbht, go to [releases](https://github.com/hugomilan/tlmbht/releases) and get the most update version of tlmbht.

We will follow the 5 steps [showed here](https://github.com/hugomilan/tlmbht/wiki).

### 1) Create the geometry of the problem.

We will consider a simple one-dimensional problem that has analytical solution. In this problem, we will consider the diffusion of a concentration and we will include a source of concentration and two constant concentration boundary conditions. The problem geometry is shown below.

![Geometry of the problem](https://github.com/hugomilan/tlmbht/blob/master/src/miscellaneous/images/1D_Line_Diffusion_Problem.png "Geometry of the problem")

We assume that there is no flux of concentration through the sides of the problems, that the core (C<sub>C</sub>) and the surface (C<sub>S</sub>) are at fixed concentrations. With these simplifications, our problem geometry is shown below.

![Geometry of the problem simplified to 1D](https://github.com/hugomilan/tlmbht/blob/master/src/miscellaneous/images/1D_Line_Diffusion_Problem_Simplified.png "Geometry of the problem simplified to 1D")

Now that we defined the problem, we need to draw the problem geometry using a format that tlmbht knows how to read. This was already done for you. The geometry of the problem was created using [gmsh](http://www.gmsh.info). The script file is line_2BC.geo. Note in the script file that we choose different sizes for the points (the last value in the Points' line). This will make a mesh of line elements that differ in size. You can also see in the script file that we put 'Physical tags' in the Line geometry and in the Points. We did this so that we can tell tlmbht which tag is for a material (number 10) and which tag is for boundary (number 20 and 21).

![Geometry of the problem draw in gmsh](https://github.com/hugomilan/tlmbht/blob/master/src/miscellaneous/images/1D_Line_Geometry.png "Geometry of the problem draw in gmsh")

Now we are ready to create the mesh.

### 2) Create the mesh of the problem.

The mesh was easily created using gmsh/Mesh/1D. The mesh file (already converted to tlmbht native mesh format) is line_2BC.tbn It contains 48 points (vertices) and 47 line segments (elements). You can also see that the line segments are shorter (the mesh is denser) near the point that we set a smaller size for the point.

![Line mesh of the problem geometry](https://github.com/hugomilan/tlmbht/blob/master/src/miscellaneous/images/1D_Line_Mesh.png "Line mesh of the problem geometry")

Now we are ready to create the description of the problem

### 3) Create the description of the problem.

The description of the problem is in the file cdiff1Li.tlm. The script file is a text file. In particular, this script is long because you will see explanations in how to use it along with all the available options. I would like to emphasis only two headers, which you are more likely to change if you want to test different inputs with this script latter: Material and Boundary.

In the Material header, you set the values of the material variables, such as diffusivity. After you finish this tutorial, try to change the value of the 'source' and observe what happens with the concentration profile of the solution.

In the Boundary header, you set what boundary that tag is and its values. After finishing this tutorial, you may try different values for the boundary conditions or even different boundaries (such as convection and flux). See the Equation header for how to use other boundary types.

If you want more information in how to configure the case file, go to [How to configure a case file.](https://github.com/hugomilan/tlmbht/wiki/How-to-configure-a-case-file)

### 4) Solve the problem.

If you have the tlmbht binary in your path environment, simply type `tlmbht cdiff1Li.tlm`. If you don't have it in your path environment, you may copy the binary to the folder /validation/generalDiffusion/1D/LineNode/ and then type `./tlmbht cdiff1Li.tlm`. In some seconds, the calculation will be done.

If you want to see what is going on internally, you may run tlmbht with --verbose. If you want to see how long does it take to run tlmbht, you may run it with --timing. The command to run with both is simply `tlmbht cdiff1Li.tlm --verbose --timing`.

Now we are ready to visualize the output and compare what the TLM predictions with an analytical prediction.

### 5) Visualize the output.

After you have run tlmbht, it created the output file cdiff1Li.m. In this tutorial, you do not need to worry about this file. We will run a script that automatically loads the data into Octave/Matlab. The script is the file vdiff1Li.m, which calls the analytical solver function D1_HEAT_f.m.

This part should be as simple as opening vdiff1Li.m in Octave/Matlab and running it (press key F5). It will show you two plots and textual information. The figure below shows the two plots and part of the textual information. Concentration is shown in the left figure and flux is shown on the right figure. The analytical predictions are shown in blue, the tlmbht predictions are shown in red, and the green shows the difference of the calculated fluxes. In the concentration plots, asterisks represent concentration calculated at the center of the TLM nodes and the circles represent the concentration calculated between nodes. You can see that the predictions are almost identical, which you can confirm by looking at the textual information that tells you that the mean concentration error was 0.11 % and the mean heat flux error was 0.32 %.

You may note in the flux plot that the left most point has positive values while the closer points have negative values. This is because this is the point at the boundary and it represents flux going from the medium to that boundary. The negative values are representing the fluxes going into the direction of the lower concentration value boundary. Here, we observe that the core of the medium is acquiring concentration, which might not seem logical since this is the higher concentration boundary. However, we have a high intensity source (see cdiff1Li.tlm) that increases the concentration in the medium in a way that the concentration in the medium is higher than the concentration in both boundaries.

![Predictions using tlmbht with lines vs. predictions using analytical solution for the 1D problem](https://github.com/hugomilan/tlmbht/blob/master/src/miscellaneous/images/1D_Line_Diffusion_Result.png "Predictions using tlmbht with lines vs. predictions using analytical solution for the 1D problem")


You are not satisfied with this accuracy? Well... this is a numerical method; we will never get the same exact numbers as the analytical solution gives. Besides, this analytical solution is based on a infinity sum and, by default, the script vdiff1Li.m only considers the first 50 terms. If you insist, you can try to increase the number of terms in the analytical solution. Then, as it is true for numerical methods, you can try to increase the number of elements and/or decrease the time-step.

### Done!

I hope you have enjoyed this validation/tutorial section! You may now try to change the case file (cdiff1Li.tlm) and see what happens. Remember that if you change any parameter in the cdiff1Li.tlm file you will need to do the same in the vdiff1Li.m file. Except for time and space positions, they are not linked.

Remember: you are using a powerful numerical solver. You do not need to be constrained by solutions that can be solved analytically. Explore! Try different boundary conditions, include more materials, etc. Make this problem more realistic!

If you want to, you can move to the [validation and tutorial for Diffusion 2D.](https://github.com/hugomilan/tlmbht/wiki/Validation-Diffusion-Equation-in-2D)