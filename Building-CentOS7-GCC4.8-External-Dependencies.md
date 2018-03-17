# Building External Dependencies

## True Reality v0.1 Dependencies List

+ Boost 1.61.0 
+ Qpid-Proton 0.13.1
+ Qpid-cpp 0.34 
+ Eigen 3.2.8 
+ Google Test 1.8.0 
+ JSonCPP 1.8.0 
+ libfunctionality 0.1
+ FFMpeg 3.4

Take a look at https://github.com/bjornblissing/osg-3rdparty-cmake.  
It has some scripts to build OSG dependencies. 

+ Zlib 1.2.11 
+ LibJpeg 9b 
+ LibTiff 4.0.7
+ LibPng 1.6.30  

```
#!c++
+ GDAL 2.1.3 

```

+ OpenSceneGraph 3.4.1
+ OpenCV 3.1.0
+ VRPN 07.33   
+ OSVR-Core 0.6 
+ OSVR-RenderManager ???????

First, Setup all the [TR Environmental Variables](https://github.com/acidrainstudios/TrueReality/wiki/TR-Environmental-Variables) 


+ 1) Boost  

     - Download the Boost source files, we are using v1.61.0 (boost_1_61_0.zip)      
     - Open a Linux terminal      
     - Type in bootsrap.sh --prefix=<*install location*>, and press enter. (e.g. --prefix=/home/*username*/Development/boost-1_61)      
     - Type in b2 --build-type=complete -- layout=versioned toolset=gcc link=shared threading=multi runtime-link=shared address-model=64 --without-python -jxx install; (where xx is the number of cores to use for building.)      
           - The include and lib folders will be installed in the location provided by --prefix; [*Optionally, if you choose your install location to be TC's Ext location the following copying commands may be ignored.*]      
     - Copy <*install location*>/boost_1_61/lib/* to /opt/Development/TrueReality/Ext/lib      
     - Copy <*install location*>/boost_1_61/include/* to /opt/Development/TrueReality/Ext/include