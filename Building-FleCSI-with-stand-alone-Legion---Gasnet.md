This assumes you have an MPI configured for your system as GASNet and FleCSI will require it for this configuration. Try open-mpi http://www.open-mpi.org 


Get GASNet (currently using version 1.26.4) 

https://gasnet.lbl.gov

    wget https://gasnet.lbl.gov/GASNet-1.26.4.tar.gz

Configure GASNet

* make sure to select an MPI interop compatible conduit such as mpi or ibv conduit.  
* make sure to compile with fPIC (position independent code) as we will be linking the static libs generated from gasnet into a legion shared library  

    ./configure --disable-udp --prefix=<install path> --enable-mpi-compat --enable-mpi --enable-par CC=gcc -g -fPIC CXX=g++ -g -fPIC MPI_CC=mpicc -g -fPIC

Build and install GASNet: 

    make -j 4 VERBOSE=1 2>&1 | tee make.out && make install 

Clone Legion: 

    git clone https://github.com/StanfordLegion/legion.git

Checkout master: 

    git checkout master 

Make a build directory, say <top level legion src dir>/build 

    mkdir build && cd build 

Run cmake (or ccmake if you prefer), the following params are useful, make sure the conduit and the gasnet path match what you configured in GASNet 

    cmake .. -DBUILD_SHARED_LIBS=ON -DCMAKE_INSTALL_PREFIX=<your desired install directory>  -DCMAKE_PREFIX_PATH=<gasnet install dir> -DGASNet_CONDUIT=<conduit> 

Now run make 

    make -j 4 VERBOSE=1 2>&1 | tee make.out  && make install 

You should now have liblegion.so and librealm.so in your install dir 

    ls -ltr <your desired install directory>

    -rwxr-xr-x. 1 name name 21919984 Sep 20 11:19 librealm.so.1

    -rwxr-xr-x. 1 name name 67707976 Sep 20 11:20 liblegion.so.1



Clone FleCSI 

    git clone https://github.com/gshipman/flecsi.git


Make a build dir in the top level FleCSI src dir 

    mkdir build && cd build 

Cmake FleCSI (or ccmake if you prefer) 

NOTE: THIS NEEDS TO BE FIXED TO PROPERLY BUILD THE LEGION MAPPERS IN FLECSI, NOT THIRD PARTY!!, THIS CURRENTLY DOESN'T WORK OTHERWISE 

    cmake .. -DCMAKE_PREFIX_PATH=<path to legion install dir> -DENABLE_MPI=ON -DMPI_LIBRARY=<path to mpi lib>/libmpi.so -DENABLE_UNIT_TESTS=ON -DFLECSI_RUNTIME_MODEL=mpilegion -DLEGION_MAPPERS_LIBRARY=<path to mappers lib>/liblegion_mappers.so 


    make -j 4 VERBOSE=1 2>&1 | tee make.out 

