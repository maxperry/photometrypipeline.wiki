Reduction steps called by [autoproc.py](https://github.com/maxperry/photometrypipeline/wiki/autoproc.py)

## Pipeline Input Parameters
The following structure is used to pass commonly used pipeline variables throughout each steps. See autoproc.py at [line 153](code/reduction/auto/autoproc_steps.py#L153) and [autopipedefaults](#autopipedefaults) for usage and definition.

```python
pipevar = { 'autoastrocommand':'autoastrometry', 
            'getsedcommand':'get_SEDs', 
            'sexcommand':'sex', 
            'swarpcommand':'swarp', 
            'rmifiles':0, 
            'prefix':'', 
            'datadir':'' , 
            'imworkingdir':'', 
            'overwrite':0 , 
            'verbose':1,
            'flatfail':'', 
            'fullastrofail':'',
            'pipeautopath':'',
            'refdatapath':'', 
            'defaultspath':'' 
         }
```

## Functions
* [autopipedefaults](#autopipedefaults) - set commonly used variables to use throughout each step.
* [autopipeprepare](#autopipeprepare) - update image headers and performs bias/dark subtraction.
* [autopipeimflatten](#autopipeimflatten) - flatten data using flat with matching filter name.
* [autopipemakesky](#autopipemakesky) - combine sky flats based on filter type (sigma clipping for sources).
* [autopipeskysub](#autopipeskysub) - subtract both master sky and median.
* [autopipeskysubmed](#autopipeskysubmed) - subtract median, does NOT use master sky.
* [autopipecrcleanim](#autopipecrcleanim) - remove cosmic rays.
* [autopipeastrometry](#autopipeastrometry) - calculate astrometry of image files to fix WCS coordinates.
* [autopipestack](#autopipestack) - create flux scale and stack images with SWarp.

Functions are called in the same order as above, see autoproc.py at [line 240](code/reduction/auto/autoproc_steps.py#L240) (snippet below).

```python
for step in steps:        
  if step == 'prepare': ap.autopipeprepare(pipevar=pipevar)
  if step == 'flatten': ap.autopipeimflatten(pipevar=pipevar)
  if step == 'makesky' and nomastersky == False: ap.autopipemakesky(pipevar=pipevar)
  if step == 'skysub' and nomastersky == False:  ap.autopipeskysub(pipevar=pipevar)
  if step == 'skysub' and nomastersky == True:  ap.autopipeskysubmed(pipevar=pipevar)    
  if step == 'crclean' and nocrclean == False: ap.autopipecrcleanim(pipevar=pipevar)
  if step == 'astrometry': ap.autopipeastrometry(pipevar=pipevar),
  if step == 'stack'     : ap.autopipestack(pipevar=pipevar, customcat=customcat, customcatfilt=customcatfilt)
```

##autopipeprepare
[<>](code/reduction/auto/autoproc_steps.py#L62 "Source") **autopipeprepare**(<i>pipevar</i>)

Runs [pipeprepare](code/reduction/auto/autoproc_depend.py#L12) on every valid file and saves files with prefix `p`. Changes header with more manageable keywords and does bias/dark subtraction if bias/dark master exists (compares header keywords in files and bias/dark master).

####Params

* `pipevar` **{dict}**: Input pipeline parameters (set in [autoproc.py](code/reduction/auto/autoproc_depend.py#L161)).

**Note**: Call [mkmaster]() using resulting dictionary, or path to pickle file (if `save_select=True`).  
