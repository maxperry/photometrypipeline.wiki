Below are the step-by-step instructions for installing the pipeline on Debian-based distributions of Linux, as an alternative to the package installation with `pip` or `python setup.py`.

_The instructions below are also provided as an automated [bash script]()_

1. [Python Environment](#python-environment)
3. [Python Packages](#python-packages)
4. [AstrOmatic Software](#astromatic-software)
5. [Download and Configure](#final-step-download-the-repository-and-create-the-configuration-file) 

___WARNING: compiling some dependencies will take several hours, see step 4.2.___
  

### 1. Python Environment

1. In the terminal, run `sudo apt-get update` to download the updated lists of packages
2. Install Python 2.7 (if you already have Python, make sure also `python2.7-dev` is installed)

 ```
 sudo apt-get install python2.7 python2.7-dev
 sudo ln -s /usr/bin/python2.7 /usr/bin/python
 ```
3. Finally, we need `pip` to install `astropy` and other Python packages

 ```
 sudo apt-get install python-pip
 ```

### 2. Python Packages

1. Before installing the Python packages, run the following command to upgrade `pip`

 `sudo pip install -U pip`

2. Run the following list of commands to install all the required packages

 **Numpy and Scipy**

 ```
 sudo apt-get install gfortran libatlas-base-dev
 pip install --user numpy scipy
 ```
 **Matplotlib**

 ```
 sudo apt-get install libpng12-dev libfreetype6-dev libxft-dev
 pip install --user matplotlib
 ```

 **Astropy**

 ```
 pip install --user --no-deps astropy
 ```

 **PyFITS**

 ```
 sudo apt-get install python-tk
 pip install --user pyfits
 ```

**Note 1**: It's recommended to set the `--user` flag to install the packages for the local user only. Alternatively, you can perform a [systemwide installation](https://www.scipy.org/install.html#install-systemwide-via-a-linux-package-manager) with `apt-get`.

**Note 2**: The `--no-deps` flag is set to tell pip to not upgrade numpy when installing astropy.

### 4. AstrOmatic Software

1. If you haven't yet, ensure that MacPorts is up-to-date 

 `sudo port selfupdate`

2. Install the [ATLAS](http://math-atlas.sourceforge.net/) library

 `sudo port install atlas +nofortran`
 
 ___WARNING: this will take several hours, and is best done overnight.___

2. Run the following list of commands to install the AstrOmatic software:
 ```sh
 sudo port install sextractor 
 sudo port install swarp
 sudo port install scamp
 sudo port install missfits
 sudo port install cdsclient
 ```

### Final Step: Download the repository and create the configuration file

1. [Download](https://github.com/maxperry/photometrypipeline/archive/master.zip) and unzip the repository into your desired location, then rename the unzipped directory to `photometrypipeline`

2. Open the terminal and `cd` into the unzipped directory

2. Use the provided [make_config]() script to create a configuration file and set the paths to the AstrOmatic software, as well as other default parameters

 ```
 sh ./make_config.sh
 ```

 The configuration file will be saved to `photometrypipeline/photometrypipeline/reduction/auto/pipeautoproc.par` where the first component of the path is the repository's root directory. 