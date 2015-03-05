The following steps illustrate how to acquire and process 90 degree SNC IC Profiler measurements on the ViewRay MRIdian treatment system.  Similar measurements may be acquired at different gantry angles using the same reference profile so long as the IC Profiler is set up the same way relative to the entrance beam.  

## Contents

* [Set up the IC Profiler](#set-up-the-ic-profiler)
* [Orient the IC Profiler in the Sagittal Position](#orient-the-ic-profiler-in-the-sagittal-position)
* [Analyze Field Uniformity Data](#analyze-field-uniformity-data)

## Set up the IC Profiler

1. Attach the SNC IC Profiler to the IC Profiler jig
2. Connect the IC Profiler to the Physics Workstation using the designated cable
3. Launch the __SNC Profiler__ software on the Physics Workstation
4. Select the most recent __Dose calibration__ from the dropdown box
5. Select the most recent __array Calibration__ from the dropdown box
6. Verify the mode is __continuous__ by clicking the __Control__ menu

## Orient the IC Profiler in the Sagittal Position

1. Place the SNC Profiler jig on the couch at virtual isocenter and orient the jig in the Sagittal orientation, as shown
  1. The top of the profiler will be facing the IEC+X axis
  2. The electronics will be on the facing upwards (IEC+Y axis)
  3. Place an aluminum level on the front face of the IC Profiler
  4. Verify the profiler is parallel with the IEC Sagittal plane
  5. Use the leveling feet on the jig to adjust if necessary
  6. Laterally adjust the jig until the overhead IEC X laser is aligned to the front face of the IC Profiler
  7. Record the current couch position
  8. Use the Couch Control Panel to move the couch and IC Profiler +0.9 cm in the IEC+X direction
  9. The detector plane of the IC Profiler should now be at isocenter
  10. Vertically and Longitudinally align the IC Profiler to the crosshairs using the wall IEC Y and IEC Z laser
  11. Press the ENABLE and ISO buttons on the Couch Control Panel to move the couch from virtual to mechanical isocenter
2. On the ViewRay TPDS, select __Tools > QA Procedure__ and select the __Calibration__ tab
3. Select an arbitrary phantom and click __Load Phantom__
4. Under __Beam Setup and Controls__, select __Head 3__
5. Set __Delivery Angle__ to 90 degrees
6. Under __MLC Setup__, set the following MLC positions: X1/Y1 = -13.65 cm, X2/Y2 = +13.65 cm
7. Click __Set Shape__ to apply the MLC positions
8. Enter 30 seconds as the __Beam-On Time__
9. Click __Prepare Beam Setup__
10. Click __Enable Beam On__
11. On the Treatment Control Panel, wait for the ready light to appear, then press __Beam On__
12. In the SNC Profiler software, click __Start__
13. When asked if the new measurement is continuous, click __Yes__
14. Wait for the beam to be delivered
15. Click __Stop__ on the Profiler Software
16. Enter the delivery parameters and save the file
  1. Click on the __Setup__ tab
  2. Enter the gantry angle
  3. Set the SSD to 100 cm
  4. Check __Symmetric Collimators__
  5. Enter the field size as 27.3 cm x 27.3 cm
  6. Click on the __General__ tab
  7. Under __Description__, type Head #, where # is the head number (1 in this instance)
  8. Click __OK__
  9. When asked to save the file, choose Multi-Frame type and save the results to __H1 G90 27p3.prm__
17. Repeat for Heads 2 and 3

## Analyze Field Uniformity Data

1. Execute the `FieldUniformity` in MATLAB
2. Under Head 1, click __Browse__ to load the SNC IC Profiler __H1 G90 27p3.prm__ Multi-Frame export
3. Continue to load the remaining heads
4. Review the resulting profile comparisons and statistics
  1. Verify that each profile looks as expected and that no data points (particularly those in the central 80% of the field) appear distorted due to noise or measurement error
  2. Verify that the MLC X and Y flatness and areal symmetry are within +/- 2% of their baseline values for all three heads
5. Verify that the time difference between the Expected and Measured beam on time are within 0.1 seconds
6. Click __Print Report__ to generate a PDF report for documentation in the QMP