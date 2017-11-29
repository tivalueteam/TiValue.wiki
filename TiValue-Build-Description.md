1. Prepare build environment:
ubuntu14.04 64-bit or ubuntu16.04 64-bit

2. Download code from [TiValue](https://github.com/tivalueteam/TiValue)

3. Install g++ and qmake using the following command:

    _sudo apt-get install g++ qt4-qmake_
 
4. Install below libraries using the following command:

    _sudo apt-get install libboost-all-dev libssl-dev libminiupnpc-dev_

5. Go to the source code directory,
    
    If using ubuntu14.04 64-bit, executing the following command:
    
    _cp lib_ubuntu1404/* lib/_
    
    If using ubuntu16.04 64-bit, executing the following command:
    
    _cp lib_ubuntu1604/* lib/_

6. Build it using the following commands:

    _qmake_

    Then a file Makefile will have been generated in the current directory.

    _make_

    Once the build has completed successfully, a usable installation tiValue will have been produced in the current directory. 