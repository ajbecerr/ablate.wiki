# Building PETSc and ABLATE (TOSS4)
1. ssh onto Quartz and request node
  ```bash 
  ssh -l USERNAME quartz.llnl.gov
  
  # Get on to a compute node
  #https://hpc.llnl.gov/training/tutorials/livermore-computing-psaap3-quick-start-tutorial
  salloc -N 1 --time=60:00 -p pdebug

  ```

2. Load the required modules
  *  If using clang
  ```bash
  module load clang/14.0.6-magic
  module load cmake/3.25.2
  ```

3. Clone PETSc
  ```bash
  cd /usr/workspace/USERNAME
  git clone https://github.com/ajbecerr/petsc.git
  cd petsc
  ```

4. Configure/Build PETSc
  ```bash
  ./configure PETSC_ARCH=arch-ablate-opt --with-debugging=0 --download-ctetgen --download-tetgen --download-egads --download-hdf5 --download-metis --download-mumps  --download-parmetis --download-scalapack --download-slepc --download-suitesparse --download-superlu_dist --download-triangle --download-zlib --download-opencascade --with-libpng --with-64-bit-indices=1 --with-cc=mpicc --with-cxx=mpicxx  --with-fc=mpifort --download-kokkos --with-blaslapack-dir=/usr/tce/packages/mkl/mkl-2022.1.0/lib/intel64/ --download-kokkos-commit=3.7.01

  #Build PETSc following on screen directions
  ```  

5. Clone ABLATE
  ```bash
  cd /usr/workspace/USERNAME
  git clone -b 0.11.34 --single-branch https://github.com/ajbecerr/ablate.git
  ```

6. Configure and Build
  ```bash
  # make petsc findable.  This needs to be run every time before ABLATE is built.
  export PETSC_DIR="/usr/workspace/USERNAME/petsc" #UPDATE to the real path of petsc
  export PETSC_ARCH="arch-ablate-opt" # arch-ablate-debug or arch-ablate-opt
  export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"
  export HDF5_ROOT="${PETSC_DIR}/${PETSC_ARCH}"  
  # Include the bin directory to access mpi commands
  export PATH="${PETSC_DIR}/${PETSC_ARCH}/bin:$PATH"

  # make the build directory
  mkdir ablateOpt
  cd ablateOpt

  # configure
  cmake -DCMAKE_BUILD_TYPE=Release -B . -S ../ablate

  # make
  make -j 8
  ```

7. Run Tests
  ```bash
  export TEST_MPI_COMMAND=srun
  ctest
  ``` 