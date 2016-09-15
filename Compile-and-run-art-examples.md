1: Make sure your cvmfs installation and mounting is good

2: Source script everytime you open a new terminal window

     . /cvmfs/gm2.opensciencegrid.org/prod/g-2/setup

3: Use ```ups``` to setup the right environment for gm2 (setup is a UPS command)

     setup gm2 v6_04_00 -q prof

4: Make your development director, for example

    mkdir ~/myDev
    cd ~/myDev

5: Use mrb to initialize your development environment

     mrb newDev
     .  localProducts_gm2_v06_04_00_prof/setup

6: Check out code (our github repository)

     cd Some_Directory_You_Made
     git clone git@github.com:g2-field-team/field-analysis-lib.git
     cd field-analysi-lib/examples
     git checkout develop

Move the files to your development director

     cp –r * $MRB_SOURCE
     cd $MRB_SOURCE

7: Build the example

     mrb uc
     . mrb s
     mrb b --generator ninja

8: Run the example

     cd myTestModules/myExampleFcl
     gm2 –c myExampleFcl.fcl

9: If you open a new terminal and plan to run the code again

     . /cvmfs/gm2.opensciencegrid.org/prod/g-2/setup
     cd ~/myDev
     .  localProducts_gm2_v06_04_00_prof/setup
     . mrb s
     cd myTestModules/myExampleFcl
     gm2 –c myExampleFcl.fcl

10: If you edit your code and want to recompile the code, run ```mrb b --generator ninja``` before you execute gm2.

11: If you added another file or subdirectory, you need to run ```mrb uc``` before ```. mrb s``` and compiling the code.