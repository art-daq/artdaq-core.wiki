# *artdaq_core* Release Notes 1.04.30 (04-May-2016)

## Introduction

This release of *artdaq_core* includes new versions of *art* that have
not yet been tested for compatibility with *artdaq* (see below). These
versions are necessary, however, to product offline bundles which rely
on the *artdaq_core* classes.

This version of *artdaq_core* can be built against *art* v1_18_05 (s31),
*art* v1_17_07 (s30)**, *art* v1_17_06 (s28)**, *art* v1_17_05 (s26)**,
*art* v1_17_04 (s24)**, *art* v1_17_03 (s21), *art* v1_17_02 (s20)**,
*art* v1_16_02 (s18)**, art\_ v1_16_00 (s16)**, *art* v1_15_02 (s15), or
*art* v1_14_02 (s11)**. It can also be built with *gcc* v4_9\_2 (e7), or
v4_9\_3 (e9) using —std=c++14.  
`**` Denotes not officially supported by *artdaq* v1_12_16

The initial tarfiles on SciSoft include e9:21 builds.

## Reference

-   Previous version’s [[artdaq_core Release Notes 1.04.23\|release
    notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_core/v1_04_30
-   Nodes where this release has been deployed:

## External Package Changes

-   [art
    v1_17_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11703)
-   [cetbuildtools
    v5_01_03](https://cdcvs.fnal.gov/redmine/projects/cetbuildtools/wiki/Release_Notes)

## *artdaq_core* **v1_04_30**

### New features:

-   Feature \#12514: Add timestamp field to artdaq::Fragment header
-   Feature \#12516: Create ContainerFragment type for
    TriggeredFragmentGenerators

### Bug fixes:

-   none

### Operational changes:

-   FragmentPtrs is now a std::list<FragmentPtr> (was
    std::vector<FragmentPtr>)

### Known issues:

-   none

## Dependent Package Notes

-   [art
    v1_18_01](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11801)
-   [art
    v1_17_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11707)
-   [art
    v1_17_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11706)
-   [art
    v1_17_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11705)
-   [art
    v1_17_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11704)
-   [art
    v1_17_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11703)
-   [art
    v1_17_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11702)
-   [art
    v1_16_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11602)
-   [art
    v1_16_00](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11600)
-   [art
    v1_15_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11502)
-   [art
    v1_14_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11402)
-   *cetbuildtools* v5_01_03
