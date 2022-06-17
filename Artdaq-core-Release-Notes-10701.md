# *artdaq_core* Release Notes 1.07.01 (10-Mar-2017)

## Introduction

This release of *artdaq_core* removes the dependency on *art*, instead
depending on *canvas*. This change was made so that *artdaq* data files
may be analyzed in *gallery*.

This version of *artdaq_core* can be built against *canvas* v1_06_02
(for s46), *canvas* v1_05_01 (s43), *canvas* v1_05_00 (s44, s42), and
*canvas* v1_04_06 (s41). It can also be built with *gcc* v6_3\_0 (e14),
v4_9\_3a (e10), or v4_9\_3 (e9) using —std=c++14.  
`**` Denotes **not** officially supported by *artdaq* v2_02_01

## Reference

-   Previous version’s [[artdaq_core Release Notes 1.07.00\|release
    notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_core/v1_07_01

## *artdaq_core* **v1_07_01**

### New features:

-   Feature \#15829: Try to ensure that Fragments are always
    move-constructible

### Bug fixes:

-   none

### Operational changes:

-   Several unused \#include directives have been removed.

### Known issues:

-   none

## Dependent Product Notes

-   [canvas v1_06_02](https://cdcvs.fnal.gov/redmine/versions/1151)
-   [canvas v1_05_01](https://cdcvs.fnal.gov/redmine/versions/1087)
-   [canvas v1_05_00](https://cdcvs.fnal.gov/redmine/versions/1070)
-   [canvas v1_04_06](https://cdcvs.fnal.gov/redmine/versions/1053)
-   [cetbuildtools
    v5_06_06](https://cdcvs.fnal.gov/redmine/projects/cetbuildtools/wiki/Release_Notes)
