# Mercury MoM RCS Harvester

## Provenance

Author: Daniel M. Topa
Language: Fortran 2008
Original source modification dates: 2020-06-04 through 2020-06-11
Recovery date: 2026-11-30
Recovery host: isotope

Original archive:

    /mnt/isotope-spinners/Infernum/Tlaloc/Mercury-MoM/rcsHarvester

## Purpose

Harvest and reduce electromagnetic scattering data
produced by Mercury MoM.

The implementation includes complex electric field
extraction, frequency and angular mesh management,
statistical reduction, and ASCII and binary output.

## Recovered artifacts

    src/                         14 Fortran files, 1835 lines
    src/makefile                 Original build configuration
    notes/success-compilation.txt Historical compilation record
    SHA256SUMS                   Integrity manifest

The original source timestamps were preserved using cp -p.

All 14 Fortran source files were verified byte-for-byte
against the archive using cmp.

All 16 recovered historical artifacts are covered by
the SHA-256 integrity manifest.

## Historical compiler environment

Compiler: GNU Fortran 10.1.0
Architecture: x86-64
Successful execution: 2020-06-10, 02:05:49

The original makefile and compilation transcript
preserve the compiler flags, module dependencies,
linker invocation, and historical execution evidence.

## Integrity verification

From this directory:

    sha256sum -c SHA256SUMS

## Preservation policy

This directory constitutes the historical baseline.

Do not correct, modernize, reformat, or compile the
preserved source in place.

Establish a separate working copy for rehabilitation.

Historical defects are part of the scientific record.
Corrections must be independently verified and documented.

## Known investigations

- Cross-polarization component ordering.
- Magnitude versus squared-magnitude RCS reduction.
- Angular mesh cardinality and periodic sampling.
- Complex arithmetic precision.
- Stale makefile dependencies.
- Statistical definitions and normalization.
- Correspondence with historical spreadsheet input files.

See:

    ../../projects/mie-redux/notes/

## Limitations

The recovered implementation has not yet been compiled
using the modern compiler environment.

Its relationship to the historical .4112.dat.txt
transcription files remains to be established.

Historical executables, target geometries, and simulation
data have deliberately not been copied.

Distribution authorization must be established before
publishing the recovered artifacts.
