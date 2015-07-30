ASL deployment on different hardware platforms.

## OpenCL drivers known to have problems

### Intel

- Driver: [OpenCL™ Runtime 14.2 for Intel® CPU](https://software.intel.com/en-us/articles/opencl-drivers)
- Supported OpenCL version: OpenCL 1.2 (Build 8)
- Hardware: Intel(R) Core(TM) i5-4200U CPU @ 1.60GHz
- OS: [Arch Linux](https://www.archlinux.org/)
- Package: [intel-opencl-runtime](https://aur.archlinux.org/packages/intel-opencl-runtime/)
- Error: Segmentation Fault
- Cause: Following C++ code - `cl_context_properties cps = getContext(queue).getInfo<CL_CONTEXT_PROPERTIES>()[1];`
