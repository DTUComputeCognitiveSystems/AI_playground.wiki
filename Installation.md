This page contains information on how to install the requirements for running the notebooks/scrips.

# Installing Anaconda
Follow the instructions in the anaconda user guide:
* [Windows](https://conda.io/docs/user-guide/install/windows.html)
* [macOS](https://conda.io/docs/user-guide/install/macos.html)
* [linux](https://conda.io/docs/user-guide/install/linux.html)

# Python packages
In a command prompt type in the following commands:
* Tensorflow
  * Only CPU version: `pip install tensorflow` 
  * If you have a nvidia-gpu in your laptop: `pip install tensorflow-gpu`
* Keras
  * `pip install keras`
* OpenCV
  * `pip install opencv` for linux and mac users
  * `conda install -c menpo opencv` for windows users

# Toolbox
Open a command prompt in a folder of your choice and type in the following command

`git clone https://github.com/DTUComputeCognitiveSystems/AI\_playground`