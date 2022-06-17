# *artdaq_core* Release Notes v3_03_00 (7-June-2018)

## Introduction

This release of *artdaq_core* adds support for s65 to artdaq. The minor
version number has been incremented due to a change to the
RawEventHeader class used internally by artdaq.

## Reference

-   Previous version’s [[Artdaq_core_Release_Notes_30201\|release
    notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_core/v3_03_00

## *artdaq_core* version:“v3_03_00”

### New features:

-   Feature \#20127: Explicit Event ID in RawEventHeader

### Bug fixes and Improvements:

-   Bug \#20125: Dispatcher does not allow Online Monitors to reconnect
-   Bug \#20126: Possible Shared Memory buffer Overflow in
    SharedMemoryManager

<!-- -->

-   Performance improvements for TRACE calls (std::to_string removed
    from variables as TRACE handles conversion)
-   ReadyForRead and ReadyForWrite given explicit implementations for
    performance reasons

### Operational changes:

-   none

## Dependent Package Notes

-   TRACE v3_13_09
