The principal features of the ViewRay Field Uniformity-Timing Check application have been tested between versions for a set of test suites to determine if regressions have been introduced which may effect the results. These results are summarized below, grouped by test suite. Note that pre-releases have not been included in this unit testing. 

Unit testing was performed using an automated test harness developed to test each application component and, where relevant, compare the results to pre-validated reference data.  Refer to the documentation in `UnitTestHarness()` for details on how each test case was performed.  Each Unit Test is referenced to one or more [requirements](Requirements-Specifications) through the [[Traceability Matrix]] using the Test ID.

## Test System Configuration

Computation times are presented based on the following system configuration.

| Specification | Test System Configuration |
|----|----|
| Operating System | Mac OS X 10.10.2 |
| Processor | Intel(R) Core(TM) i5-3427U CPU @ 1.80GHz |
| Frequency | 1800 MHz |
| Number of Cores | 2 |
| L2 Cache (per core) | 256 KB |
| Memory | 4.00 GB (0.24 GB available) |
| Graphics Card | No compatible GPU device found |
| Graphics Total Memory | |
| Graphics Memory Available | |
| CUDA Version | |
| MATLAB Version | R2014b |

## 27.3cm Test Suite Results

| Input Data | Value |
|------------|-------|
| Reference&nbsp;Data | ./reference/AP_10P5X10P5_PlaneDose_Vertical_Isocenter.dcm<br>./reference/AP_27P3X27P3_PlaneDose_Vertical_Isocenter.dcm |
| Gamma Criteria | 3%/1mm |
| Measured Data | Head1_G90_27p3.prm |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.1.0 | Version&nbsp;1.1.1 |
|----|----|----|----|----|
| 1 | Code Analyzer Messages | 2 | 0 | 0 |
| 2 | Cumulative Cyclomatic Complexity | 261 | 335 | 335 |
| 3 | Application Load Time<sup>1</sup> | 1.0 sec | 1.1 sec | 1.1 sec |
| 4 | Reference Data Loads Successfully | Pass | Pass | Pass |
| 5 | Reference Data Load Time<sup>1</sup> | 0.1 sec | 0.2 sec | 0.2 sec |
| 6 | Reference MLC X Data within 1%/0.1 mm | Pass | Pass | Pass |
| 7 | Reference MLC Y Data within 1%/0.1 mm<sup>2</sup> | Fail | Pass | Pass |
| 8 | H1 Browse Loads Data Successfully | Pass | Pass | Pass |
| 9 | Browse Callback Load Time | 1.9 sec | 4.3 sec | 4.8 sec |
| 10 | MLC X Profile within 0.1% | Pass | Pass | Pass |
| 11 | MLC Y Profile within 0.1% | Fail | Pass | Pass |
| 12 | Positive Diagonal Profile within 0.1%<sup>3</sup> | N/A | Pass | Pass |
| 13 | Negative Diagonal Profile within 0.1%<sup>3</sup> | N/A | Pass | Pass |
| 14 | Timing Profile within 0.1%<sup>3</sup> | Pass | Pass | Pass |
| 15 | MLC X Gamma within 0.1 | Pass | Pass | Pass |
| 16 | MLC Y Gamma within 0.1<sup>2</sup> | Fail | Pass | Pass |
| 17 | Positive Diagonal Gamma within 0.1<sup>3</sup> | N/A | Pass | Pass |
| 18 | Negative Diagonal Gamma within 0.1<sup>3</sup> | N/A | Pass | Pass |
| 19 | Statistics within 0.1 sec/mm/%<sup>4</sup> | Pass | Fail | Pass |
| 20 | H1 Figure Display Functional | Pass | Pass | Pass |
| 21 | H2 Browse Loads Data Successfully | Pass | Pass | Pass |
| 22 | H3 Browse Loads Data Successfully | Pass | Pass | Pass |
| 23 | H2 Figure Display Functional | Pass | Pass | Pass |
| 24 | H3 Figure Display Functional | Pass | Pass | Pass |

<sup>1</sup>Prior to Version 1.1 only the 27.3 cm x 27.3 cm reference profile existed<br>
<sup>2</sup>[#10](../issues/10) In Version 1.0 a bug was identified where MLC Y T&G effect was not accounted for in the reference data<br>
<sup>3</sup>Prior to Version 1.1 diagonal profiles were not available<br>
<sup>4</sup>[#11](../issues/11) In Version 1.1.0 a bug was identified where flatness was computed incorrectly<br>

## Code Coverage

| Function | Version&nbsp;1.0 | Version&nbsp;1.1.0 | Version&nbsp;1.1.1 |
|----|----|----|----|
| AnalyzeProfilerFields |   | 67.7% | 67.7% |
| BrowseCallback |   | 85.3% | 85.3% |
| CalcGamma | 41.8% | 39.8% | 39.8% |
| ClearCallback |   |   |   |
| Event | 56.4% | 56.4% | 56.4% |
| FieldUniformity | 59.0% | 70.3% | 70.3% |
| LoadProfilerDICOMReference |   | 73.4% | 73.4% |
| LoadVersionInfo | 88.5% | 88.5% | 88.5% |
| ParseSNCprm |   | 49.7% | 49.7% |
| PrintReport |   |   |   |
| UpdateDisplay | 87.0% | 89.2% | 89.2% |
| UpdateStatistics | 83.7% | 93.0% | 93.0% |