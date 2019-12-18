# How to Generate BVH, Primitive and Ray Data Files
### _Install Necessary Tools for Embree (tbb, glfw, ispc (optional), cmake)_
Not going to go into this too much, everything you need to know is on Embree's website. Follow it based on your operating system: 

> https://www.embree.org/downloads.html

***

### _Clone My Repo_
1. Create a work folder where you want the repo stored.
2. Make sure git is installed on your computer.
3. Type in your terminal:

`git clone https://github.com/evanwaxman/embree.git`

***

### _Generate BVH and Primitive files_
The modifications to generate the BVH and primitive files are all made in rtcore.cpp within rtcCommitScene():

> https://github.com/evanwaxman/embree/blob/master/kernels/common/rtcore.cpp#L248


1. Under your embree/ parent directory, create a folder called "generated_files". This is where bvh.bin, bvh.txt, prim.bin, and prim.txt will be generated. The contents of the bvh bin and txt files are:

> <64-bit node id><8-bit node type (1 for inner node, 2 for leaf node)><write 8-bit number of leaf children (primitives)><6 32-bit float coordinates for the leaf node (writes most significant float byte first)>

The contents of the of the prim bin and txt files are:

> <64-bit node id><8-bit number of primitives in leaf node><32-bit geometry id><32-bit primitive id><9 32-bit float coordinates for the leaf node (writes most significant float byte first)>


2. Uncomment #define GEN_FILES here:

> https://github.com/evanwaxman/embree/blob/master/kernels/common/rtcore.cpp#L42


***

### _Generate Ray Direction and Intersection Files for Primary and Bounced Rays_
The modifications to generate the ray files are all made in pathtracer_device.cpp:

> https://github.com/evanwaxman/embree/blob/master/tutorials/pathtracer/pathtracer_device.cpp

1. Under your embree/ parent directory, create a folder called "generated_files". This is where the ray files will be generated. File names ending in Intersection contain the ray intersection information:

> <32-bit ray id><32-bit ray geometry hit ID><32-bit ray primitive hit ID><32-bit ray tfar value>

File names ending in Ray contain the direction information:

> <32-bit ray id><32-bit origin coordinates><32-bit direction coordinates>

2. Uncomment #define GEN_FILES here:

> https://github.com/evanwaxman/embree/blob/master/tutorials/pathtracer/pathtracer_device.cpp#L28

3. Uncomment #define RUN_SEQUENTIAL here:

> https://github.com/evanwaxman/embree/blob/master/tutorials/pathtracer/pathtracer_device.cpp#L29

***

### _Build Embree_
1. Create a build from your embree/ parent directory folder:

`mkdir build`

`cd build/`

2. Run Cmake:

`ccmake ..`

Set build mode to Debug. Configure by pressing 'c'. Then generate by pressing 'g'. If the tools for Embree were installed correctly there should be no errors.

3. Build Embree executables

`make -j <number of cores your computer has>`

If there aren't errors in the modified embree files then no errors should appear.

***

### _Run Pathtracer Tutorial With 3D Models_

As far as I know, the pathtracer tutorial only runs .obj and .ecs model files. Here's how you do that.

1. Download your own model file and store in a path that makes sense (up to you). OR use one of my scene files stored on my Drive:

> https://drive.google.com/drive/folders/1ggKadn22E9TUMPa8sI-AAAxJj-d9hn4e?usp=sharing


2. Starting from the embree/ parent directory, enter the build/ directory:

`cd build/`

3. Run pathtracer, specifying the model file you want rendered:

`./pathtracer --rtcore accel=bvh4.triangle4 --verbose 2 -i <path/to/model_file> --ambientlight 0.5 0.5 0.5 --size 512 512`

"rtcore accel=bvh4.triangle4" tells Embree to build a 4-way bvh (not sure if replacing 4 with 8 builds an 8-way bvh, that would have to be tested). 

"--verbose 2" prints diagnostic information about what pathtracer is generating to the terminal

"-i <path/to/model_file>" is what specifies the location of the .obj file. If using a .ecs file, replace -i with -c

"--ambientlight 0.5 0.5 0.5" specifies lighting for the scene. This may or may not be necessary for your scene, also there are more lighting options (not sure what they are, you'll have to look that up).

"--size 512 512" specifies the size of the image window generated. 512x512 is also the default size.

Note: My embree modification will only generate one frame and then exit. This is all that is needed to generate the files mentioned above. Once you run pathtracer, all that should be printed to the terminal (besides the diagnostic information by --verbose 2) is "4-way BVH" "FRAME BEGIN" "FRAME END" and "FILES GENERATED". Anything else probably means something is wrong.