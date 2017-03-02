## Functions
* [pipeprepare](#piprepare) - Normalize header keywords in FITS files.
* [flatpipeproc](#flatpipeproc) - Check if flat is same size as data, then divide for correct filter.
* [skypipecombine](#skypipecombine) - Create sigma clipped median sky flat.
* [skypipeproc](#skypipeproc) - Subtract sky flat from data, then subtract median of that from remaining data. 
* [cosmiczap](#cosmiczap) - Remove cosmic rays using Laplacian cosmic ray identification written in `cosmics.py`.
* [astrometry](#astrometry) - Run `sextractor` and `scamp` to refine astrometric solution.
* [findsexobj](#findsexobj) - Find `sextractor` objects with optional inputs. Estimates seeing from stars found.  
* [calc_zpt](#calc_zpt) - Find zeropoint using robust scatter.
* [robust_scat](#robust_scat) - Calculate robust scatter and set the weight of those above this limit to 0.
* [medclip](#medclip) - Median iterative sigma-clipping.
* [medclip2d](#medclip2d) - Median iterative sigma-clipping over 2d array.
* [identify_matches](#identify_matches) - Use a kd-tree (3d) to match two lists of stars, using full spherical coordinate distances.
 