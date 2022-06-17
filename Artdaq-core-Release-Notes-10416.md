# *artdaq_core* Release Notes 1.04.16 (10-Jul-2015)

## Introduction

This release of *artdaq_core* included infrastructure changes to support
two enhancements, and it updated the list of supported *art* versions to
include the most recent ones.

This version of *artdaq_core* can be built against *art* v1_15_01 (s14),
*art* v1_14_03 (s12), *art* v1_14_02 (s11), v1_13_02 (s8), or v1_13_01
(s7). It can also be built with *gcc* v4_9\_1 (e6) or v4_9\_2 (e7)
\[both use -std=C++1y\]. <span style="color:red;">However, Please
Note</span> that data files written by *artdaq* when using *art*
v1_15_01 or v1_14_04 can not be read back, so these combinations should
be avoided.

The initial tarfiles on SciSoft include e7:s8 and e7:s11 builds.

## Reference

-   Previous version’s [[artdaq_core Release Notes 1.04.13\|release
    notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_core/v1_04_16
-   Nodes where this release has been deployed:

## External Package Changes

-   [art
    v1_15_01](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11501)
-   [art
    v1_14_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11403)
-   [cetbuildtools
    v4_12_05](https://cdcvs.fnal.gov/redmine/projects/cetbuildtools/wiki/Release_Notes)

## *artdaq_core* **v1_04_16**

### New features:

Classes were added to this package and data fields were added to
existing classes in this package to support the following two
enhancements:

-   Issue \#9771: Improve the reporting of problems when various
    exceptional conditions occur
-   Issue \#7917: Triggered Board Reader: A Board Reader that only sends
    fragments upon request

### Bug fixes:

-   none

### Operational changes:

-   none

### Known issues:

-   <span style="color:red;">The use of *art* v1_15_01 or v1_14_03 in
    *artdaq* creates data files that we are not able to read
    back.</span> This will be fixed in an upcoming release of *art*.

## Dependent Package Notes

-   [art
    v1_15_01](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11501)
-   [art
    v1_14_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11403)
-   [art
    v1_14_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11402)
-   [art
    v1_13_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11302)
-   [art
    v1_13_01](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11301)
-   *gcc* v4_9\_2
-   *cetbuildtools* v4_12_05
