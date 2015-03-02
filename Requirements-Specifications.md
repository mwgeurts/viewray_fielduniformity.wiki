The following sections detail the use cases software requirements specifications for the ViewRay Field Uniformity-Timing Check tool.  Each use case is assigned a letter ID and describes the rationale, intended users, preconditions, a step by step sequence of events, and the software tool version where this use case was introduced.  

Software requirements are classified into three categories: user interface, functional, and non-functional.  Non-functional requirements are further broken down into two additional types: performance, compatibility and documentation.  Each interface and functional requirement is traced to a specific use case and step within the course of events.  

## Contents

* [Use Cases](Requirements-Specifications#use-cases)
* [User Interface Requirements](Requirements-Specifications#user-interface-requirements)
* [Functional Requirements](Requirements-Specifications#functional-requirements)
* [Performance Requirements](Requirements-Specifications#performance-requirements)
* [Compatibility Requirements](Requirements-Specifications#compatibility-requirements)
* [Documentation Requirements](Requirements-Specifications#documentation-requirements)

## Use Cases

| ID | A |
|----|---|
| Summary | Compare measured profile uniformity statistics to reference profile |
| Rationale | This is the first primary use case for this application, where the user is looking to evaluate whether the radiation field uniformity he/she measures is comparable to an expected or reference value.  Here, uniformity statistics refers to flatness and symmetry. |
| Users | Medical physicist |
| Preconditions | The user has acquired SNC IC Profiler PRM data on a ViewRay MRIdian system |
| Course of Events | <ol><li>User executes the ViewRay Field Uniformity-Timing Check application from MATLAB<li>The user selects the location of the measured PRM data<li>The application computes the flatness and symmetry along the primary field axes<li>The application displays a comparison of the measured and reference/expected statistics<li>The user repeats the analysis for the remaining heads</ol> |
| Version | 1.0.0 and forward |

| ID | B |
|----|---|
| Summary | Compare timing accuracy of measured data |
| Rationale | This is the second primary use case for this application, where the user is also looking to evaluate the timing accuracy of the ViewRay MRIdian system. This is accomplished by executing a procedure that delivers a known duration of radiation to the SNC IC Profiler, and then comparing the duration measured by the device to the expected value.  |
| Users | Medical physicist |
| Preconditions | The user has acquired SNC IC Profiler PRM data on a ViewRay MRIdian system using a 30 second exposure and has completed Use Case A |
| Course of Events | <ol><li>The application computes the duration of radiation measured using the PRM data<li>The application displays a comparison of the measured and expected time<li>The user selects to display the time-dependent response of the measured data</ol> |
| Version | 1.0.0 and forward |

| ID | C |
|----|---|
| Summary | Compare measured field width to reference |
| Rationale | In addition to comparing uniformity, the user may also wish to evaluate the collimator accuracy |
| Users | Medical physicist |
| Preconditions | The user has acquired SNC IC Profiler PRM data on a ViewRay MRIdian system and has completed Use Case A |
| Course of Events | <ol><li>The application computes the FWHM of the measured profiles along the primary axes<li>The application computes the FWHM of the reference profile using the same method<li>The application displays a comparison of the measured and reference values</ol> |
| Version | 1.0.0 and forward |

| ID | D |
|----|---|
| Summary | Compare Gamma index measured data |
| Rationale | In addition to comparing uniformity and FWHM, the user may also wish to compare the measured to reference data using a Gamma Index.  The application should provide default values but should be customizable such that users can adjust the Gamma parameters. |
| Users | Medical physicist, Software developer |
| Preconditions | The user has acquired SNC IC Profiler PRM data on a ViewRay MRIdian system and has completed Use Case A |
| Course of Events | <ol><li>The developer adjusts the Gamma parameters<li>The application computes the Gamma index between the measured and reference profiles along each axis<li>The user selects to display the Gamma comparison a given axis<li>The maximum gamma is displayed for the principal axes</ol> |
| Version | 1.0.0 and forward |

| ID | E |
|----|---|
| Summary | Print results report |
| Rationale | After computing all statistics, the user will need to export the results to a file format they can include in their quality management program.  This report should include the most relevant results |
| Users | Medical physicist |
| Preconditions | The user has acquired SNC IC Profiler PRM data on a ViewRay MRIdian system and has completed Use Cases A-E |
| Course of Events | <ol><li>The user selects a Print Report button<li>A PDF report is generated<li>The PDF report opens using the default system application</ol> |
| Version | 1.1.0 and forward |

## User Interface Requirements

| ID | Case | Step | Requirement |
|----|----------|------|-------------|
| U001 | A | 1 | A graphical user interface shall open when the user executes FieldUniformity |
| U002 | A | 2 | The interface shall include a button to browse for measured data |
| U003 | A | 2 | Upon clicking the browse button, the user shall be prompted with a file selection dialog box |
| U004 | A | 3 | Upon selecting input data, the IC Profiler PRM data shall automatically be processed |
| U005 | A | 3 | The interface shall list name and path of the selected file |
| U006 | A | 3 | The user shall see a progress bar while the data is processed |
| U007 | A | 4 | The interface shall include a table which lists the measured MLC X/Y flatness and symmetry | 
| U008 | B | 2 | The interface shall include a table which lists the time difference |
| U009 | B | 3 | The interface shall include a plot selection drop down menu which includes time plot |
| U010 | C | 3 | The interface shall include a table which lists the FWHM difference |
| U011 | D | 3 | The interface shall include a plot selection drop down menu which includes X, Y, and diagonal Gamma comparison |
| U012 | D | 3 | The gamma comparison plot shall display the reference profile, measured profile, and Gamma index |
| U013 | D | 4 | The interface shall include a table which lists the MLC X & Y max Gamma |
| U014 | A | 5 | The interface shall contain duplicate browse, file, plot, and statistics widgets for all three heads |
| U015 | E | 1 | The interface shall include a Print Report button
| U016 | E | 3 | Upon completion, the report shall automatically open using the default PDF viewer application |

## Functional Requirements

| ID | Case | Step | Requirement |
|----|----------|------|-------------|

## Performance Requirements

## Compatibility Requirements

## Documentation Requirements