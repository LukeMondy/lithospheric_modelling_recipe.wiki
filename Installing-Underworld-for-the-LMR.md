# Using Docker
This is the easiest way to get Underworld working for the LMR. 

Docker is essentially a prebuilt virtual machine (kinda) that has everything installed and ready to go.

## Installation
You need to install Docker on your computer first: https://docs.docker.com/mac/
On Linux, there is essentially no performance cost, while on Mac and Windows, Underworld will run around ~10% slower (which is really no big deal).

Once you have Docker installed, get the EarthByteUnderworld image by typing in a command line:
```
docker pull olympusmonds/earthbyte_underworld
```
(Note: if you get an error like: ```Cannot connect to the Docker daemon. Is the docker daemon running on this host``` try running the above command with ```sudo``` in front of it.)

Once it has finished downloading, you can then run a command:
```
docker run -it -v $(pwd):/models/your_files olympusmonds/earthbyte_underworld /bin/bash
```
(again, if it doesn't work, try putting ```sudo``` in front of it.)

Once you have run that command, you will now be in the docker environment, and ready to run Underworld. If you type ```ls```, you will see that there is a fresh copy of the Lithospheric Modelling Recipe there, and also a folder called "your_files". The "your_files" directory is the link back to your computer - any files you put there can be seen by both your computer and the docker container. When you run the ```docker run``` command, the ```$(pwd)``` bit tells docker to link the current folder your terminal is in to the "your_files" directory.

Once you have done all you need to do, you can just type ```exit``` into the docker window, and it will stop and go back to normal.

## Using docker to run the Lithospheric Modelling Recipe


# Not using Docker
This is far more involved, and should only be attempted if you're really keen, or installing on a super computer.
## Debian 6 or 7 (should be OK for Ubuntu or Mint too)
Open a terminal and type:

```
sudo apt-get install g++ gfortran mercurial libxml2-dev python-lxml python-h5py python-numpy python-scipy cmake mpich2 libhdf5-dev
sudo apt-get install libcairo2-dev libx11-dev libsdl1.2-dev freeglut3-dev libosmesa6-dev
```

## Mac OSX
You should use something like brew or fink to install mpich or openmpi; hdf5; libxml; cmake; and any of the visualisation libraries (like libcairo).

### Note for Max OSX El Capitaino users!
You should use the default Apple c compilers (aka, clang), and **not** gcc 5.1 or 5.2. For some reason it seems to cause misaligned_stack exceptions when Underworld is running. This means you should probably compile openmpi/mpich with them too, and all the following steps.

A good guide is here: http://www.underworldcode.org/posts/MacOS-Installation/ - EXCEPT you should also install either openmpi or mpich too.


# Installing PETSc
Now we need PETSC. Go to http://ftp.mcs.anl.gov/pub/petsc/release-snapshots/petsc-3.5.4.tar.gz to download this file. Unzip the folder, normally called petsc-3.5.4, and rename it to be petsc-3.5.4-src. The instructions below will use an example file structure. Open the terminal and type:

```
cd /home/litho/Programs/petsc-3.5.4-src/

PETSC_DIR=$PWD ./config/configure.py --prefix=/home/litho/Programs/petsc-3.5.4 --with-debugging=0 --with-shared-libraries --download-mumps=1 --download-fblaslapack=1 --download-parmetis=1 --download-metis=1 --download-scalapack=1 --download-blacs=1 --download-superlu_dist=1 --with-mpi=1

# PETSc will output a command for you to run, which will look something like this:
make PETSC_DIR=/home/litho/Programs/petsc-3.5.4-src PETSC_ARCH=arch-linux2-c-opt all
# Use the command PETSc gives you!

# PETSc will output a command for you to run, which will look something like this:
make PETSC_DIR=/home/litho/Programs/petsc-3.5.4-src PETSC_ARCH=arch-linux2-c-opt install
# Use the command PETSc gives you!

echo "PETSC_DIR=/home/litho/Programs/petsc-3.5.4" >> ~/.bashrc
```

# Get Underworld

1. Go to the folder you want to install Underworld into

2. Open a terminal and type:
```
hg clone -r 255efa3 https://bitbucket.org/underworldproject/underworld2
cd /home/litho/Programs/underworld2/libUnderworld
./configure.py --petsc-dir=$PETSC_DIR --with-debugging=0
./scons.py

hg clone https://bitbucket.org/lmondy/earthbyte_additions
cd earthbyte_additions/
UW_DIR=$PWD/../build ./configure.py --petsc-dir=$PETSC_DIR --with-debugging=0
UW_DIR=$PWD/../build ./scons.py

cd ..

hg clone https://bitbucket.org/underworldproject/lecode_tools
cd lecode_tools/
UW_DIR=$PWD/../build ./configure.py --petsc-dir=$PETSC_DIR --with-debugging=0
UW_DIR=$PWD/../build ./scons.py
```

# Should be good to go!