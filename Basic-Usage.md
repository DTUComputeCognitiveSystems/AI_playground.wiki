The AI-playground contains some source files, many of which can be independently run for testing and using specific tools, as well as notebooks that were designed for teaching with an emphasis on easy usage and a set of learning objectives.  

Before running the software you may want to take a look at our [installation guide.](https://github.com/DTUComputeCognitiveSystems/AI_playground/wiki/Installation)

# Running a Notebook   
After installing follow these steps:
1. Open Jupyter Notebook either from a terminal (`jupyter notebook`) or with the launcher that came with Anaconda.
2. Navigate in Jupyter to the repository and into the notebooks directory: `AI_playground/notebooks`.
3. Open any notebooks you want.

### JupyterLab
[JupyterLab](https://github.com/jupyterlab) is a more advanced and much more usefull user-interface for Project Jupyter, and can optionally be used as well.  
Because it is so new it does require a couple of extra packages to work with widgets and Matplotlib.  
Look at the guide in [jupyter-matplotlib](https://github.com/matplotlib/jupyter-matplotlib) for making these things work.  
Then type `jupyter lab` in a terminal to get started. 
Cell with `%matplotlib notebook` in them will need to have this replaced by `%matplotlib ipympl`.

---
# Running Source Scripts
All scripts are run from the top directory `AI_playground`. Examples of how to run a script on Windows and Linux
are shown below, using the snapshot.py-script which opens the webcam for storing photos.  

To run a script in the command line on **Windows** type:
``` 
SET PYTHONPATH=.
python src\image\video\snapshot.py
``` 

To run a script in a terminal on **Linux** type:
``` 
PYTHONPATH=. python src/image/video/snapshot.py
``` 