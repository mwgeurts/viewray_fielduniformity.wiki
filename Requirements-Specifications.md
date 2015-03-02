The following sections detail the use cases software requirements specifications for the ViewRay Field Uniformity-Timing Check tool.  Each use case is assigned a letter ID and describes the rationale, intended users, preconditions, a step by step sequence of events, and the software tool version where this use case was introduced.  

Software requirements are classified into three categories: interface, functional, and non-functional.  Non-functional requirements are further broken down into two additional types: performance, compatibility and documentation.  Each interface and functional requirement is traced to a specific use case and step within the course of events.  

## Contents

* [Use Cases](Requirements-Specifications#Use-Cases)
* [Interface Requirements](Requirements-Specifications#Interface-Requirements)
* [Performance Requirements](Requirements-Specifications#Performance-Requirements)
* [Compatibility Requirements](Requirements-Specifications#Compatibility-Requirements)
* [Documentation Requirements](Requirements-Specifications#Documentation-Requirements)

## Use Cases

| ID | A |
|----|---|
| Summary | Compare measured profile uniformity statistics to reference profile |
| Rationale | This is the first primary use case for this application, where the user is looking to evaluate whether the radiation field uniformity he/she measures is comparable to an expected or reference value.  Here, uniformity statistics refers to flatness and symmetry. |
| Users | Medical physicist |
| Preconditions | The user has acquired SNC IC Profiler PRM data on a ViewRay MRIdian system |
| Course of Events | <ol><li>User executes the ViewRay Field Uniformity-Timing Check application from MATLAB<li>The user selects the location of the measured PRM data<li>The application computes the flatness and symmetry along the primary field axes<li>The application displays a comparison of the measured and reference/expected statistics</ol> |
| Version | 1.0.0 and forward |

| ID | B |
|----|---|
| Summary | Compare timing accuracy of measured data |
| Rationale | This is the second primary use case for this application, where the user is also looking to evaluate the timing accuracy of the ViewRay MRIdian system. This is accomplished by executing a procedure that delivers a known duration of radiation to the SNC IC Profiler, and then comparing the duration measured by the device to the expected value.  |
| Users | Medical physicist |
| Preconditions | The user has acquired SNC IC Profiler PRM data on a ViewRay MRIdian system using a 30 second exposure and has completed Use Case A |
| Course of Events | <ol><li>The application computes the duration of radiation measured using the PRM data<li>The application displays a comparison of the measured and expected time</ol> |
| Version | 1.0.0 and forward |

## Interface Requirements

| ID | Use Case | Step | Requirement |
|----|----------|------|-------------|
| I001 | A | 3 | write requirement here based on step 3 |

## Functional Requirements

## Performance Requirements

## Compatibility Requirements

## Documentation Requirements