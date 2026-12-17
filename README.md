# JWST/NIRCam PSF models

PSF models for 19 NIRCam filters and every detector, matched to stars in `grizli` mosaics
(0.02"/pixel in SW, 0.04"/pixel in LW, pixfrac 0.75, square kernel).

**Changed in December 2026:** the models are now made for each detector, and the Gaussian broadening was
measured again. The old values (July 2026) were too large, because the stars were shifted to a pixel center
before the fit. Please use the new files.

## Files

- `psf_models_smoothed.zip`: STPSF model convolved with the Gaussian below. Use these for mosaics.
- `psf_models_stpsf.zip`: the same models without the broadening.
- `psf_parameters.csv`: the table below.

The files are called `psf_FILTER_DETECTOR_smoothed.fits`. `MEAN` is the plain average over the detectors.
All models are 301 x 301 pixels and sum to 1.

The models are **not rotated**. In a mosaic with several position angles or detectors, rotate and combine
them first: rotate the model of each exposure's detector to its position angle, and average them with the
exposure times as weights.

## Parameters

Sigma is the width of the Gaussian in mosaic pixels, with the bootstrap error. N is the number of stars.

| Filter | Pixel scale (") | Sigma (pix) | FWHM STPSF (") | FWHM smoothed (") | N |
|---|---|---|---|---|---|
| F070W | 0.02 | 0.91 ± 0.03 | 0.027 | 0.059 | 24 |
| F090W | 0.02 | 0.87 ± 0.03 | 0.033 | 0.059 | 46 |
| F115W | 0.02 | 0.87 ± 0.02 | 0.039 | 0.060 | 52 |
| F140M | 0.02 | 0.81 ± 0.03 | 0.047 | 0.062 | 34 |
| F150W | 0.02 | 0.82 ± 0.03 | 0.049 | 0.064 | 40 |
| F182M | 0.02 | 0.79 ± 0.02 | 0.060 | 0.071 | 55 |
| F200W | 0.02 | 0.80 ± 0.02 | 0.064 | 0.074 | 67 |
| F210M | 0.02 | 0.78 ± 0.02 | 0.068 | 0.077 | 86 |
| F250M | 0.04 | 0.89 ± 0.02 | 0.084 | 0.124 | 58 |
| F277W | 0.04 | 0.89 ± 0.02 | 0.091 | 0.128 | 38 |
| F300M | 0.04 | 0.86 ± 0.01 | 0.099 | 0.132 | 60 |
| F335M | 0.04 | 0.84 ± 0.02 | 0.110 | 0.138 | 42 |
| F356W | 0.04 | 0.87 ± 0.01 | 0.115 | 0.143 | 108 |
| F360M | 0.04 | 0.83 ± 0.01 | 0.118 | 0.143 | 98 |
| F410M | 0.04 | 0.81 ± 0.01 | 0.132 | 0.153 | 111 |
| F430M | 0.04 | 0.81 ± 0.02 | 0.139 | 0.158 | 32 |
| F444W | 0.04 | 0.87 ± 0.01 | 0.140 | 0.163 | 187 |
| F460M | 0.04 | 0.82 ± 0.01 | 0.149 | 0.167 | 93 |
| F480M | 0.04 | 0.84 ± 0.01 | 0.155 | 0.173 | 68 |

The broadening depends on how the mosaic was drizzled. For other pixel scales or drizzle settings, check it with stars.

## Reference

Baggen et al., in prep.

The images and PSFs of the LRDs in the paper will be on Zenodo when the paper is out: https://doi.org/10.5281/zenodo.25334318

Contact: Josephine Baggen (josephine.baggen@yale.edu)
