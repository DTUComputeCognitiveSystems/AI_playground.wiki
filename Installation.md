This page contains information on how to install the requirements for running the notebooks/scrips.  

# Description of the Prerequisite Software
Here is a quick overview of what we need on your computer to run our software.  
If you already know Python and have worked with data-science before then simply skip this section. 


**Anaconda** is the most popular python data-science platform.  
It is a bundle of

- Integrated Developement Environments (IDEs), which are applications for computer programming (text-editors with programming tools). 
	- Spyder: A python IDE for working with python files with testing and debuggin facilities. 
	- Jupyter Notebook: A web-based intaractive computing notebook environment (what your notebooks will probably run viewed in).
	- JupyterLab: A more advanced version of Jupyter Notebook, which you may also be using. 
- Python Packages, which are collections of python-code that can be downloaded and used by others.
	- Numpy, SciPy, ScikitLearn, Matplotlib and many other very popular packages for working with data-science. 


**TensorFlow** is a library created and developed by Google in collaboration with the open-source community, which has advanced tools for machine learning, with a special forcus on Deep Learning and Neural Networks.  

**Keras** is a library build ontop of TensorFlow, which simplifies many of the operations of TensorFlow.  

**OpenCV** is a library for working with images and cameras. We use it to reach your webcam (when you run the related notebook).  


# Installation Prerequisites 

This guides you on how to install the prerequisites needed for running the notebooks. 

### Installing Anaconda
Follow the instructions in the anaconda user guide:

* [Windows](https://conda.io/docs/user-guide/install/windows.html)
* [macOS](https://conda.io/docs/user-guide/install/macos.html)
* [linux](https://conda.io/docs/user-guide/install/linux.html)

### Python packages
In a command prompt type in the following commands:

* **Tensorflow**
	* Only CPU version: `pip install tensorflow` 
	* If you have a nvidia-gpu in your laptop: `pip install tensorflow-gpu`. This also requires you to have a recent version of CUDA Toolkit, cuDNN and nvidia driver installed. Please see [tensorflow install instructions](https://www.tensorflow.org/install/) for more info.
* **Keras**
	* `pip install keras`
* **OpenCV**
	* `pip install opencv` for linux and mac users
	* `conda install -c menpo opencv` for windows users

To test out if everything is installed correctly, open a python console (type `python` in the command promt`) and type hereafter the following commands

```
import tensorflow
import keras
import cv2
```

# Installing AI-Playground

### The simple version
You can download the software by

- Go to [AI-playground](https://github.com/DTUComputeCognitiveSystems/AI_playground).
- Click "Clone or download" (green button).
- Click "Download ZIP".
- Unzip the file by
	- `unzip AI_playground-master.zip` in the downloads directory on Linux.
	- Right click on the zip file and select unzip in Windows.
- Move the new directory to wherever you want to keep your work (you will be changing these files as exercises, so make sure to keep them somewhere).

### The hacker way
Open a command prompt in a folder of your choice and type in the following command

`git clone https://github.com/DTUComputeCognitiveSystems/AI_playground`