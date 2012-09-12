# Under construction...

## RedHat:

## Mac OSX:
Currently, CView can be built on Mac OSX using Mac Ports to get some of the CView dependancies.  No installer has yet been made for Mac, but that is on the todo list.

## Windows:
There is a windows executable installer you can download from https://sourceforge.net/projects/cviewpackages/

## Windows build instructions:
1. Install GNUstep MSYS System, GNUstep Core, and GNUstep Devel from http://www.gnustep.org/experience/Windows.html
1. Install git and cmake
1. Open the GNUstep shell (Start->GNUstep->Shell)
1. Checkout the cview repository (git clone https://github.com/EMSL-MSC/cview.git)
1. run:
   a. mkdir builld
   b. cd build
   c. cmake -G "MSYS Makefiles" /path/to/cview-git/repository
   d. make
      (wait a long time for things to build)
   e. make package
      (to make the cview executable installer)`

