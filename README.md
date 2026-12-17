# JWST/NIRCam PSF models

PSF models for 19 NIRCam filters, used in Baggen et al. (in prep.).

We noticed that the theoretical PSFs from [STPSF](https://stpsf.readthedocs.io) (v2.2.0) are a bit narrower than the
stars in our mosaics. So we convolve them with a Gaussian, with a width (sigma) that we measured from stars in each filter.

## Files

- `psf_models_smoothed.zip`: STPSF models convolved with the Gaussian
- `psf_models_stpsf.zip`: STPSF models without the Gaussian
- `psf_parameters.csv`: the table below

## Which one to use?

For most things, the `MEAN` model of your filter should be fine (for example `psf_F200W_MEAN_smoothed.fits`). This is
the average over the NIRCam detectors.

There is also a model for each detector, but the differences are small: the peak changes by at most 4% in F070W,
and by about 1% or less in F182M and redder filters. We only noticed it when looking for faint light right next to a bright
point source. The detector is in the name of the exposure files (for example `nrcb1`, or `nrcblong` for `NRCB5`).

The models are not rotated (0 degrees). For large galaxies this hardly matters. For compact or bright sources it does,
so there we rotate the models to the position angle of each exposure and average them, weighted by exposure time.

## Parameters

Sigma is in pixels of the mosaic, and N is the number of stars.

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

## Reference

Baggen et al., in prep.

The images and PSFs of the LRDs in the paper will be on Zenodo when the paper is out: https://doi.org/10.5281/zenodo.25334318

Contact: Josephine Baggen (josephine.baggen@yale.edu)
