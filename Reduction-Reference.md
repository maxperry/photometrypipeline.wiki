Below is a list of all functions that are part of the reduction module, grouped by filename.

* [preproc.py](https://github.com/maxperry/photometrypipeline/wiki/preproc.py) -  **preprocessing functions**.
  * [choose_calib](https://github.com/maxperry/photometrypipeline/wiki/preproc.py#choose_calib) - calibration images visualization and selection.
  * [choose_science](https://github.com/maxperry/photometrypipeline/wiki/preproc.py#choose_science) - display science images for verification by user.
  * [mkmaster](https://github.com/maxperry/photometrypipeline/wiki/preproc.py#mkmaster) - make master calibration frames (bias, dark, flat).

* [autoproc.py](https://github.com/maxperry/photometrypipeline/wiki/autoproc.py) - **automated pipeline script**.
  * [autoproc](https://github.com/maxperry/photometrypipeline/wiki/autoproc.py#autoproc) - main function.
* [autoproc_steps.py](https://github.com/maxperry/photometrypipeline/wiki/autoproc_steps.py) - **reduction processing steps**.

  * [autopipedefaults](https://github.com/maxperry/photometrypipeline/wiki/autoproc_steps.py#autopipedefaults) - set commonly used variables to use throughout each step.
  * [autopipeprepare](https://github.com/maxperry/photometrypipeline/wiki/autoproc_steps.py#autopipeprepare) - update image headers and performs bias/dark subtraction.
  * [autopipeimflatten](https://github.com/maxperry/photometrypipeline/wiki/autoproc_steps.py#autopipeimflatten) - flatten data using flat with matching filter name.
  * [autopipemakesky](https://github.com/maxperry/photometrypipeline/wiki/autoproc_steps.py#autopipemakesky) - combine sky flats based on filter type (sigma clipping for sources).
  * [autopipeskysub](https://github.com/maxperry/photometrypipeline/wiki/autoproc_steps.py#autopipeskysub) - subtract both master sky and median.
  * [autopipeskysubmed](https://github.com/maxperry/photometrypipeline/wiki/autoproc_steps.py#autopipeskysubmed) - subtract median, does NOT use master sky.
  * [autopipecrcleanim](https://github.com/maxperry/photometrypipeline/wiki/autoproc_steps.py#autopipecrcleanim) - remove cosmic rays.
  * [autopipeastrometry](https://github.com/maxperry/photometrypipeline/wiki/autoproc_steps.py#autopipeastrometry) - calculate astrometry of image files to fix WCS coordinates.
  * [autopipestack](https://github.com/maxperry/photometrypipeline/wiki/autoproc_steps.py#autopipestack) - create flux scale and stack images with SWarp.