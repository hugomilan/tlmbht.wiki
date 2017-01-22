Here, I will show you how you can validate the TLM method to solve the Pennes equation in 1D using the element Line.

Everything you need is available in the folder /validation/generalDiffusion/1D/Line. This folder was downloaded when you download the source files. If you did not download the source files, you can download it from [here](https://github.com/hugomilan/tlmbht/tree/master/validation/generalDiffusion/1D/Line). If you do not want to, you do not need to download or install anything--all the relevant outputs will be shown here. If you want to download tlmbht, go to [releases](https://github.com/hugomilan/tlmbht/releases) and get the most update version of tlmbht.

We will follow the 5 steps [showed here](https://github.com/hugomilan/tlmbht/wiki).

### 1) Create the geometry of the problem.

We will consider a simple one-dimensional problem that has analytical solution shown below.

![Geometry of the problem](https://github.com/hugomilan/tlmbht/blob/master/src/miscellaneous/images/1D_Line_Pennes_Problem.png?raw=true "Geometry of the problem")

This may represent the the increase in temperature when the human skin gets in contact with a hot surface (which we simplify as a fixed temperature T<sub>S</sub>). The sides of the problem are considered adiabatic (which means that we are studying a small portion of the skin tissue). The core is considered at a fix temperature (T<sub>C</sub>). With these simplifications, our problem geometry is shown below.

![Geometry of the problem](https://github.com/hugomilan/tlmbht/blob/master/src/miscellaneous/images/1D_Line_Pennes_Problem_Simplified.png?raw=true "Geometry of the problem")

Now that we defined the problem, we need to draw the problem geometry using a format that tlmbht knows how to read. This was already done for you. The geometry of the problem was created using [gmsh](http://www.gmsh.info). The script file is /validation/generalDiffusion/1D/Line/line_2BC.geo. Not in the script file that we choose different sizes for the points (the last value in the Points' line). This will make a mesh small line elements that differ in size. You can also see in the script file that we put 'Physical tags' in the Line geometry and in the Points. We did this so that we can tell tlmbht which tag is to for a material (number 10) and which tag is for boundary (number 20 and 21).

![Line geometry](https://github.com/hugomilan/tlmbht/blob/master/src/miscellaneous/images/1D_Line_Geometry.png?raw=true "1D Line Geometry")

Now we are ready to create the mesh.

### 2) Create the mesh of the problem.

The mesh was easily created using gmsh/Mesh/1D. The mesh file (already converted to tlmbht native mesh format) is /validation/generalDiffusion/1D/Line/line_2BC.tbn It contains 48 points (vertices) and 47 line segments (elements). You can also see that the line segments are shorter (the mesh is denser) near the point that we set a smaller size.

![Line mesh](https://github.com/hugomilan/tlmbht/blob/master/src/miscellaneous/images/1D_Line_Mesh.png?raw=true "1D Line Mesh")

Now we are ready to create the description of the problem

### 3) Create the description of the problem.

The description of the problem is the file is /validation/generalDiffusion/1D/Line/cpennes1Li.tlm. The script file is a text file. In particular, this script is long because you will see explanations in how to use it along with all the available options. I would like to emphasis only two headers, which you are more likely to change if you want to test different inputs with this script latter: Material and Boundary.

In the Material header, you set the values of the material variables, such as density, specific heat, etc. After you finish this tutorial, try to change the value of the 'blood perfusion' and observe what happens with the temperature profile of the solution.

In the Boundary header, you set what boundary that tag is and its values. 

### 4) Solve the problem.

Simply type `tlmbht` in the folder that has the case.tlm file.

### 5) Visualize the output.

You will need other software to visualize the output. Currently supported is the Octave/Matlab data output (but you can ask to include support to your favorite software by [opening an issue](https://github.com/hugomilan/tlmbht/issues)).

### Done!