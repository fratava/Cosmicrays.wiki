# Install Julia
* If you use some distribution based on Debian, use apt-get: 

    ```
    sudo apt-get install julia
    ```
* if you use other distributions go to [Julia](http://julialang.org/downloads/platform.html) 
* If you use OSx download anaconda: [Julia](http://julialang.org/downloads/)

#Install packages
Open julia and type in command line:


    
    Pkg.add("SkyCoords")
    Pkg.add("PyPlot")
    Pkg.build("SkyCoords")
    Pkg.build("PyPlot")
    Pkg.update()

#Install MPI
* If you use some distribution based on Debian, use apt-get:

    ```
    sudo apt-get install libcr-dev mpich2 mpich2-doc
    ```

* If you use OSx download here: [MPI](https://www.open-mpi.org/software/ompi/v1.10/)
* When you finish go julia and type:   

    ```
    Pkg.add("MPI")
    Pkg.build("MPI")
    Pkg.update()
    ```

#IJulia
Fisrt step install python [sudo apt-get install python]

If you have python follow the next steps:


* If you use some distribution based on Debian, use apt-get: 


    ```
    sudo apt-get install ipython-notebook python-numpy python-scipy python-matplotlib ipython ipython-notebook python-pandas python-sympy python-nose
    ```
*  If you use OSx launch anaconda
* Follow next steps:
  1. Open terminal
  2. Type julia
  3. In julia type: 

    ```
    Pkg.add("IJulia")
    Pkg.update()
    ```
* Launch julia and type in command line:


    ```
    julia>using IJulia
    julia>notebook()
    ```
![Command line](http://i.imgur.com/fmX0JCB.png)

* More information in [IJulia GitHub](https://github.com/JuliaLang/IJulia.jl)
#Using Juliabox
Run Julia from the Browser. No setup.
Go to [Juliabox](https://www.juliabox.org/) and sign in with google account and follow the next steps:

* Go to sync and paste in git repositories, click en + ![Juliabox](http://i.imgur.com/40JV4Rz.png)
* Now you have our own folder named Cosmicrays ![Cosmicrays folder](http://i.imgur.com/NGn6FV1.png)
* Open the folder and run the notebooks ![Notebooks](http://i.imgur.com/AJEqAA4.png)
