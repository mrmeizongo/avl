# AVL Overview

## Summary Description

AVL is a program for the aerodynamic and flight-dynamic analysis of rigid aircraft
of arbitrary configuration. It employs an extended vortex lattice model for
the lifting surfaces, together with a slender-body model for fuselages and nacelles.
General nonlinear flight states can be specified. The flight dynamic analysis
combines a full linearization of the aerodynamic model about any flight state,
together with specified mass properties.


### Extended Vortex-Lattice Model
Aerodynamic Components
* Lifting surfaces
* Slender bodies

Configuration definition
* Keyword-driven geometry input file
* Defined sections with linear interpolation
* Section properties
    * camberline is NACA xxxx, or from airfoil file
    * control deflections
    * parabolic profile drag polar, Re-scaling
* Scaling, translation, rotation of entire surface or body
* Duplication of entire surface or body

Singularities
* Horseshoe vortices (surfaces)
* Source+doublet lines (bodies)
* Finite-core option

Discretization
* Uniform
* Sine
* Cosine
* Blend

Control deflections
* Via normal-vector tilting
* Leading edge or trailing edge flaps
* Flaps independent of discretization

General freestream description
* alpha,beta flow angles
* p,q,r aircraft rotation components
* Subsonic Prandtl-Glauert compressibility treatment

Aerodynamic outputs
* Aerodynamic forces and moments, in body or stability axes
* Trefftz-plane induced drag analysis
* Force and moment derivatives w.r.t. angles, rotations, controls

### Trim Calculation

* Operating variables
    * alpha,beta
    * p,q,r
    * control deflections
* Constraints
    * direct constraints on variables
    * indirect constraints via specified CL, moments
* Multiple trim run cases can be defined, saved, recalled

### Mass Properties

* Optional mass definition file (for trim setup, eigenmode analysis)
    * User-chosen units
    *  Itemized component location, mass, inertias
* Trim setup of constraints
    * level or banked horizontal flight
    * steady pitch rate (looping) flight

### Eigenmode analysis

* Predicts flight stability characteristics
* Rigid-body, quasi-steady aero model
* Eigenvalue root progression with a parameter
* Display of eigenmode motion in real time
* Output of dynamic system matrices

## Release Conditions

AVL is released under the GNU General Public License.
By downloading the software you agree to abide by the GPL conditions.
The most important conditions are:
You may copy, modify and redistribute AVL or its modifications freely.
Any such redistributions must be done under the terms of the GPL, else the permission is withdrawn.


## General

AVL and its plot library should compile on any Unix-like system (Linux, MacOSX) with normal Fortran (f77/f90), C, and X-Windows support.

When using AVL and the plot library on MacOSX you will need to install an
X server.  Install XQuartz from https://www.xquartz.org.  This also provides all the X libraries that are needed to build X applications.

AVL can also be built for Windows using the MinGW or MSYS2 compilers and tools
(see below).


## Build sequence

1) Build the plot library in  ./plotlib  ...

 % cd plotlib  
 % make (displays current make options for system (gfortran,ifort,mingw)  
 % make (system)          (creates libPlt.a)  

 Or if that does not work...  
 % edit Makefile and config.make for your system (set compiler flags for your system)  
 % make                   (creates libPlt.a)  


2) Build Eispack library in ./eispack  ...

 % cd eispack  
 % make -f Makefile.xxx   (where xxx is gfortran, ifort or mingw)  

 Or if that does not work...  
 % edit Makefile.xxx  (set compiler flags for your system)  
 % make           (creates eispack.a)  

3) Build AVL in ./bin  ...

 % cd bin  
 % make -f Makefile.xxx avl   (where xxx is gfortran, ifort or mingw)  

 Or if that does not work...  
 % edit Makefile.xxx and save as Makefile  (set compiler flags for your system)  
 % make avl  


The executable will appear in the bin/ directory.


### Documentation

User Guide is in the  avl_doc.txt  file.  If impatient, you can just
run AVL in the runs/ directory, which contains a few input files:

 % cd runs  
 % ../bin/avl vanilla  

The files  session1.txt, session2.txt  contain keyboard input examples.


### Graphic Notes for X-windows

The plot library for X-windows does not refresh the plot windows on expose 
events (i.e. when the window is covered and then uncovered).  Proper operation
assumes that the optional X backing store is enabled.

The backing store has more recently enabled but if it has not been turned
on in current (Linux, typically) X installations the backing store can be 
enabled by adding a line to your X configuration file (typically found in 
/etc/X11/xorg.conf).  The line should be added to the Device Section and looks
like this:
   Option "BackingStore" "True"

This shows the Device section from my xorg.conf file with the backing store 
enabled.  Note that you will have your own Identifier and Driver lines, 
just add the Option line.

Section "Device"
    Identifier  "Miserable Old SVGA"
    Driver      "miserable"
    Option	"BackingStore"	"True"
EndSection

You probably need to restart the X server before this works (try just logging 
out or rebooting).


## Notes for Windows

AVL can be built for Windows using either the MinGW or MSYS2 GNU tools or with
the Intel fortran and Microsoft C compiler.  Further details on this are found
in notes in the misc directory.