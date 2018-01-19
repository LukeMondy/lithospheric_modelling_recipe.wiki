# Compiling EarthByte_Underworld on Magnus

## Get source code
Typically we put the source code of shared programs in the `/group/groupname/software` folder - for example:`/group/q97/software/EarthByte_Underworld/` directory.


## Compile EarthByte_Underworld
1. cd to the EarthByte_Underworld directory

2. Import the software modules:
    ```
    module unload PrgEnv-cray 
    module load PrgEnv-intel
    module load cray-petsc
    module load cray-hdf5-parallel
    ```

3. Configure Underworld:
    ```
    ./configure.py --cc=icc --cxx=icpc --mpi-dir=${MPICH_DIR} --petsc-dir=${PETSC_DIR} --petsc-library=craypetsc_intel_real --with-solvers=0
    ```
    ```
    ./configure.py --cc=cc --cxx=CC --with-warnings=0 --libxml2-dir=${IBS_LIBXML2_HOME} --mpi-dir=${MPICH_DIR} --hdf5-dir=${HDF5_DIR} --petsc-dir=${PETSC_DIR} --numpy-dir=${IBS_NUMPY_HOME}/lib/python2.6/site-packages/numpy/core --with-spherical=0 --with-viscoelastic=0 --with-glucifer=0 --with-geothermal=0 --with-viewer=0 --optimisation-flag=-O2 --with-debugging=0 --lib-type=shared
    ```

4. Open up the file config.cfg and add these two lines to the bottom:
    ```
    LINK = ['cc']
    LINKCOM="$LINK -dynamic -o $TARGET $LINKFLAGS $SOURCES $_LIBDIRFLAGS $_LIBFLAGS"
    ```

    Then look for the "CCFLAGS" parameter (there can be more than one), and change them all to look like this:
    ```
    CCFLAGS = ['-O3', '-hfp3']
    ```

5. Compile Underworld:
    ```
    ./scons.py -j 24
    ```
    This will compile using 24 cpus. If you get an error, try running without the -j 24 option.

6. Set the UW_DIR:
    ```
    export UW_DIR=$PWD/build
    ```

## Compile the EarthByte_Additions toolbox
1. cd to the earthbyte_additions folder

2. Open the SConfigure file, and look for this section:
    ```
    env.ConfigurePackage(packages.libXML2)
    env.ConfigurePackage(packages.MPI)
    env.ConfigurePackage(packages.HDF5,  required=False)
    env.ConfigurePackage(packages.PETSc)
    env.ConfigurePackage(packages.Underworld)
    ```
    Add the line shown below:
    ```
    env.ConfigurePackage(packages.libXML2)
    env.ConfigurePackage(packages.MPI)
    env.ConfigurePackage(packages.HDF5,  required=False)
    env.ConfigurePackage(packages.PETSc)
    env.PrependUnique(LINKFLAGS=["-dynamic"])
    env.ConfigurePackage(packages.Underworld)
    ```

3. Open the file config/packages/PETSc.py, and look for this section:
    ```
        # Can we locate static or shared libs?
        if self.library is not None:
            libs = [ self.library, ]
        else:
            libs = ['petscsnes', 'petscksp', 'petscdm',
                    'petscmat', 'petscvec', 'petsc']
        lib_types = self.find_libraries(loc[2], libs)
        # If we couldn't find any libs, try PETSc 3 installed.
        if lib_types is None:
            libs = ['petsc']
            lib_types = self.find_libraries(loc[2], libs)
    ```
    Change it so it looks like this:
    ```
        # Can we locate static or shared libs?
        if self.library is not None:
            libs = [ self.library, ]
        else:
            libs = ['petscsnes', 'petscksp', 'petscdm',
                    'petscmat', 'petscvec', 'petsc', 'craypetsc_intel_real']
        lib_types = self.find_libraries(loc[2], libs)
        # If we couldn't find any libs, try PETSc 3 installed.
        if lib_types is None:
            libs = ['petsc']
            libs = ['craypetsc_intel_real']
            lib_types = self.find_libraries(loc[2], libs)
    ```

4. Configure the toolbox:
    ```
    ./configure.py --cc=cc --cxx=CC --with-warnings=0 --libxml2-dir=${IBS_LIBXML2_HOME} --mpi-dir=${MPICH_DIR} --hdf5-dir=${HDF5_DIR} --petsc-dir=${PETSC_DIR} --numpy-dir=${IBS_NUMPY_HOME}/lib/python2.6/site-packages/numpy/core --with-spherical=0 --with-viscoelastic=0 --with-glucifer=0 --with-geothermal=0 --with-viewer=0 --optimisation-flag=-O2 --with-debugging=0 --lib-type=shared
    ```

5. Open up the file config.cfg and add these two lines to the bottom:
    ```
    LINK = ['cc']
    LINKCOM="$LINK -dynamic -o $TARGET $LINKFLAGS $SOURCES $_LIBDIRFLAGS $_LIBFLAGS"
    ```

    Then look for the "CCFLAGS" parameter (there can be more than one), and change them all to look like this:
    ```
    CCFLAGS = ['-O3', '-hfp3']
    ```

6. Compile the toolbox:
    ```
    ./scons.py -j 24
    ```


## Compile the LECODE_tools toolbox
1. cd to the lecode_tools folder

2. Open the SConfigure file, and look for this section:
    ```
    env.ConfigurePackage(packages.libXML2)
    env.ConfigurePackage(packages.MPI)
    env.ConfigurePackage(packages.HDF5,  required=False)
    env.ConfigurePackage(packages.PETSc)
    env.ConfigurePackage(packages.Underworld)
    ```
    Add the line shown below:
    ```
    env.ConfigurePackage(packages.libXML2)
    env.ConfigurePackage(packages.MPI)
    env.ConfigurePackage(packages.HDF5,  required=False)
    env.ConfigurePackage(packages.PETSc)
    env.PrependUnique(LINKFLAGS=["-dynamic"])
    env.ConfigurePackage(packages.Underworld)
    ```

3. Open the file config/packages/PETSc.py, and look for this section:
    ```
        # Can we locate static or shared libs?
        if self.library is not None:
            libs = [ self.library, ]
        else:
            libs = ['petscsnes', 'petscksp', 'petscdm',
                    'petscmat', 'petscvec', 'petsc']
        lib_types = self.find_libraries(loc[2], libs)
        # If we couldn't find any libs, try PETSc 3 installed.
        if lib_types is None:
            libs = ['petsc']
            lib_types = self.find_libraries(loc[2], libs)
    ```
    Change it so it looks like this:
    ```
        # Can we locate static or shared libs?
        if self.library is not None:
            libs = [ self.library, ]
        else:
            libs = ['petscsnes', 'petscksp', 'petscdm',
                    'petscmat', 'petscvec', 'petsc', 'craypetsc_intel_real']
        lib_types = self.find_libraries(loc[2], libs)
        # If we couldn't find any libs, try PETSc 3 installed.
        if lib_types is None:
            libs = ['petsc']
            libs = ['craypetsc_intel_real']
            lib_types = self.find_libraries(loc[2], libs)
    ```

4. Configure the toolbox:
    ```
    ./configure.py --cc=cc --cxx=CC --with-warnings=0 --libxml2-dir=${IBS_LIBXML2_HOME} --mpi-dir=${MPICH_DIR} --hdf5-dir=${HDF5_DIR} --petsc-dir=${PETSC_DIR} --numpy-dir=${IBS_NUMPY_HOME}/lib/python2.6/site-packages/numpy/core --with-spherical=0 --with-viscoelastic=0 --with-glucifer=0 --with-geothermal=0 --with-viewer=0 --optimisation-flag=-O2 --with-debugging=0 --lib-type=shared
    ```

5. Open up the file config.cfg and add these two lines to the bottom:
    ```
    LINK = ['cc']
    LINKCOM="$LINK -dynamic -o $TARGET $LINKFLAGS $SOURCES $_LIBDIRFLAGS $_LIBFLAGS"
    ```

    Then look for the "CCFLAGS" parameter (there can be more than one), and change them all to look like this:
    ```
    CCFLAGS = ['-O3', '-hfp3']
    ```

6. Compile the toolbox:
    ```
    ./scons.py -j 24
    ```

## EarthByte_Underworld should be ready to go!

# Actually using the new code
To actually start using the new code:

1. Make sure your lmrStart.xml <Underworld_Execution> section looks like this:

    ```
    <Underworld_Execution>
       <Underworld_binary> /group/q97/software/EarthByte_Underworld//build/bin/Underworld </Underworld_binary> <!-- Replace with your own path to UW -->
        <CPUs> 6 </CPUs>
        <supercomputer_mpi_format> true </supercomputer_mpi_format>
        <parallel_command> aprun -n 384 -N 24 </parallel_command>
        <verbose_run> true </verbose_run>
    </Underworld_Execution>
    ```


   Things to note:
    * the `<CPUs>` flag is ignored on Magnus
    * To choose the number of CPUs, you need to put it in the `<parallel_command>` section. In this case, it is using 384 CPUs. The `-N` flag says that each node has 24 CPUs (so probably don't change it).
    * If your `<parallel_command>` looks like this: `aprun -B`, that's probably OK. The `-B` is supposed to automatically detect the number of CPUs you ask for, but apparently it can be a bit flakey.

2. Make a submitjob file:

    i. In your xml directories, make a file called `submitjob.sh`.

    ii. Fill the file with these details:
       ```
#!/bin/bash -l
#SBATCH --job-name=lmr
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=24
#SBATCH --mem-per-cpu=2G
#SBATCH --time=5:00:00
#SBATCH --export=NONE               #needed for a clean environment
#SBATCH --account=q97

module swap PrgEnv-cray PrgEnv-intel
module load cray-mpich cray-petsc cray-hdf5 libxml2 python

export LD_LIBRARY_PATH=/group/q97/software/EarthByte_Underworld/build/lib:$LD_LIBRARY_PATH

python lmrRunModel.py
       ```
       iii. The things of interest are: `nodes`, `time`, and `job-name`. They are all pretty self explanitory, and are typically the only things you need to edit.

3. Submit your job:
    ```
sbatch submitjob.sh
    ```