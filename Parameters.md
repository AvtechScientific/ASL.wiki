# 5.1 Input parameters

The application reads its configuration parameters from the command line or from the “parameters.ini” file that it assumes to reside in the working folder. The working folder, which  is where all the file input and output occurs, can be defined in three ways: (1) through the command line option “-folder”; (2) as a singleton command line parameter; or (3) a default value which is the folder “Default” under the current directory of execution.  It is recommended to use a separate folder with a relevant descriptive name for each set of simulation parameters.

In addition, the computation device must be defined as described in Appendix C.

Command line options
BrainShift accepts a variety of command line options for operation, all of them can be listed using “--help” or, in short, “-h” option. Below you can find the output of the “brainShift --help” command:


	Usage: brainShift [WORKING_FOLDER] [OPTION]...

	Generic options:
	  -h [ --help ]              		display this help and exit
	  -v [ --version ]           		display version and exit
	  -d [ --devices ]           	display available devices and exit
	  -f [ --folder ] arg (=Default) 	path to the working folder that contains configuration file - parameters.ini
	  -c [ --check ]             		check configuration for consistency and exit

	Configuration options:
	  --dt arg (=1.0000000000000001e-05) 	time step
	  --simulation_time arg (=0.002) 		simulation time
	  --output_interval arg (=0.0001)		output interval
	  --bulk_modulus arg (=2500000)  		bulk modulus
	  --shear_modulus arg (=1000000) 		shear modulus
	  --rho arg (=900)               			density
	  --brain_file arg (=brain.vti)  			brain shape file
	  --skull_file arg (=skull.vti)  			skull shape file
	  --init_file arg                			initialization file
	  --g arg (=-9.8 -1 0 )          			gravity vector

	Copyright © Avtech Scientific <http://avtechscientific.com/>

The options can be divided into two groups: generic options and configuration options. The first group displays useful auxiliary information about the software and the hardware deployed.  The the second group sets the simulation configuration parameters.  All the parameters with their descriptions, alternative names and default values are listed in the table above.  Next, we describe some of the parameters in detail.

## Parameters file

All the simulation configuration parameters mentioned in previous section can be set within a file named “parameters.ini” located in the working folder.  Parameter values passed directly in the command line override values in the file. A typical parameters.ini file can be found in Appendix A.


# Appendix A. parameters.ini file

	# Brain Shift Simulator

	# All lengths and positions values are in mm
	# mu0 is the instantaneous shear modulus in undeformed state [Pa]

	# Files
	# init_file = data.abd
	skull_file = skull.vti
	brain_file = brain.vti

	# Physics
	# g = -9.8 -1 0

	# Numerics
	dt = 1e-5
	simulation_time = 2e-3
	output_interval = 1e-4

	# Media
	shear_modulus = 1.e6
	bulk_modulus = 2.5e6
	rho = 900



# Appendix C. Computation devices
The available computation devices, i.e. the computer hardware usable by the brainShift simulator, can be listed using “brainShift --devices”. A typical output can look as follows:

	brainShift 0.1

	Platform: Advanced Micro Devices, Inc.
	Number of devices: 1
	    Intel(R) Core(TM)2 Duo CPU 	T5550  @ 1.83GHz

	Default device: Advanced Micro Devices, Inc., Intel(R) Core(TM)2 Duo CPU 	T5550  @ 1.83GHz

	Copyright © Avtech Scientific <http://avtechscientific.com/>

This information is useful for performance benchmarking and comparison of different computer systems. In addition, it can be used to define the default platform and default device in the “asl.ini” file as follows.

BrainShift utilizes "Avtech Scientific Library" (ASL) for its numerical modeling. ASL is configured through “asl.ini” file which has to reside in the same folder as the brainShift executable file. “asl.ini” has only two configuration parameters: platform of the device to be used by default for computation, device to be used by default for computation. The names of all available platforms and their devices can be listed by invoking "brainShift --devices". Below one can find a typical asl.ini file.

	# ASL configuration file

	platform = Advanced Micro Devices, Inc.
	device = Intel(R) Core(TM)2 Duo CPU     T5550  @ 1.83GHz


