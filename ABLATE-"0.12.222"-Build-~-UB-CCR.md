# Building PETSc and ABLATE (avx512skylake)

1. Load the required modules
  ```bash
  module load foss/2021b
  module easybuild
  ```

2. Clone PETSc
  ```bash
  cd /projects/academic/chrest/USERNAME/
  git clone https://github.com/ajbecerr/petsc.git
  cd petsc
  ```

3. Configure/Build PETSc
  ```bash
  ./configure --LIBS="$LIBS -lrt" --with-mpi4py=0 --download-kokkos-commit=3.7.01 --with-64-bit-indices=1 --download-parmetis=1 --download-superlu_dist=1  --download-scalapack=1  --download-kokkos=1  --download-hdf5=1  --download-ctetgen=1  --download-metis=1 --download-slepc=1  --download-opencascade=1  --download-tetgen=1  --download-p4est=1  --download-mumps=1  --download-netcdf=1 --download-suitespar=1  --download-triangle =1  --download-zlib=1  --download-pnetcdf=1  --download-egads=1  --download-libpng=1 --with-cc="mpicc"  --with-cxx="mpicxx" --with-c++-support  --with-fc="mpifort"  --CFLAGS="-O2 -ftree-vectorize -march=skylake-avx512 -fno-math-errno -fPIC"  --CXXFLAGS="-O2 -ftree-vectorize -march=skylake-avx512 -fno-math-errno -fPIC -DOMPI_SKIP_MPICXX -DMPICH_SKIP_MPICXX"  --FFLAGS="-O2 -ftree-vectorize -march=skylake-avx512 -fno-math-errno -fPIC"  --with-mpi=1  --with-build-step-np=64 --with-shared-libraries=1  --with-debugging=0  --with-pic=1  --with-x=0 --with-windows-graphics=0  --with-fftw=1 --with-fftw-lib=[/cvmfs/soft.ccr.buffalo.edu/versions/2023.01/easybuild/software/avx512/MPI/gcc/11.2.0/openmpi/4.1.1/fftw/3.3.10/lib/libfftw3_mpi.a,libfftw3.a] --with-fftw-include=/cvmfs/soft.ccr.buffalo.edu/versions/2023.01/easybuild/software/avx512/MPI/gcc/11.2.0/openmpi/4.1.1/fftw/3.3.10/include  --with-scalapack=1 --with-scalapack-lib=[/cvmfs/soft.ccr.buffalo.edu/versions/2023.01/easybuild/software/avx512/MPI/gcc/11.2.0/openmpi/4.1.1/scalapack/2.1.0-fb/lib/libscalapack.a,libflexiblas.a,libgfortran.a] --with-blas-lapack-lib=[/cvmfs/soft.ccr.buffalo.edu/versions/2023.01/easybuild/software/avx512/Compiler/gcc/11.2.0/flexiblas/3.0.4/lib/libflexiblas.a,libgfortran.a]

  #Build PETSc following on screen directions
  ```  

4. Clone ABLATE
  ```bash
  cd /projects/academic/chrest/USERNAME/
  git clone https://github.com/ajbecerr/ablate.git
  ```

5. Configure and Build
  ```bash
  # make petsc findable.  This needs to be run every time before ABLATE is built.
  export PETSC_DIR="/projects/academic/CHREST/USERNAME/petsc" #UPDATE to the real path of petsc
  export PETSC_ARCH="arch-linux-c-opt"
  export PKG_CONFIG_PATH="${PETSC_DIR}/${PETSC_ARCH}/lib/pkgconfig:$PKG_CONFIG_PATH"
  export HDF5_ROOT="${PETSC_DIR}/${PETSC_ARCH}"
  export CXX_ADDITIONAL_FLAGS="-L$EBROOTGCCCORE/lib64 -Wl,-rpath -Wl,$EBROOTGCCCORE/lib64 -Wl,-rpath -Wl,$EBROOTFLEXIBLAS/lib"
  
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