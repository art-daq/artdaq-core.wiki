# *artdaq_core* Release Notes 1.06.01 (09-Feb-2017)

## Introduction

This release of *artdaq_core* is a minor release incorporating bugfixes
and some additional functionality.

This version of *artdaq_core* can be built against *art* v2_06_01
(s46)**, *art* v2_05_00 (s43), *art* v2_04_01 (s44), *art* v2_04_00
(s42)**, *art* v2_03_00 (s41), *art* v2_02_02 (s39)**, *art* v2_02_01
(s38)**, *art* v2_02_00 (s37)**, *art* v2_00_03 (s36)**, *art* v2_01_02
(s35)**, and *art* v2_00_02 (s33)**. It can also be built with *gcc*
v6_3\_0 (e14)**, v4_9\_3a (e10), or v4_9\_3 (e9)** using —std=c++14.  
Note that the e14 build is provided for nutools, but has **NOT** been
validated and is **not supported** for use in production systems.  
`**` Denotes **not** officially supported by *artdaq* v2_01_00

## Reference

-   Previous version’s [[artdaq_core Release Notes 1.06.00\|release
    notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_core/v1_06_01

## External Package Changes

-   [art
    v2_06_01](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_20601)
-   [art
    v2_05_00](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_20500)
-   [art
    v2_04_01](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_20401)
-   [art
    v2_03_00](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_20300)
-   [cetbuildtools
    v5_06_06](https://cdcvs.fnal.gov/redmine/projects/cetbuildtools/wiki/Release_Notes)

## *artdaq_core* **v1_06_01**

### New features:

-   Feature \#15514: Add methods in ConcurrentQueue for tracking when
    the reader connects
-   Feature \#15323: Setting alignment and padding defaults of QuickVec
    (Alignment implemented, not padding)
-   Feature \#15256: Add additional accesspr methods to Container
    fragment

### Bug fixes:

-   Bug \#15515: Make sure that Container fragments have appropriate
    accessor methods

### Operational changes:

-   Support \#15496: artdaq_core for art v2_06_00

### Known issues:

-   none

## Dependent Package Notes

-   [art
    v2_06_01](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_20601)
-   [art
    v2_05_00](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_20500)
-   [art
    v2_04_01](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_20401)
-   [art
    v2_03_00](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_20300)
-   [art
    v2_02_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_20202)
-   [art
    v2_02_01](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_20201)
-   [art
    v2_02_00](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_20200)
-   [art
    v2_00_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_20003)
-   [art
    v2_01_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_20102)
-   [art
    v1_17_08](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11708)
-   [art
    v2_00_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_20002)
-   [art
    v1_18_05](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11805)
-   [art
    v1_17_07](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11707)
-   [art
    v1_17_06](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11706)
-   [art
    v1_17_05](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11705)
-   [art
    v1_17_04](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11704)
-   [art
    v1_17_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11703)
-   *cetbuildtools* v5_06_06
