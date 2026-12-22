# Flux: Validating Synthetic Distortions with Photometry

![Python 3.11](https://img.shields.io/badge/python-3.11-blue)
![astropy 6.0](https://img.shields.io/badge/astropy-6.0-orange)
![photutils 1.10](https://img.shields.io/badge/photutils-1.10-orange)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

These notebooks check whether the synthetic distortions used to train an image-quality model on astronomical images keep the physics of the image. In particular, they check whether stars keep the same **flux** after an image is distorted.

This is the photometry check of my research on [ARNIQA for DECam images](https://github.com/BorchaniSalma/train_ARNIQA). There, a self-supervised image-quality model is pre-trained on Dark Energy Camera (DECam) exposures degraded with synthetic distortions (white noise, Gaussian, lens and motion blur, pixelation, non-eccentricity patches). If a distortion changed the measured brightness of stars, the model would learn from unrealistic images, so these notebooks measure that change.

## Method

```mermaid
flowchart LR
    orig["Original DECam CCD<br/>(FITS, one HDU)"] --> bkg1[Background subtraction<br/>SExtractor / MMM]
    dist["Distorted cutout<br/>(.pt tensor + distortion log)"] --> bkg2[Background subtraction]
    bkg2 --> det["DAOStarFinder<br/>5 brightest stars"]
    det -->|star positions| psf1[PSF photometry<br/>original image]
    det --> psf2[PSF photometry<br/>distorted image]
    bkg1 --> psf1
    psf1 & psf2 --> err["Flux error %<br/>(distorted − original) / original"]
    err --> hist[Histogram]
```

1. **Detect stars** in the distorted cutout: background subtraction with `Background2D`, then `DAOStarFinder` with a threshold of median + 100σ. Keep the 5 brightest sources.
2. **Measure the flux** at the same positions in the distorted cutout and in the matching 512×512 region of the original CCD. The flux comes from PSF photometry (`PSFPhotometry` with an `IntegratedGaussianPRF`), averaged over the 5 stars.
3. **Compare:** flux error = (distorted − original) / original × 100. Cutouts with an error below −70% are listed as bad detections and plotted for inspection.

## Results

![Histogram of the flux error](images/flux_error_histogram.png)

For the 470 distorted cutouts that were kept (30 more were flagged as bad detections):

- The **median flux error is −2.9%**.
- **301 of the 470 cutouts (64%)** are within ±10%.
- The tail is negative: some distortions lower the measured flux. A few outliers are above +100% and fall outside the plotted range.

<!-- TODO(Salma): add one or two sentences on the conclusion you drew from this (e.g. which distortion types cause the negative tail) -->

Example of the source detection on an original DECam CCD (the 5 most significant sources are circled):

![Source detection example](images/source_detection_example.png)

## Notebooks

| Notebook | Content |
|---|---|
| [`calculate_flux.ipynb`](calculate_flux.ipynb) | Exploration: background estimation, peak finding, and aperture vs PSF photometry on DECam DR9 CCDs and on simulated PSF data. |
| [`clean_calculate_flux.ipynb`](clean_calculate_flux.ipynb) | Cleaned pipeline for the original images: detect the most significant sources and measure their flux with apertures. |
| [`DAOStarFinder_flux.ipynb`](DAOStarFinder_flux.ipynb) | **Main experiment:** flux of the same stars in distorted and original images, the flux-error histogram, and inspection of the bad cases. |

## Tech stack

Python 3.11 · astropy · photutils (DAOStarFinder, PSF and aperture photometry) · NumPy · matplotlib · PyTorch (distorted tensors) · NERSC Perlmutter (Jupyter)

## How to run

The notebooks ran on NERSC (Perlmutter) and read data that is only available there:

- the DECam DR9/DR10 CCD images and CCD tables under `/global/cfs/cdirs/...` (Legacy Survey / DESI), which needs NERSC access to the DESI data;
- a local `oki_data/distorted_image/` folder with the distorted cutouts (`<exposure>_<hdu>.pt`) and the distortion log `distortion_log_list.pkl`. This folder is not in the repository. <!-- TODO(Salma): say which script generated oki_data/ (e.g. a link to the code in train_ARNIQA) -->

```bash
pip install -r requirements.txt
jupyter lab DAOStarFinder_flux.ipynb
```

## What I'd do next

- Break the flux error down by distortion type, to find which distortions bias the photometry.
- Move the notebooks into the ARNIQA repository as `analysis/photometry/`, so the model and its validation live in one place.
- Turn the notebook functions into a small, tested module, so the check runs automatically on each new distortion set.

## License

[MIT](LICENSE)
