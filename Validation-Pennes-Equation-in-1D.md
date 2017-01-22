Here, I will show you how you can validate the TLM method to solve the Pennes equation in 1D using the element Line.

Everything you need is available in the folder /validation/generalDiffusion/1D/Line. This folder was downloaded when you download the source files. If you did not download the source files, you can download it from [here](https://github.com/hugomilan/tlmbht/tree/master/validation/generalDiffusion/1D/Line). If you do not want to, you do not need to download or install anything--all the relevant outputs will be shown here. If you want to download tlmbht, go to [releases](https://github.com/hugomilan/tlmbht/releases) and get the most update version of tlmbht.

We will follow the 5 steps [showed here](https://github.com/hugomilan/tlmbht/wiki).

### 1) Create the geometry of the problem.

This was already done for you. The geometry of the problem was created using [gmsh](http://www.gmsh.info). The script file is /validation/generalDiffusion/1D/Line/line_2BC.geo. You can see in the script file that you put 'Physical tags' in the Line element and in the Points. We did this so that we can tell tlmbht which tag is element (number 10) and which tag is boundary (number 20 and 21).

![Line geometry](https://github.com/hugomilan/tlmbht/blob/master/src/miscellaneous/images/1D_Line_Geometry.png?raw=true "1D Line Geometry")

### 2) Create the mesh of the problem.

You can do this using the [Gmsh software](http://www.gmsh.info). Mesh from other software are not currently supported (but you can ask to include it by [opening an issue](https://github.com/hugomilan/tlmbht/issues)).

### 3) Create the description of the problem.

That is, create the case.tlm file. 

### 4) Solve the problem.

Simply type `tlmbht` in the folder that has the case.tlm file.

### 5) Visualize the output.

You will need other software to visualize the output. Currently supported is the Octave/Matlab data output (but you can ask to include support to your favorite software by [opening an issue](https://github.com/hugomilan/tlmbht/issues)).

### Done!