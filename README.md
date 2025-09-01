# TradeFIX
Implementation of a FIX engine in Python capable of establishing sessions, exchanging financial messages, and managing client-server communication in the command line.
The setup isntructions below employ the conda version of Python 3.7. Head over the miniconda [website](https://docs.conda.io/en/latest/miniconda.html) and download the Python 3.7 installer for the appropriate OS.

After downloading and installing, use conda to create a virtual environment so that nothing else interferes with the project's packages:

## Getting started
The FIX client should be preferably be run in a virtual environment to prevent interference with any external Python packages on the computer.   


```sh
conda create -n FIX_trader python=3.7
```
*FIX_trader* is the name of the virtual environment(can be named as per personal preference). We also tell it to install Python in the virtual environment. Then activate the virtual environment:

```sh
conda activate auto_trader
```

Once inside the virtual environment, go to the project folder for this client and install all dependencies:

```sh
pip install -r requirements.txt
```
