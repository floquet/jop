# Mercury MoM Polarization Ordering Discrepancy

Mercury MoM spreadsheet rehabilitation
Discovery date: 2026-11-30

## Primary evidence

Mercury MoM version 4.1.12
Original execution: 2020-06-24, 18:04:31

Source archive:

    /mnt/isotope-spinners/Infernum/Tlaloc/Mercury-MoM/

Original simulation output:

    sphere/mm/sphere-005/sphere-005-03-03.4112.txt

Line 594 explicitly identifies the numerical field ordering:

    Theta
    Phi
    Theta-Theta (complex efield)
    Phi-Theta   (complex efield)
    Theta-Phi   (complex efield)
    Phi-Phi     (complex efield)

This declaration is primary evidence for the file format.

## Historical Fortran implementation

Source:

    rcsHarvester/src/m-class-electric-fields.f08

Procedure:

    extract_electric_fields_sub

The historical extraction sequence assigns the four
complex fields in the following order:

    thetaTheta
    thetaPhi
    phiTheta
    phiPhi

Comparison:

    Position    Mercury         Fortran
    --------    -----------     ----------
       1        Theta-Theta     thetaTheta
       2        Phi-Theta       thetaPhi
       3        Theta-Phi       phiTheta
       4        Phi-Phi         phiPhi

The two cross-polarization assignments are apparently
transposed relative to the Mercury field declaration.

An intentional reversal of subscript conventions has
not been established.

## Independent numerical reconstruction

Experiment: sphere-005-03
Frequency: 3 MHz
Azimuth: 0 degrees

For each original complex quantity z, evaluate:

    L = 20 log10(abs(z))
      = 10 log10(abs(z)^2)

Results:

    Mercury         Reconstructed     Historical
    component       logarithm         transcription
    -----------     -------------     -------------
    Theta-Theta        8.237338        HH    8.237
    Phi-Theta        -58.133209        VH  -58.13
    Theta-Phi        -58.113791        HV  -58.11
    Phi-Phi            8.234509        VV    8.235

All four reconstructed values agree with the corresponding
historical transcribed values to the displayed precision.

The numerical evidence establishes the correspondence
between the original Mercury fields and the historical
transcription for this observation.

It does not independently establish the physical meaning
of the H/V basis or the transmit/receive subscript convention.

## Mathematical consequences

Interchanging the two cross-polarization components does
not affect symmetric aggregate quantities such as:

    sum(abs(z_ij))

or:

    sum(abs(z_ij)^2)

Consequently, agreement in an aggregate statistic cannot
verify the correctness of individual component ordering.

The discrepancy can affect:

    Individual polarization identification
    Complex scattering matrix construction
    Polarization transformations
    Channel-specific comparisons
    Interpretation of reciprocity residuals

A verification procedure must distinguish the individual
cross-polarization components.

## Correction policy

Preserve the historical source without modification.

In the revised implementation, retain the original Mercury
field names and ordering explicitly.

Do not silently transpose the cross-polarization components.

Document any subsequent transformation from Mercury
coordinates to horizontal and vertical polarization bases.

Include a synthetic regression test containing four
distinct complex quantities so that a transposition
cannot pass unnoticed.

## Limitations and unresolved questions

The numerical reconstruction presently covers one angular
observation. Verification across the complete data set
remains outstanding.

The exact historical transcription program that generated
the .4112.dat.txt files has not yet been identified.

The Mercury transmit/receive indexing convention and
complex electric field normalization require confirmation.

No historical Fortran source has been corrected as part
of this documentation commit.

## Conclusion

The original Mercury field declaration must govern the
interpretation of the original data.

Historical variable names must not supersede primary
format documentation.

Preservation of an aggregate numerical result does not
establish correctness of the underlying component mapping.
