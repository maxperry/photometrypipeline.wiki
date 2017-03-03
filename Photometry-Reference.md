Below is a list of all functions that are part of the photometry module, grouped by filename.

* [autoredux.py](#autoredux) -  **automated photometry script** 
  - Runs `photom` and `plotphotom`.
* [photom.py](#photom) -  **main photometry script**
  - Finds sources with `sextractor`, and calculates magnitudes and corrected magnitude errors of each source.
* [plotphotom.py](#plotphotom) -  **plotting script**
  - Plots overlay of all filters, images of each filter with annotated sources, and html report with all information.

##photom.py
[<>](https://github.com/maxperry/photometrypipeline/blob/master/photopipe/photometry/photom.py "Source") **photom**(<i>[prefchar='coadd']</i>)

Creates a stacked image with all filters (saved to `multicolor.fits` and `multicolor.weight.fits`). Crops all of the filter images and combined image to the same size and coordinates `(file).ref.multi.fits`. Then finds sources using the master combined image, and calculates the magnitude based on just the filtered images (with weight file using `sextractor`.  Saves new `sextractor` values to `fluxes_(FILTER).txt`. Calculates absolute magnitude errors based on `fluxes_(FILTER).txt` and keyword in file for absolute zeropoint RMS. Saves final magnitudes to `finalphot(FILTER).am`.

####Params

* `prefchar` **{string}**: Filename prefix of output files from reduction module.

####Output
* `multicolor.[weights.]fits` - files with all filter images stacked.
* `(file).ref.[weights.]fits` - files resampled from `swarp` using all files.
* `(file).ref.multi.[weights.]fits` - files cropped so that they include all filters.
* `coords(FILTER)` - RA and DEC coordinates from `sextractor` from cropped images.
* `fluxes_(FILTER).txt` - `sextractor` output from cropped images.
* `finalphot(FILTER).am` - file containing pixel and coordinate location, mag and 						   corrected mag error of `sextractor` sources found (fluxes_(FILTER).txt)
