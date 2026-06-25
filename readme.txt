Files used in the study: 
Geodynamic controls on the habitability zone of shallow coral reefs at rifted continental margins
Zhibin Lei, Shaohong Xia, Sascha Brune, Michaël Pons, Chenglong Zhang, Tao Gou, Changrong Zhang, Chaoyan Fan


Parameter files are written in the format: (rift type)-(Kf value)-(stretching velocity value)-(model dimention)
rift type: wide rift, symmetric narrow rift, asymmetric narrow rift. 
Kf values: nosp (Kf=0), or Kf=5e-6,1e-5,1e-4.
stretching velocity value: 10 (ref) or 20 mm/yr
e.g., the wide rift model with a kf of 5e-6: M3.wide-Kf5e-6.prm


Model runs in the study used dealii 9.2.0.
The aspect version used for this study follows (Neuharth et al., 2022), and could be found at: 
https://github.com/Djneu/aspect/tree/fault_analysis

Additional ASPECT plugins written by Anne Glerum (Neuharth et al., 2022) are used for the LAB perturbation, plastic strain noise, and refining the mesh based on compositions. 
These plugins are found in the "plugin file" folder.

To install ASPECT with FastScape, and addional plugins.

1. Clone the ASPECT branch and a fastscape version.
	git clone -b fault_analysis https://github.com/Djneu/aspect
	git clone https://github.com/fastscape-lem/fastscapelib-fortran
        *Note: study was done using FastScape commit 18f2588

2. Copy the Named_VTK.f90 file from the ASPECT directory into the FastScape source directory
	cp aspect/Named_VTK.f90 fastscapelib-fortran/src/

3. In the fastscape folder, add the following line to CMakeLists.
	set(FASTSCAPELIB_SRC_FILES
           ${FASTSCAPELIB_SRC_DIR}/Named_VTK.f90
	   )

4. Create a build directory for fastscape and compile it with an added flag for creating a shared library.
	cmake -DBUILD_FASTSCAPELIB_SHARED=ON /path/to/fastscapemake
	make


5. Compile ASPECT with a flag FASTSCAPE_DIR pointing to the fastscape build folder with the shared library
	cmake -DFASTSCAPE_DIR=/path/to/fastscape/build -DDEAL_II_DIR=/path/to/dealii -DCMAKE_BUILD_TYPE=Release /path/to/aspect
	make

        *Note: ASPECT will still compile and install even if a FastScape version is not found. During cmake, it should state whether or not
	       FastScape was found, if it was not you'll need to rerun cmake.

6. Install the two plugins under the address where ASPECT is installed: 

        *Note: Do not need to re-compile ASPECT after installing the plugins.

7. Run the models.

         *Note: Replace the address of the installed plugins in the first line of the *.prm files before running the models. 


	

