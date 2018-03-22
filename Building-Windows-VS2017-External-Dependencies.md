# Building External Dependencies

## True Reality v0.1 Dependencies List

+ [GLEW 2.1.0](https://sourceforge.net/projects/glew/files/glew/2.1.0/)
+ [Boost 1.66.0](https://dl.bintray.com/boostorg/release/1.66.0/source/) 
+ [Google Test 1.8.0](https://github.com/google/googletest/releases/tag/release-1.8.0) 
+ [JSonCPP 1.8.0](https://github.com/open-source-parsers/jsoncpp/tree/1.8.0) 
+ [FFMpeg 3.4.2](https://github.com/FFmpeg/FFmpeg/tree/n3.4.2)
+ [Zlib 1.2.11](https://github.com/madler/zlib/tree/v1.2.11) 
+ [LibJpeg 9c](http://www.ijg.org/files/jpegsr9c.zip)
+ [LibTiff 4.0.9](https://download.osgeo.org/libtiff/tiff-4.0.9.zip)
+ [LibPng 1.6.32](https://sourceforge.net/projects/libpng/files/libpng16/1.6.32/)  

```
#!c++
+ [GDAL 2.2.4](https://download.osgeo.org/gdal/2.2.4/) 

```

+ [OpenSceneGraph 3.4.1](https://github.com/openscenegraph/OpenSceneGraph/tree/OpenSceneGraph-3.4.1)

First, Setup all the [TR Environmental Variables](https://github.com/acidrainstudios/TrueReality/wiki/TR-Environmental-Variables)   

Note:
My Ext folder is on D:/Development/TrueReality/Ext   Yours will be somewhere else, so you need to adjust accordingly. 

## Windows

+ 1) GLEW
     - Download GLEW 2.1.0 
     - Run CMake with CmakeLists.txt in the build\cmake folder. 
     - Press Configure 
     - Select Visual Studio 15 2017 Win64, press Finish
     - In CMAKE change CMAKE_CONFIGURATION_TYPES to Debug;Release    
     - Change CMAKE_INSTALL_PREFIX to D:/Development/TrueReality/Ext (This is where my Ext folder is, you need to point your path to yours.) 
     - Press Configure, Press Generate.  
     - Open The Visual Studio Solution that is generated in VS. 
     - Go to BUILD>Batch Build, select ALL_BUILD Debug and Release, and click Build  
     - Go to BUILD>Batch Build, click Deselect All, select INSTALL Debug and Release, and click Build      

+ 2) Boost  

     - Download the Boost source files, we are using v1.66.0 (boost_1_66_0.zip)  
     - Open VS2017 x64 Native Tools Command Prompt as Administrator, and maneuver to the Boost folder.   
     - Type in bootsrap.bat, and press enter.   
     - Type in b2 --build-type=complete toolset=msvc-14.1 link=shared threading=multi runtime-link=shared address-model=64 --without-python -jxx  where xx is the number of cores to use for building.    
     - Two folders will be created, bin.2 and stage.   
     - Copy boost_1_66_0/stage/lib/\*.* to D:/Development/TrueReality/Ext/bin    
     - Copy boost_1_66_0/boost to D:/Development/TrueReality/Ext/include    
         
+ 3) JSONCpp  

     - Open CmakeLists.txt. After all the OPTION settings, after line 14, add SET (CMAKE_DEBUG_POSTFIX  "d")  
     - Run CMake   
     - Press Configure 
     - Select Visual Studio 15 2017 Win64, press Finish
     - In CMAKE change CMAKE_CONFIGURATION_TYPES to Debug;Release    
     - Change CMAKE_INSTALL_PREFIX to D:/Development/TrueReality/Ext (This is where my Ext folder is, you need to point your path to yours.)    
     - In BUILD, select BUILD_SHARED_LIBS and deselect BUILD_STATIC_LIBS   
     - In JSONCPP deselect JSONCPP_WITH_TEST, JSONCPP_WITH_POST_BUILD_UNITTEST, JSONCPP_WITH_PKGCONFIG_SUPPORT, and select JSONCPP_WITH_CMAKE_PACKAGE         
     - Press Configure, Press Generate.  
     - Open The Visual Studio Solution that is generated in VS. 
     - Go to BUILD>Batch Build, select ALL_BUILD Debug and Release, and click Build  
     - Go to BUILD>Batch Build, click Deselect All, select INSTALL Debug and Release, and click Build   
      
+ 4) Google Test 
     - Open CMakeLists.txt and add
           #Sets the postfix on libraries. 
           set (CMAKE_DEBUG_POSTFIX "d" CACHE STRING "Set Debug library postfix" FORCE)   
       on the line after project( googletest-distribution ) command. 
     - Run CMake 
     - Press Configure 
     - Select Visual Studio 15 2017 Win64, press Finish 
     - In BUILD select BUILD_GTEST, BUILD_SHARED_LIBS  
     - In CMAKE change CMAKE_CONFIGURATION_TYPES to Debug;Release  
     - Add /MP /D_SILENCE_TR1_NAMESPACE_DEPRECATION_WARNING on the end of CMAKE_CXX_FLAGS 
     - Change CMAKE_INSTALL_PREFIX to D:/Development/TrueReality/Ext (This is where my Ext folder is, you need to point your path to yours.) 
     - Press Configure, Press Generate.  
     - Open The Visual Studio Solution that is generated in VS. 
     - Go to BUILD>Batch Build, select ALL_BUILD Debug and Release, and click Build  
     - Go to BUILD>Batch Build, click Deselect All, select INSTALL Debug and Release, and click Build 
     - Go to your Ext folder, copy gmock_main.dll, gmock.dll, gtest_main.dll and gtest.dll and their debug versions from the lib folder to the bin folder. 

+ 5) FFMpeg
     - MSYS2  
         - Download and run the installer at ​http://msys2.github.io.   
         - Follow the instructions and install it in C:\workspace\windows\msys64 
         - Run MSys after installation 
         - Install required tools by typing in: pacman -S make gcc diffutils   
         - Rename C:\workspace\windows\msys64\usr\bin\link.exe to C:\workspace\windows\msys64\usr\bin\link_orig.exe, in order to use MSVC link.exe (naming conflict)    

     - YASM    
         - Download [yasm-<version>-win64.exe](http://yasm.tortall.net/Download.html) and move it to C:\workspace\windows     
         - Rename yasm-<version>-win64.exe to yasm.exe      
         - Add C:\workspace\windows to PATH environment variable (setx PATH "%PATH%;C:\workspace\windows)     

     - Launch msys2 shell from Visual Studio Code shell    
         - Run VS2017 x64 Native Tools Command Prompt in ADMIN mode    
         - Run C:\workspace\windows\msys64\msys2_shell.cmd -use-full-path :will open msys2 shell inheriting %PATH% from VS2017 prompt
         - Check path in MSYS by running: printenv PATH
         - Ensure that the cl and link point to MSVC in MSYS window by typing in: which cl and which link   
         - cd /c/path/to/ffmpeg   (or where ever it is installed)    
         - ./configure --toolchain=msvc --arch=x86_64 --enable-shared --enable-yasm --enable-asm --disable-static --prefix=/D/Development/TrueReality/Ext    
         - make -jxx (Where xx is the number of cores you have)
         - make install   
         - Delete the share folder that was created in D:/Development/TrueReality/Ext folder.      

         
+ 6) Zlib 1.2.11

     - Run CMake   
     - Press Configure 
     - Select Visual Studio 15 2017 Win64, press Finish
     - In CMAKE change CMAKE_CONFIGURATION_TYPES to Debug;Release    
     - Change CMAKE_INSTALL_PREFIX to D:/Development/TrueReality/Ext (This is where my Ext folder is, you need to point your path to yours.)
     - In INSTALL change all paths to point to your Ext folder.  C:\Program Files\Zlib\bin to D:/Development/TrueReality/Ext/bin, etc etc
     - Press Configure, Press Generate.  
     - Open The Visual Studio Solution that is generated in VS. 
     - Go to BUILD>Batch Build, select ALL_BUILD Debug and Release, and click Build  
     - Go to BUILD>Batch Build, click Deselect All, select INSTALL Debug and Release, and click Build
     - Delete the share folder that is created in Ext

+ 7) LibJpeg 9c   

     - Copy Win32.Mak from C:\Program Files (x86)\Microsoft SDKs\Windows\v7.1A\Include to jpeg-9c folder
     - Run VS2017 x64 Native Tools Command Prompt in Admin mode    
     - Navigate to the jpeg-9c folder
     - nmake -f makefile.vc setup-v15
     - Open the created jpeg.sln in VS2017, update the project
     - In the Configuration Manager, create a x64 profile, and set up an additional Debug build with file output that has a "d" "Target Name" $(ProjectName)d suffix. 
     - Remove NDEBUG from the Processor line in the debug profile 
     - Copy jpeg.lib and jpegd.lib to the D:\Development\TrueReality\Ext\lib folder  
     - Copy jconfig.h jdct.h jerror.h jinclude.h jmemsys.h jmorecfg.h jpegint.h jpeglib.h jversion.h to the D:\Development\TrueReality\Ext\include folder  


+ 8) LibTiff 4.0.9

     - Run CMake   
     - Press Configure 
     - Select Visual Studio 15 2017 Win64, press Finish
     - In CMAKE change CMAKE_CONFIGURATION_TYPES to Debug;Release 
     - Add /MP on the end of CMAKE_CXX_FLAGS   
     - Change CMAKE_INSTALL_PREFIX to D:/Development/TrueReality/Ext (This is where my Ext folder is, you need to point your path to yours.)
     - Press Configure, Press Generate.  
     - Open The Visual Studio Solution that is generated in VS. 
     - Go to BUILD>Batch Build, select ALL_BUILD Debug and Release, and click Build  
     - Go to BUILD>Batch Build, click Deselect All, select INSTALL Debug and Release, and click Build 
     - Delete the share folder that is created in Ext    


+ 9) LibPng 1.6.32 

     - Run CMake   
     - Press Configure 
     - Select Visual Studio 15 2017 Win64, press Finish
     - In CMAKE Add /MP on the end of CMAKE_C_FLAGS   
     - Change CMAKE_INSTALL_PREFIX to D:/Development/TrueReality/Ext (This is where my Ext folder is, you need to point your path to yours.)    
     - In PNG uncheck PNG_TESTS
     - Press Configure, Press Generate.  
     - Open The Visual Studio Solution that is generated in VS. 
     - Go to BUILD>Batch Build, select ALL_BUILD Debug and Release, and click Build  
     - Go to BUILD>Batch Build, click Deselect All, select INSTALL Debug and Release, and click Build 
     - Delete the share folder that is created in Ext    


+ 10) GDAL 2.2.4
     - Download GDAL 2.2.4
     - Run VS2017 x64 Native Tools Command Prompt in Admin mode
     - Navigate to the GDAL folder
     - Type in: generate_vcxproj.bat 15.0 64 gdal_vs2017
     - Open VS2017 and open the created gdal_vs2017.vcxproj project file
     - Save the solution
     - Go to BUILD>Batch Build, select Release, and click Build  
     - After the build is complete, go to the GDAL folder, open nmake.opt and edit GDAL_HOME to say: GDAL_HOME = "C:\MyMainData\Development\TrueReality\Ext"  (but with your Ext path)


     - nmake -f makefile.vc MSVC_VER=1910 WIN64=1 devinstall



```
#!c++
+ 10) GDAL 2.1.3 (Still in the works)
     
     - In the file nmake.opt change MSVC_VER=1500 to MSVC_VER=1900   
     - Change: CXX_PDB_FLAGS=/Zi /Fd$(GDAL_ROOT)\gdal$(VERSION).pdb    
        to:    
               !IFNDEF DEBUG   
               CXX_PDB_FLAGS=/Zi /Fd$(GDAL_ROOT)\gdal$(VERSION).pdb   
               !ELSE   
               CXX_PDB_FLAGS=/Zi /Fd$(GDAL_ROOT)\gdal$(VERSION)d.pdb   
               !ENDIF   
     - Find OPTFLAGS and add /MP to the end of both of the OPTFLAGS lines for multi-core build    
     - Uncomment WIN64=YES in nmake.opt  
     - Replace GDAL_DLL =	gdal$(VERSION).dll with:         
              !IFNDEF DEBUG     
              GDAL_DLL =       gdal$(VERSION).dll    
              !ELSE      
              GDAL_DLL =       gdal$(VERSION)d.dll      
              !ENDIF     
     - Replace GDALLIB	=    $(GDAL_ROOT)/gdal_i.lib with:   
              !IFNDEF DEBUG     
              GDALLIB =       $(GDAL_ROOT)/gdal_i.lib     
              !ELSE      
              GDALLIB =       $(GDAL_ROOT)/gdal_id.lib     
              !ENDIF 
     - Replace GDALLIB	=    $(GDAL_ROOT)/gdal.lib with:   
              !IFNDEF DEBUG     
              GDALLIB =       $(GDAL_ROOT)/gdal.lib    
              !ELSE      
              GDALLIB =       $(GDAL_ROOT)/gdald.lib     
              !ENDIF   
     - In file makefile.vc change if exist gdal_i.lib del gdal_i.\* to if exist $(GDALLIB) del gdal_i\*.\*    
     - Change:      
           if exist gdal.lib del gdal.lib   
           lib /nologo /out:gdal.lib $(LIBOBJ)    
        to:    
           !IFNDEF DEBUG      
           if exist gdal.lib del gdal.lib    
           lib /nologo /out:gdal.lib $(LIBOBJ)    
           !ELSE       
           if exist gdald.lib del gdald.lib    
           lib /nologo /out:gdald.lib $(LIBOBJ)    
           !ENDIF        
     - Change:      
           if exist gdal.lib del gdal.lib      
           if exist $(GDAL_DLL) del $(GDAL_DLL)    
           if exist $(GDAL_DLL).manifest del $(GDAL_DLL).manifest    
           if exist gdal_i.lib del gdal_i.*        
        to:    
           !IFNDEF DEBUG     
           if exist gdal.lib del gdal.lib    
           if exist gdal$(VERSION).dll del gdal$(VERSION).dll    
           if exist gdal_i.lib del gdal_i.\*    
           if exist gdal.dll.manifest del gdal.dll.manifest    
           !ELSE       
           if exist gdald.lib del gdald.lib    
           if exist gdal$(VERSION)d.dll del gdal$(VERSION)d.dll    
           if exist gdal_id.lib del gdal_id.\*    
           if exist gdald.dll.manifest del gdald.dll.manifest    
           !ENDIF   
     - Change: cp gdal.lib port\\\*.h gcore\\\*.h ogr\\\*.h $(DISTDIR) to: cp $(GDALLIB) port\\\*.h gcore\\\*.h ogr\*.h $(DISTDIR)    
     - Change:  
           /out:$(GDAL_DLL) /implib:gdal_i.lib $(LINKER_FLAGS)    
          if exist $(GDAL_DLL).manifest mt -manifest $(GDAL_DLL).manifest -outputresource:$(GDAL_DLL);2    
        to:  
           !IFNDEF DEBUG    
           /out:$(GDAL_DLL) /implib:gdal_i.lib $(LINKER_FLAGS)    
           if exist gdal$(VERSION).dll.manifest mt -manifest gdal$(VERSION).dll.manifest -outputresource:gdal$(VERSION).dll;2      
           !ELSE    
           /out:$(GDAL_DLL) /implib:gdal_id.lib $(LINKER_FLAGS)    
	   if exist gdal$(VERSION)d.dll.manifest mt -manifest gdal$(VERSION)d.dll.manifest -outputresource:gdal$(VERSION)d.dll;2   
           !ENDIF     
     - Change: copy gdal_i.lib $(LIBDIR) to: copy $(GDALLIB) $(LIBDIR)    

     - In file makegdal_gen.bat, find two lines that say:     
            echo     ^<PlatformToolset^>v120^</PlatformToolset^>            >> %_mainfile_%      
       and change them to say:      
            echo     ^<PlatformToolset^>v140^</PlatformToolset^>            >> %_mainfile_%     
     - In file ./apps/makefile.vc change LIBS	=	$(GDAL_ROOT)\gdal_i.lib to  LIBS	=	$(GDALLIB) and move it after the !INCLUDE line.     
     - Open a command prompt and navigate to the gdal folder
     - Type in and run: makegdal_gen.bat 14.0 64 gdal14
     - Open gdal14.vcxproj in VS2015
     - Go to Project>Properties>NMake, select the DEBUG Configuration, and add DEBUG=1 to the end of every command line argument in General    
     - There are still configuration problems with this project, so you will need to Clean, Build as Release, copy the files. Clean, Build as Debug, copy the files. 
     - Clean the project, run the Debug build.      
     - Copy gdal201d.* to D:\Development\TrueReality\Ext\bin   
     - Copy gdal_\*.\* and gdald.lib to D:\Development\TrueReality\Ext\lib    
     - Copy port\\\*.h, gcore\\\*.h, alg\\\*.h, ogr\\\*.h, frmts\\mem\\memdataset.h, frmts\\raw\\rawdataset.h, frmts\\vrt\\\*.h, ogr\\ogrsf_frmts\\\*.h, gnm\\\*.h, apps\\gdal_utils.h to D:\\Development\\TrueReality\Ext\include
     - Clean the project, run the Release build. 
     - Copy gdal201.\* to D:\Development\TrueReality\Ext\bin   
     - Copy gdal_\*.\* and gdal.lib to D:\Development\TrueReality\Ext\lib    
```
	
+ 11) OpenSceneGraph 3.4.1    

     - Run CMake   
     - Press Configure
     - Select Visual Studio 15 2017 Win64, press Finish 
     - In CMAKE change CMAKE_CONFIGURATION_TYPES to Debug;Release 
     - Change CMAKE_INSTALL_PREFIX to D:/Development/TrueReality/Ext (This is where my Ext folder is, you need to point your path to yours.)
     - Turn off OSG_USE_FLOAT_BOUNDINGBOX and OSG_USE_FLOAT_BOUNDINGSPHERE
     - In WIN32 turn on WIN32_USE_MP   
     - Press Configure, Press Generate.    
     - Open The Visual Studio Solution that is generated in VS.
     - There is an error in Plugins png project. Go to its properties, Release configuration, go to Linker>Input>Additional Dependencies, and remove optimized.lib debug.lib and libpng16d.lib from the list.   
     - Go to BUILD>Batch Build, select ALL_BUILD Debug and Release, and click Build  
     - Go to BUILD>Batch Build, click Deselect All, select INSTALL Debug and Release, and click Build   