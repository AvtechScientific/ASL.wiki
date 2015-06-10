
The latest version of this document can be found at <https://github.com/AvtechScientific/ASL/wiki/User-Guide>.

# Introduction

## What is ASL

__Advanced Simulation Library (ASL)__ is a free and open source multiphysics simulation software package. Its computational engine is based, among others, on the [Lattice Boltzmann Methods](http://en.wikipedia.org/wiki/Lattice_Boltzmann_methods) and is written in [OpenCL](http://en.wikipedia.org/wiki/OpenCL) which enable [extraordinarily efficient deployment](http://asl.org.il/benchmarks) on a variety of massively parallel architectures, ranging from inexpensive FPGAs, DSPs and GPUs up to heterogeneous clusters and supercomputers. The engine is hidden entirely behind C++ classes, so that no OpenCL knowledge is required from application programmers. ASL can be utilized to model various coupled physical and chemical phenomena and employed in a multitude of fields: computational fluid dynamics, virtual sensing, industrial process data validation and reconciliation, image-guided surgery, computer-aided engineering, high-performance scientific computing, etc..

## Implemented features

See [ASL features](http://asl.org.il/features).

## Getting help

- [Website](http://asl.org.il)
- [Mailing lists](http://asl.org.il/support)
- [Issue tracker](https://github.com/AvtechScientific/ASL/issues)
- [Commercial support](http://avtechscientific.com/services)

## Wiki/User Guide

The _User Guide_ can be converted from the Markdown into other formats like html, pdf, odt, etc., using [Pandoc](http://johnmacfarlane.net/pandoc/): `pandoc User-Guide.md -o User-Guide.html`

## Distributed documentation

ASL is distributed with a _Developer Guide_ that can be found in the `doc` directory.

The _Developer Guide_ can be generated using [Doxygen](http://doxygen.org) locally from the source code's comments by executing `doxygen` from within the `doc/Developer-Guide` directory of the ASL distribution. Graphviz is needed as well.

On Debian/Ubuntu it can be installed like this:
`apt-get install doxygen graphviz`

[MathJax](http://www.mathjax.org/) is used by Doxygen to display formulas. By default the Javascript is loaded from their CDN but it also can be installed locally (the `MATHJAX_RELPATH` in the Doxyfile has to be changed accordingly).


# Getting started with ASL

## Installation

1. Install [cmake](http://cmake.org) (BSD License) and the required libraries:
	- [OpenCL](https://www.khronos.org/opencl) (OpenCL Specification License)
	- [C++ bindings for OpenCL](https://www.khronos.org/registry/cl/api/1.1/cl.hpp) (OpenCL Specification License)
	- [boost](http://www.boost.org) (Boost Software License)
	- [VTK](http://vtk.org) (BSD License)
	- optional: [matio](https://sourceforge.net/projects/matio) (BSD License)
2. Download and extract the [ASL source code archive](https://github.com/AvtechScientific/ASL/releases/latest).
3. Create a build directory: `mkdir build-asl; cd build-asl`
4. Use [cmake generator](http://www.cmake.org/cmake/help/v3.2/manual/cmake-generators.7.html) to produce Makefiles: `cmake -G "Unix Makefiles" ../ASL` or project files for your IDE (Visual Studio, Xcode, Eclipse, etc.): `cmake -G "Visual Studio 10" ../ASL`
5. Run make (as root if installing into default destination `/usr/local`): `make install` (installation destination can be changed: `cmake -DCMAKE_INSTALL_PREFIX=/some/path/test/install ..`).

## Running an example

1. Go to tests: `cd test/testPhysics/flow/locomotive_in_tunnel`
2. Copy sample ASL configuration file: `cp ../../../../../ASL/test/input_data/asl.ini .`
3. Copy the .stl input file: `cp ../../../../../ASL/test/input_data/locomotive.stl .`
4. Run: `./locomotive_in_tunnel`
5. Post-processing: [step by step example](https://github.com/AvtechScientific/ASL/wiki/User-Guide#post-processing).

## Writing your own code using ASL

1. As long as the User Guide is not complete, the best way to get started with ASL is to learn the [examples](http://asl.org.il/doc/Developer-Guide/examples.html) distributed in the `test/testPhysics` directory. For better understanding of the underlying concepts the [Developer Guide](http://asl.org.il/doc/Developer-Guide/) can be studied.
2. To build your program using `cmake` see e.g. `test/testPhysics/flow/CMakeLists.txt`
3. To build your program with tools others than `cmake` run `make VERBOSE=1` and/or consult `CMakeCache.txt` to get better understanding of the compiler flags, library paths and dependencies involved. The output of `make install` shows the location of installed public include headers and libraries (by default: `/usr/local/include/asl-X.Y.Z` and `/usr/local/lib`).
4. ASL uses [Semantic Versioning](http://semver.org/) to make dependency management easy.


# Fundamental data types

# Implemented fluid models

# Defining boundary conditions

# Interfacing with other software, file formats

VTK/ParaView, MATLAB:

- [import file formats](http://asl.org.il/doc/Developer-Guide/group___i_o.html): .stl .vtp .vtk .vti .mnc .dcm
- [export file formats](http://asl.org.il/doc/Developer-Guide/group___i_o.html): .vti .mat


# Utilities

## Parameters Manager

`ParamatersManager` class facilitates the input of application paramters from the command line and/or from file.
An application reads its configuration parameters from the command line or from the `parameters.ini` file that it assumes to reside in the working folder. The working folder, which is where all the file input and output occurs, can be defined in three ways: (1) through the command line option `-folder`; (2) as a singleton command line parameter; or (3) a default value which is the folder `Default` under the current directory of execution.  It is recommended to use a separate folder with a relevant descriptive name for each set of simulation parameters.

In addition, the computation device must be defined as described later on.

## Command line options

Example `multicomponent_flow` program, shown bellow, accepts a variety of command line options for operation, all of them can be listed using `--help` or, in short, `-h` option. Output of the `multicomponent_flow --help` command:

```
Usage: multicomponent_flow [WORKING_FOLDER] [OPTION]...

Generic options:
  -h [ --help ]                  display this help and exit
  -v [ --version ]               display version and exit
  -d [ --devices ]               display available devices and exit
  -f [ --folder ] arg (=Default) path to the working folder that contains 
                                 configuration file - parameters.ini
  -c [ --check ]                 check configuration for consistency and exit

Configuration options:
  --dx arg (=0.00050000000000000001)    space step
  --dt arg (=1)                         time step
  --simulation_time arg (=0.002)        simulation time
  --output_interval arg (=0.0001)       output interval
  --nu arg (=2.4999999999999999e-08)    viscosity
  --tubeL arg (=0.25)                   tube's length
  --tubeD arg (=0.050000000000000003)   tube's diameter
  --pumpL arg (=0.025000000000000001)   pump's length
  --pumpD arg (=0.029999999999999999)   pump's diameter
  --oil_in_velocity arg (=0.080000000000000002)
                                        flow velocity in the oil input
  --water_in_velocity arg (=0.16)       flow velocity in the water input
  --gas_in_velocity arg (=0.10000000000000001)
                                        flow velocity in the gas input
```

The options can be divided into two groups: generic options and configuration options. The first group displays useful auxiliary information about the software and the hardware deployed. The the second group sets the simulation configuration parameters. All the parameters with their descriptions, alternative names and default values are listed in the table above. Next, we describe some of the parameters in detail.

## Parameters file

All the simulation configuration parameters mentioned in previous section can be set within a file named `parameters.ini` located in the working folder. Parameter values passed directly in the command line override values in the file. A typical `parameters.ini` file looks as follows:

```
# Brain Shift Simulator

# All lengths and positions values are in mm
# mu0 is the instantaneous shear modulus in undeformed state [Pa]

# Files
skull_file = skull.vti
brain_file = brain.vti

# Physics
g = -9.8 -1 0

# Numerics
dt = 1e-5
simulation_time = 2e-3
output_interval = 1e-4

# Media
shear_modulus = 1.e6
bulk_modulus = 2.5e6
rho = 900
```


## Computation devices

The available computation devices, i.e. the computer hardware usable by an application, can be listed using `--devices` option. A typical output can look as follows:

```
pitot_tube_ice 0.1

Platform: Advanced Micro Devices, Inc.
Number of devices: 2
	Tahiti
	AMD FX(tm)-6300 Six-Core Processor

Default device: Advanced Micro Devices, Inc., Tahiti
```

This information is useful for performance benchmarking and comparison of different computer systems. In addition, it can be used to define the default platform and default device in the `asl.ini`.

ASL is configured through `asl.ini` file which has to reside in the same folder as the application's executable file. `asl.ini` has only two configuration parameters: platform of the device to be used by default for computation, device to be used by default for computation. If desired platform and device are not detected the user will be warned and the automatically found device will be used. Below one can find a typical `asl.ini` file.

```
# ASL configuration file

platform = Advanced Micro Devices, Inc.
device = AMD FX(tm)-6300 Six-Core Processor
```


# Post-processing

Post-processing can be done using [ParaView](http://paraview.org).

## Locomotive in tunnel - step by step example

### Loading State File

Proper paths for the following files need to be provided on state file loading:

1. locomotive_in_tunnel_*.vti - VTK output files.
2. locomotive.stl - surface geometry file (is distributed in the `test/input_data`).

Sample state file: [locomotive_in_tunnel.pvsm](media/locomotive_in_tunnel/locomotive_in_tunnel.pvsm) (tested on Linux, ParaView 4.0.1 64-bit).

[![Loading state file](media/locomotive_in_tunnel/1_LoadState.png)](media/locomotive_in_tunnel/1_LoadState.png)

### Filters

[![Filters](media/locomotive_in_tunnel/2_Filters.png)](media/locomotive_in_tunnel/2_Filters.png)

[![ExtractSubset1](media/locomotive_in_tunnel/3_ExtractSubset1.png)](media/locomotive_in_tunnel/3_ExtractSubset1.png)

[![Tunnel](media/locomotive_in_tunnel/4_Tunnel.png)](media/locomotive_in_tunnel/4_Tunnel.png)

[![F](media/locomotive_in_tunnel/5_F.png)](media/locomotive_in_tunnel/5_F.png)

[![InsideTunnel](media/locomotive_in_tunnel/6_InsideTunnel.png)](media/locomotive_in_tunnel/6_InsideTunnel.png)

[![Slice2](media/locomotive_in_tunnel/7_Slice2.png)](media/locomotive_in_tunnel/7_Slice2.png)

[![Contour1](media/locomotive_in_tunnel/8_Contour1.png)](media/locomotive_in_tunnel/8_Contour1.png)

[![Calculator1](media/locomotive_in_tunnel/9_Calculator1.png)](media/locomotive_in_tunnel/9_Calculator1.png)

[![Contour2](media/locomotive_in_tunnel/10_Contour2.png)](media/locomotive_in_tunnel/10_Contour2.png)

[![ComputeDerivatives1](media/locomotive_in_tunnel/11_ComputeDerivatives1.png)](media/locomotive_in_tunnel/11_ComputeDerivatives1.png)

[![Calculator2](media/locomotive_in_tunnel/12_Calculator2.png)](media/locomotive_in_tunnel/12_Calculator2.png)

[![13_CellDatatoPointData1](media/locomotive_in_tunnel/13_CellDatatoPointData1.png)](media/locomotive_in_tunnel/13_CellDatatoPointData1.png)

[![Contour3](media/locomotive_in_tunnel/14_Contour3.png)](media/locomotive_in_tunnel/14_Contour3.png)

[![StreamTracer1](media/locomotive_in_tunnel/15_StreamTracer1.png)](media/locomotive_in_tunnel/15_StreamTracer1.png)

[![Tube1](media/locomotive_in_tunnel/16_Tube1.png)](media/locomotive_in_tunnel/16_Tube1.png)

[![Locomotive_SantaFe_stl](media/locomotive_in_tunnel/17_Locomotive_SantaFe_stl.png)](media/locomotive_in_tunnel/17_Locomotive_SantaFe_stl.png)


