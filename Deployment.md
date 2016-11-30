ASL deployment on different hardware platforms.

## OpenCL drivers known to have problems

### Intel

- Driver: [OpenCL™ Runtime for Intel® CPU](https://software.intel.com/en-us/articles/opencl-drivers)
- Affected version(s): 14.2 CL_DRIVER_VERSION 1.2.0.82248
- Supported OpenCL version: OpenCL 1.2 (Build 8)
- Hardware: Intel(R) Core(TM) i5-4200U CPU @ 1.60GHz
- OS: [Arch Linux](https://www.archlinux.org/)
- Package: [intel-opencl-runtime](https://aur.archlinux.org/packages/intel-opencl-runtime/)
- Error: Segmentation Fault
- Workaround: use [Beignet](https://freedesktop.org/wiki/Software/Beignet/).

### Nvidia

- Driver: Nvidia (with bumblebee)
- Hardware: GeForce 840M
- OS: Fedora 24

### POCL

- Driver: [POCL](http://portablecl.org/)
- Error: Segmentation Fault
- Affected version(s): 0.10, 0.14