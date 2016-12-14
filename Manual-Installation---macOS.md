Below are the step-by-step instructions for installing the pipeline on macOS (OS X), as an alternative to the package installation with `pip` or `python setup.py`.

_The instructions below are also provided as an automated [bash script](), however [installation tools](#installation-tools) and [Python environment](#python-environment) are still two preliminary steps that are required._

### Installation tools

1. Download and Install [Xcode](https://itunes.apple.com/us/app/xcode/id497799835?mt=12) from the AppStore

2. Once you have Xcode installed, open a terminal, run `xcode-select --install`

 See [here](https://guide.macports.org/#installing.xcode) for more information.

2. [Install MacPorts](https://www.macports.org/install.php)


### Python Environment

While macOS already ships with Python, we recommend to get the current stable production version. This can be done with MacPorts. Otherwise, jump to step 3.

1. In the terminal, run `sudo port selfupdate` to update MacPorts's list of Portfiles
2. To install Python, run `sudo port install python27`

3. Finally, we need `pip` to install `astropy` and other Python packages. In the terminal, run `sudo easy_install pip`

**Note:** If `easy_install` is not found, run
 `curl https://bootstrap.pypa.io/ez_setup.py -o - | sudo python` and repeat the last step.
