The ViewRay Field Uniformity-Timing Check loads Monte Carlo treatment planning data from the ViewRay&trade; Treatment Planning System and compares it to measured Sun Nuclear IC Profiler&trade; data to compare the field uniformity (field size, flatness, symmetry, etc) and evaluate the source positioning and timing accuracy.  Because the ViewRay system uses Cobalt-60, variations flatness and symmetry are the result of changes in source shuttling. Beam flatness is computed as the difference in maximum and minimum signal divided by the sum of the maximum and minimum over the central 80% of the field defined by the Full Width Half Maximum (FWHM) along the MLC X and Y central axes. Beam symmetry is computed as the difference in area under the central 80% profile (MLC X or MLC Y) to the right and left of field center, divided by twice the sum of the right and left areas. 

When measuring data with IC Profiler, it is assumed that the profiler will be positioned with the electronics pointing toward IEC+Z for a 90 degree gantry angle for 30 seconds of beam on time. The Monte Carlo data assumes that a symmetric 27.3 cm x 27.3 cm is delivered through the front of the IC Profiler.  The IC Profiler data must be saved in Multi-Frame format.

IC Profiler is a trademark of Sun Nuclear Corporation.  MATLAB&reg; is a registered trademark of MathWorks Inc.  ViewRay is a registered trademark of ViewRay Incorporated.

## Guided Tour

The following wiki pages contain additional information about this application.  Additional documentation can be found within the source code.

* [[Computation Methods]]: here you will find details on the algorithms and methods used by this application 
* [[Development Concepts]]
* [[Installation and Use]]
* [[Measurement Instructions]]
* [[Requirements Specifications]]
* [[Software Compatibility]]
* [[Traceability Matrix]]
* [[Troubleshooting]]
* [[Unit Testing]]
