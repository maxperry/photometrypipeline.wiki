Below are the step-by-step instructions for installing the pipeline on macOS (OS X), as an alternative to `pip` or `$ python setup.py`.

The instructions below are also provided as an automated [bash script](), however [installation tools](#installation-tools) and [Python environment](#python-environment) still need to be setup up first.

### Installation tools

1. Download and Install [Xcode](https://itunes.apple.com/us/app/xcode/id497799835?mt=12) from the AppStore

2. Once you have Xcode installed, open a terminal, run `xcode-select --install`

 See [here](https://guide.macports.org/#installing.xcode) for more information.

2. [Install MacPorts](https://www.macports.org/install.php)


### Python Environment

While macOS already ships with Python, we recommend to get the current stable production version from `brew`. Otherwise, please skip to step 3.

1. To install `brew`, open a terminal and run

 `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

2. To install Python, run `brew install python` 

Finally, we need to install also `easy_install` and `pip`.

3. To install `easy_install`, in the terminal run
 
 `curl https://bootstrap.pypa.io/ez_setup.py -o - | sudo python`

4. To install `pip`, run `sudo easy_install pip`

More information available [here](http://stackoverflow.com/a/17271838) and [here](http://stackoverflow.com/a/29188667).