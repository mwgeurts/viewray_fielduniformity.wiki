The following sections describe the file formats, MATLAB releases and toolboxes, and Operating Systems validated with this application. Software compatibility is tested by executing the automated unit test harness in each MATLAB release on each Operating System.  The unit test results from the primary test platform are documented on the [[Unit Testing]] page.  Refer to [[Development Concepts]] for more information on how the test platform is designed.

## Contents

* [SNC Profiler](snc-profiler)
* [MATLAB Toolboxes](matlab-toolboxes)
* [Operating Systems and MATLAB Releases](operating-systems-and-matlab-releases)

## SNC Profiler

| Feature | Version |
|---------|---------|
| SNC IC Profiler | 3.3.1 |
| PRM File Export | 25 |

## MATLAB Toolboxes

| Toolbox | Required | Function |
|---------|----------|----------|
| Statistics | Required | `corr()` function used for reference profile matching |
| Image Processing | Required | `dicominfo()` and `dicomread()` functions used for loading DICOM reference data |
| Parallel Computing | Optional | `gpuDevice()`, `gpuArray()`, and `interp1()` used for GPU interpolation during Gamma computation |

## Operating Systems and MATLAB Releases

| MATLAB | OSX 10.10 | Windows 8 | Windows 7 | Ubuntu 14 | Ubuntu 12 |
|--------|-----------|-----------|-----------|-----------|-----------|
| R2015a | Validated |  |  |  |  |
| R2014b | Validated |  | Validated |  |  |
| R2014a | Validated |  | Validated |  |  |
| R2013b |  |  |  |  |  |
| R2013a |  |  |  |  |  |
| R2012b |  |  |  |  |  |
| R2012a |  |  |  |  |  |