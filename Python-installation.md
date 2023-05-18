Good Resource this is based on: https://www.linuxcapable.com/how-to-install-python-3-10-on-ubuntu-22-04-lts/

Prep - Linux (mainly for new servers)

You may need a C compiler if you haven’t yet downloaded: sudo apt update && sudo apt install build-essential

Other dependencies:  sudo apt install build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libsqlite3-dev libreadline-dev libffi-dev curl libbz2-dev pkg-config make -y

Python3.11 and Ubuntu 20+ sudo apt install libpq-dev

Installation - Linux

  Download the latest version, ie 3.10.x

Choose Gzipped Tarball

Copy link and run wget LINKYOUCOPIED to download a python file like Python3.10.xxx

Unzip to directory: tar -xvf UNZIPPEDPYTHONFILE you will now have a directory like Python3.10.xxx

Optional: sudo mv Python3.{version} /opt/ Move python installation directory to /opt/ to keep home clean

cd into the directory and run each command  :

 ./configure --enable-optimizations

make Builds Python

sudo make altinstall Installs the binaries, this step may take some time. altinstall skips creating the python link and the manual pages links, install will hide the system binaries and manual pages. This means that we will leave the system python installation untouched

Python is now installed. Last step is to configure the system links, fill in {version} by tabbing: sudo ldconfig /opt/Python3.{version}

Be careful which commands use sudo as running the ./configure or first make as sudo will cause Python to have files which require elevated permissions.

Installation - macOS

  Download and install the latest version, ie 3.10.x

Create A Virtual Environment for Python

Virtual environments are siloed environments that let you install any packages / modules to python that you wish, this will not have any impact on the original installation of python. This allows you to have separate environments for separate projects or separate versions of python, all without ever modifying your original pristine version of python.

If you do not have a directory for your virtual environments yet, make one:

mkdir ie: mkdir ~/venv

or for VSCode put a directory in the project directory mkdir ~/PROJECTNAME/.virtualenv

Assuming your target python you’ve installed is python3.10 run:

python3.10 -m venv ~/venv/MYENVNAME for example python3.10 -m venv ~/venv/james-test-env

or for VSCode: eg for .virtualenv in the project directory: python3.10 -m venv ~/PROJECTNAME/.virtualenv

Test your virtual environment by:

Before activating, check which installation the word ‘python’ is pointing to: by running

which python

which python3.10

Activate your environment

source ~/venv/MYNAME/bin/activate

Note that next to your prompt you should see (MYNAME) so you know you’re using that python environment

Check your python virtual environment

which python should this time point to one you made in step 2

Running python should start your correct version of python, ie 3.10



Install Python Packages

Packages are modules that extend pythons features. The majority of work you do will likely be done using packages. The core packages you should get are: pandas, sqlalchemy, requests though there will likely be many packages you install overtime.

Activate your environment:

source ~/venv/MYNAME/bin/activate

Use Pip to install packages

pip install PACKAGENAME ie pip install pandas, sqlalchemy or pip install pandas