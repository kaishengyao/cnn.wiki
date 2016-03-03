# Welcome to the CNN wiki!

## Builds
### How to build double precision
CNN by default use single (float) precision. To build a double precision, uncomment the following macro in cnn/macros.h

    //    #define USE_DOUBLE

After this, recompile your code. 

## Profiling
### How to generate pdb file for release build
First need to setup in Visual Studio as follows. Then, build with release mode. The pdb file is in the same directory as exe. When doing profiling, use Analyze->Profile->Attach. 

    Linker->Debugging->Generate Debug Info = Yes (/DEBUG)
    Linker->Optimization->Reference = Yes (/OPT:REF)



## versions
v0.5 : naacl 2016 submission uses this version. 
