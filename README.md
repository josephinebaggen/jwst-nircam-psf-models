# JWST/NIRCam PSF models

PSF models for all 19 NIRCam filters used in this project. Two versions
per filter, in `psf_models.zip`:

- `psf_{FILTER}_stpsf.fits` — the raw theoretical PSF from
  [STPSF](https://stpsf.readthedocs.io) (v2.2.0), on a 301x301 grid at the
  native pixel scale (0.02"/px SW, 0.04"/px LW), 4x oversampled internally.
- `psf_{FILTER}_smoothed.fits` — the same model convolved with a Gaussian
  kernel (width sigma below), fit empirically to match real stellar PSFs
  in JWST/NIRCam mosaics.

Neither version is rotated or stacked by exposure angle — these are
generic per-filter models, not tuned to a specific source or pointing.

## Parameters

sigma is the Gaussian kernel width (native pixels) needed to match the raw
STPSF model to observed stars, fit using all calibration stars pooled
across fields. N is the number of stars used.

| Filter | Pixel scale ("/px) | sigma (px) | FWHM STPSF (") | FWHM smoothed (") | N |
|---|---|---|---|---|---|
| F070W | 0.02 | 1.048 | 0.0274 | 0.0653 | 24 |
| F090W | 0.02 | 1.001 | 0.0328 | 0.0646 | 48 |
| F115W | 0.02 | 1.022 | 0.0393 | 0.0665 | 54 |
| F140M | 0.02 | 0.983 | 0.0467 | 0.0686 | 34 |
| F150W | 0.02 | 0.971 | 0.0492 | 0.0696 | 40 |
| F182M | 0.02 | 0.896 | 0.0600 | 0.0740 | 55 |
| F200W | 0.02 | 0.886 | 0.0638 | 0.0768 | 72 |
| F210M | 0.02 | 0.844 | 0.0679 | 0.0787 | 88 |
| F250M | 0.04 | 0.989 | 0.0842 | 0.1321 | 58 |
| F277W | 0.04 | 0.971 | 0.0908 | 0.1347 | 39 |
| F300M | 0.04 | 0.966 | 0.0987 | 0.1390 | 60 |
| F335M | 0.04 | 0.958 | 0.1100 | 0.1457 | 42 |
| F356W | 0.04 | 0.972 | 0.1149 | 0.1503 | 115 |
| F360M | 0.04 | 0.933 | 0.1181 | 0.1495 | 103 |
| F410M | 0.04 | 0.908 | 0.1323 | 0.1583 | 111 |
| F430M | 0.04 | 0.905 | 0.1386 | 0.1629 | 32 |
| F444W | 0.04 | 0.963 | 0.1401 | 0.1679 | 195 |
| F460M | 0.04 | 0.906 | 0.1494 | 0.1717 | 93 |
| F480M | 0.04 | 0.915 | 0.1551 | 0.1770 | 68 |

Contact: Josephine Baggen (josephine.baggen@yale.edu)
