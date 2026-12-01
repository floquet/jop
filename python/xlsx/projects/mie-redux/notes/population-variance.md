# Population Variance for Periodic Angular Data

## Context

Mercury MoM spreadsheet rehabilitation
2026-11-30

Implementation commit: bf90c4e

## Mathematical objective

Characterize the angular variation of a computed physical
quantity over a uniformly discretized periodic domain.

The objective is descriptive, not inferential.

## Sampling convention

N = 360 distinct angular observations.

    theta_j = 2 pi j / N,  j = 0, ..., N-1

The periodic endpoint at 360 degrees is not duplicated.
Opening and closing sentinel records are excluded.

## Definitions

Arithmetic mean:

    mu = (1/N) sum_j x_j

Population variance:

    sigma^2 = (1/N) sum_j (x_j - mu)^2

Sample variance with Bessel's correction:

    s^2 = (1/(N-1)) sum_j (x_j - mu)^2

The population variance describes the complete discrete
angular data set. Bessel's correction is appropriate when
estimating population variance under suitable statistical
sampling assumptions.

Those assumptions are not required for our descriptive
angular statistic.

## Numerical consequence

For N = 360:

    s / sigma = sqrt(360/359)
              = 1.001391789

The difference is approximately 0.139 percent for nonzero
dispersion.

The numerical difference is small, but the definitions
represent distinct mathematical objectives.

## Fourier interpretation

Define the normalized discrete Fourier transform:

    X_k = (1/N) sum_j x_j exp(-2 pi i j k / N)

The zero-frequency coefficient is the arithmetic mean:

    X_0 = mu

Parseval's identity gives:

    (1/N) sum_j |x_j|^2 = sum_k |X_k|^2

Removing the zero-frequency contribution yields:

    sigma^2 = sum_{k=1}^{N-1} |X_k|^2

Thus, the population variance is precisely the non-DC
spectral energy under this normalization.

For constant angular data, all nonzero Fourier modes
vanish and the population variance is zero.

## Physical interpretation

For an angularly invariant scattering response, departures
from invariance may reveal numerical discretization effects
or other departures from the assumed symmetry.

The statistic alone does not establish their cause.

## Spreadsheet implementation

Historical function:

    STDEV

Revised function:

    STDEVP

Independent NumPy equivalent:

    np.std(x, ddof=0)

## Limitations

The current spreadsheet computes dispersion in logarithmic
RCS values. The resulting standard deviation is in dB.

Dispersion in linear RCS units is a distinct statistic
and requires a separate calculation.

The discrete variance characterizes the resolved angular
data, not necessarily the exact continuous angular response.

Independent numerical verification remains outstanding.
