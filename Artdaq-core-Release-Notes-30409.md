# *artdaq_core* Release Notes v3_04_09 (01-Feb-2019)

## Introduction

This release of *artdaq_core* fixes several issues with the
ContainerFragment class, as well as providing some additional
functionality to SharedMemoryManager.

## Reference

-   Previous version’s [[Artdaq_core_Release_Notes_30403\|release
    notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_core/v3_04_09

## *artdaq_core* version:“v3_04_09”

### New features:

-   Feature \#20872: Improved Metric prefixes from art processes
-   Feature \#21068: TouchBuffer convinence function
-   Feature \#21717: It would be nice for
    ContainerFragmentLoader/Fragment/QuickVec to use fewer memcpy’s when
    adding lots of fragments to a Container

### Bug fixes and Improvements:

-   Bug \#21640: Memory leak in ContainerFragmentLoader
-   Bug \#21076: Check current_data_source pointer before dereference

### Operational changes:

-   none

## Dependent Package Notes

-   TRACE v3_13_11
