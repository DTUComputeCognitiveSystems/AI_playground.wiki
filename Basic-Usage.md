# Basic Usage
The AI-playground contains some source files, many of which can be independently run for testing and using specific tools, as well as notebooks that were designed for teaching with an emphasis on easy usage and a set of learning objectives.

### Running a Notebook
For running notebooks we recommend installing the [Anaconda distribution of Python](https://www.anaconda.com/download).  

After installing follow these steps:
1. Open Jupyter Notebook or JupyterLab either from a terminal or with the launcher that came with Anaconda.
2. Navigate in Jupyter to the repository and into the notebooks directory: `AI_playground/notebooks`.
3. Open any notebooks you want.

---
### Running Source Scripts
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


### Repository Structure
The main structure of the repository is:
```
AI_playground/
    documentation/
        installation    <- Toolbox installation instructions 

    notebooks/          <- Interactive notebooks for teaching and showing.
        figures/        
        
    src/                <- Content of main code and tools.
        real_time/      <- Generic tools for running real-time systems.
        image/  
        text/
        audio/
```