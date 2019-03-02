# Building External Dependencies

## True Reality v0.2-Dev Dependencies List

+ [Yasm 1.3.0](https://github.com/yasm/yasm/tree/v1.3.0)
+ [SDL 2.0.9](https://www.libsdl.org/release/SDL2-2.0.9.tar.gz)
+ [GLEW 2.1.0](https://sourceforge.net/projects/glew/files/glew/2.1.0/)
+ [Boost 1.66.0](https://dl.bintray.com/boostorg/release/1.66.0/source/) 
+ [JSonCPP 1.8.4](https://github.com/open-source-parsers/jsoncpp/tree/1.8.4) 
+ [Google Test 1.8.1](https://github.com/google/googletest/releases/tag/release-1.8.1) 
+ [Zlib 1.2.11](https://github.com/madler/zlib/tree/v1.2.11) 
+ [FFMpeg 3.4.4](https://github.com/FFmpeg/FFmpeg/tree/n3.4.4)
+ [LibJpeg 9c](http://www.ijg.org/files/jpegsr9c.zip)
+ [LibPng 1.6.32](https://sourceforge.net/projects/libpng/files/libpng16/older-releases/1.6.32/)  
+ [LibTiff 4.0.9](https://download.osgeo.org/libtiff/tiff-4.0.9.zip)
+ [GDAL 2.2.4](https://download.osgeo.org/gdal/2.2.4/) 
+ [FreeType 2.9.1](https://sourceforge.net/projects/freetype/files/freetype2/2.9.1/)
+ [OpenSceneGraph 3.6.3](https://github.com/openscenegraph/OpenSceneGraph/tree/OpenSceneGraph-3.6.3)

For best results, build the dependencies in the order they are listed. Some of them depend on the ones that were build before them. 

First, Setup all the [TR Environmental Variables](https://github.com/acidrainstudios/TrueReality/wiki/TR-Environmental-Variables)   

##
>Note:
>
> + Install CentOS 7 with Development and Creative Workstation profile, with all options selected.
> + To get your CentOS to use GCC 7.3.1, you need to install DevToolset-7 <br>
> After installing DevToolset, to have it permanently enabled add the following lines to your /home/\<username>/.bashrc <br><br>
> #Source devtoolset-7 <br>
> if [ -f /opt/rh/devtoolset-7/enable ]; then <br>
> &emsp;&emsp;. /opt/rh/devtoolset-7/enable <br>
> fi <br><br>
> + Make sure you download tar or gz files for all dependencies not Zip. Linux does not know how to handle certain line endings after unziping code files from a Zip archive and introduces build errors.
> + Build Debug libraries before Release because some projects will build separate debug and release libs but still overwrite software and tool files from one binary build to another, and it's preferable to have those in Release builds over Debug
> + My Ext folder is on /home/maximserebrennik/Desktop/Development/Ext   Yours will be somewhere else, so you need to adjust your path accordingly. 
> + Every time you open a terminal for a build, before running CMake run the following export commands with your Ext folder path: <br><br>
> export PATH=/home/maximserebrennik/Desktop/Development/Ext:/home/maximserebrennik/Desktop/Development/Ext/bin:/home/maximserebrennik/Desktop/Development/Ext/include:/home/maximserebrennik/Desktop/Development/Ext/lib:/home/maximserebrennik/Desktop/Development/Ext/lib64:$PATH <br><br>
> export LD_LIBRARY_PATH=/home/maximserebrennik/Desktop/Development/Ext/lib:/home/maximserebrennik/Desktop/Development/Ext/lib64:$LD_LIBRARY_PATH


## Linux

+ 1) Yasm 1.3.0
     - Run CMake GUI with the projects CmakeLists.txt
     - Add /build on the end of your Build path
     - Click on "Add Entry" and add CMAKE_DEBUG_POSTFIX with type as String and d for the value
     - Press Configure
     - Press Yes
     - Select Unix Makefiles, press Finish
     - Change CMAKE_BUILD_TYPE to Debug
     - Change CMAKE_INSTALL_PREFIX to /home/maximserebrennik/Desktop/Development/Ext (This is where my Ext folder is, you need to point your path to yours.) 
     - Press Configure, Press Generate.
     - Exit CMake, go to the /build folder
     - Type >make
     - Type >make install
     - Repeat the build procedure but change CMAKE_BUILD_TYPE to Release to generate release libraries

+ 2) GLEW 2.1.0
     - Run CMake GUI with CmakeLists.txt in the build\cmake folder.
     - Add /build on the end of your Build path
     - Click on "Add Entry" and add CMAKE_DEBUG_POSTFIX with type as String and d for the value
     - Click on "Add Entry" and add OpenGL_GL_PREFERENCE with type as String and GLVND for the value
     - Press Configure
     - Press Yes
     - Select Unix Makefiles, press Finish
     - Change CMAKE_BUILD_TYPE to Debug
     - Change CMAKE_INSTALL_PREFIX to /home/maximserebrennik/Desktop/Development/Ext (This is where my Ext folder is, you need to point your path to yours.)
     - Press Configure, Press Generate.
     - Exit CMake, go to the /build/cmake folder
     - Type >make
     - Type >make install
     - Repeat the build procedure but change CMAKE_BUILD_TYPE to Release to generate release libraries

+ 3) Boost 1.66.0
     - Download the Boost source files, we are using v1.66.0 (boost_1_66_0.zip)            
     - Open a terminal in the programs folder
     - Type >./bootsrap.sh, and press enter.
     - Type >./b2 install --prefix=/home/maximserebrennik/Desktop/Development/Ext --layout=versioned toolset=gcc link=shared threading=multi runtime-link=shared address-model=64 --without-python runtime-debugging=on debug-symbols=on variant=debug -jxx where xx is the number of cores to use for building. This will build the debug libraries...
     - Type >./b2 install --prefix=/home/maximserebrennik/Desktop/Development/Ext --layout=versioned toolset=gcc link=shared threading=multi runtime-link=shared address-model=64 --without-python -jxx where xx is the number of cores to use for building. This will build the release libraries...

+ 4) JSONCpp 1.8.4
     - Run CMake GUI with the projects CmakeLists.txt
     - Add /build on the end of your Build path
     - Click on "Add Entry" and add CMAKE_DEBUG_POSTFIX with type as String and d for the value
     - Press Configure
     - Press Yes
     - Select Unix Makefiles, press Finish
     - Change CMAKE_BUILD_TYPE to Debug
     - Change CMAKE_INSTALL_PREFIX to /home/maximserebrennik/Desktop/Development/Ext (This is where my Ext folder is, you need to point your path to yours.)
     - In BUILD, select BUILD_SHARED_LIBS and deselect BUILD_STATIC_LIBS
     - In JSONCPP deselect JSONCPP_WITH_TEST, JSONCPP_WITH_POST_BUILD_UNITTEST, JSONCPP_WITH_PKGCONFIG_SUPPORT
     - Press Configure, Press Generate.
     - Exit CMake, go to the /build folder
     - Type >make
     - Type >make install
     - Repeat the build procedure but change CMAKE_BUILD_TYPE to Release to generate release libraries

+ 5) Google Test 1.8.1
     - Run CMake GUI with the projects CmakeLists.txt
     - Add /build on the end of your Build path
     - Click on "Add Entry" and add CMAKE_DEBUG_POSTFIX with type as String and d for the value
     - Press Configure
     - Press Yes
     - Select Unix Makefiles, press Finish
     - Change CMAKE_BUILD_TYPE to Debug
     - Change CMAKE_INSTALL_PREFIX to /home/maximserebrennik/Desktop/Development/Ext (This is where my Ext folder is, you need to point your path to yours.)
     - Press Configure, Press Generate.
     - Exit CMake, go to the /build folder
     - Type >make
     - Type >make install
     - Repeat the build procedure but change CMAKE_BUILD_TYPE to Release to generate release libraries

+ 6) Zlib 1.2.11
     - Run CMake GUI with the projects CmakeLists.txt
     - Add /build on the end of your Build path
     - Click on "Add Entry" and add CMAKE_DEBUG_POSTFIX with type as String and d for the value
     - Press Configure
     - Press Yes
     - Select Unix Makefiles, press Finish
     - Change CMAKE_BUILD_TYPE to Debug
     - Change CMAKE_INSTALL_PREFIX to /home/maximserebrennik/Desktop/Development/Ext (This is where my Ext folder is, you need to point your path to yours.)
     - In INSTALL change all paths to point to your Ext folder. /usr/local to /home/maximserebrennik/Desktop/Development/Ext/bin, etc etc
     - Press Configure, Press Generate.
     - Exit CMake, go to the /build folder
     - Type >make
     - Type >make install
     - Repeat the build procedure but change CMAKE_BUILD_TYPE to Release to generate release libraries

+ 7) FFMpeg 3.4.4
     - Open a terminal in the ffmpeg folder
     - Type >./configure --arch=x86_64 --enable-shared --enable-x86asm --enable-asm --disable-static --enable-ffplay --prefix=/home/maximserebrennik/Desktop/Development/Ext
     - Type >make -jxx (Where xx is the number of cores you have)
     - Type >make install

+ 8) LibJpeg 9c
     - In the software folder:
     - Type >./configure --prefix=/home/maximserebrennik/Desktop/Development/Ext
     - Type >make
     - Type >make install or >make install-strip  if you don't want to have debug symbols

+ 9) LibPng 1.6.32
     - Run CMake GUI with the projects CmakeLists.txt
     - Add /build on the end of your Build path
     - Click on "Add Entry" and add CMAKE_DEBUG_POSTFIX with type as String and d for the value
     - Press Configure
     - Press Yes
     - Select Unix Makefiles, press Finish
     - Change CMAKE_BUILD_TYPE to Debug
     - Change CMAKE_INSTALL_PREFIX to /home/maximserebrennik/Desktop/Development/Ext (This is where my Ext folder is, you need to point your path to yours.)
     - In PNG uncheck PNG_TESTS
     - In ZLIB fix the path to the ZLib debug library. It might not find it by default. 
     - Press Configure, Press Generate.
     - Exit CMake, go to the /build folder
     - Type >make
     - Type >make install
     - Repeat the build procedure but change CMAKE_BUILD_TYPE to Release to generate release libraries

+ 10) LibTiff 4.0.9
      - Run CMake GUI with the projects CmakeLists.txt
      - Add /build on the end of your Build path
      - Click on "Add Entry" and add CMAKE_DEBUG_POSTFIX with type as String and d for the value
      - Click on "Add Entry" and add OpenGL_GL_PREFERENCE with type as String and GLVND for the value
      - Press Configure
      - Select Unix Makefiles, press Finish
      - Change CMAKE_BUILD_TYPE to Debug
      - Change CMAKE_INSTALL_PREFIX to /home/maximserebrennik/Desktop/Development/Ext (This is where my Ext folder is, you need to point your path to yours.)
      - Press Configure
      - Fix the Jpeg paths
      - Fix the ZLib paths
      - Press Configure, Press Generate.
      - Exit CMake, go to the /build folder
      - Type >make -jxx where xx is the number of cores to use for building.
      - Type >make install
      - Repeat the build procedure but change CMAKE_BUILD_TYPE to Release to generate release libraries

+ 11) GDAL 2.2.4
      - In the software folder:
      - Type >./configure --prefix=/home/maximserebrennik/Desktop/Development/Ext
      - Type >make -jxx where xx is the number of cores to use for building.
      - Type >make install

+ 12) FreeType 2.9.1
      - Run CMake GUI with the projects CmakeLists.txt
      - Add /build on the end of your Build path
      - Click on "Add Entry" and add CMAKE_DEBUG_POSTFIX with type as String and d for the value
      - Press Configure
      - Press Yes
      - Select Unix Makefiles, press Finish
      - Change CMAKE_BUILD_TYPE to Debug
      - Change CMAKE_INSTALL_PREFIX to /home/maximserebrennik/Desktop/Development/Ext (This is where my Ext folder is, you need to point your path to yours.)
      - Add -fPIC to CMAKE_C_FLAGS
      - In ZLIB fix the path to the ZLib debug library. It might not find it by default. 
      - In PNG fix the path to the PNG Release library (libpng16.so). It might not find the right one by default. 
      - Press Configure, Press Generate.
      - Exit CMake, go to the /build folder
      - Type >make -jxx where xx is the number of cores to use for building.
      - Type >make install
      - Repeat the build procedure but change CMAKE_BUILD_TYPE to Release to generate release libraries

+ 13) OpenSceneGraph 3.6.3
      - Run CMake GUI with the projects CmakeLists.txt
      - Add /build on the end of your Build path
      - Press Configure
      - Press Yes
      - Select Unix Makefiles, press Finish
      - Change CMAKE_BUILD_TYPE to Debug
      - Change CMAKE_INSTALL_PREFIX to /home/maximserebrennik/Desktop/Development/Ext (This is where my Ext folder is, you need to point your path to yours.)
      - Turn off OSG_USE_FLOAT_BOUNDINGBOX and OSG_USE_FLOAT_BOUNDINGSPHERE
      - Fix ZLib paths if needed
      - Fix TIFF paths if needed
      - Fix PNG paths if needed
      - Fix FFMpeg paths if needed
      - Press Configure, Press Generate.
      - Exit CMake, go to the /build folder
      - Type >make -jxx where xx is the number of cores to use for building.
      - Type >make install
      - Repeat the build procedure but change CMAKE_BUILD_TYPE to Release to generate release libraries

##
### Final Edits
Go to your Ext folder and move all files and folders in lib64 to lib. Then delete all folders except bin, lib and include. <br>
Place the Ext folder into your TR repo folder before trying to build and install TR. 
	    

