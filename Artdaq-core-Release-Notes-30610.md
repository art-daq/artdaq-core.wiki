# *artdaq_core* Release Notes v3_06_10 (01-Mar-2021)

## Introduction

This release of *artdaq_core* includes thread names, some TRACE updates,
and removal of old art versions.

## Reference

-   Previous version’s [[Artdaq_core_Release_Notes_30608\|release
    notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_core/v3_06_10

## *artdaq_core* version:“v3_06_10”

### New features:

-   Feature \#25405: Add names to threads to help debug performance
    issues
-   Feature \#25540: Add s105 and s106, remove old versions and
    compatiblity code

### Bug fixes and Improvements:

-   Bug \#25359: TRACE_STREAMER used instead of TLOG

### Operational changes:

-   Removed `constexpr` from TimeUtils function declarations, as they
    were never used in a constant context, and this caused confusion
    when reading the code

## Dependent Package Notes

-   TRACE v3_17_01
