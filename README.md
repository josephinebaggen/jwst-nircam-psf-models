# JWST/NIRCam PSF models

Theoretical PSFs ([STPSF](https://stpsf.readthedocs.io)) are a bit too sharp compared to real stars in NIRCam mosaics.
We fix this by convolving them with a Gaussian of width sigma, measured with stars.

## I just need a PSF

Take `psf_FILTER_MEAN_smoothed.fits` from `psf_models_smoothed.zip`. That's it.

Or make your own: run STPSF for your filter, and convolve it with a Gaussian with the sigma from the table below.

## Do I need to rotate it?

- **Large galaxies:** this hardly matters, use the PSF as it is.
- **Compact or bright sources:** yes, ideally. Rotate the PSF to the position angle of your observations. If your image
  combines several angles, rotate the PSF to each angle and average them, weighted by exposure time.

All PSFs here are not rotated (0 degrees). There is also one for each detector, because they differ slightly,
mostly in the bluest filters.

## Sigma per filter

For mosaics with 0.02"/pixel (F070W-F210M) and 0.04"/pixel (F250M-F480M). Sigma is in these pixels, N is the number of stars.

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

## Files

- `psf_models_smoothed.zip`: the broadened PSFs (use these)
- `psf_models_stpsf.zip`: the original STPSF models
- `psf_parameters.csv`: the table above

## Reference

Baggen et al., in prep.

The images and PSFs of the LRDs in the paper will be on Zenodo when the paper is out: https://doi.org/10.5281/zenodo.25334318

Contact: Josephine Baggen (josephine.baggen@yale.edu)
