This page contains guidelines for how to develop future features, tools and notebooks for the repository.

## Source files
#### Source File Types
We have source-files separated into two types:
1. Source files with generic tools  
   These files contains the main systems for the playground, and can be borrowed and used by anyone who likes the tools, for example for student projects, startups etc.  
   They reside in `AI_playground/src/`
1. Source files with content for notebooks  
   These files only contain methods and classes used by the notebooks and are thus very specifically developed for teaching and visualization. They are not particularly handy for other projects, but may of course also be used if wanted.  
   They reside in `AI_playground/notebooks/src/`

#### Source Files Design
All source files should follow the following design guidelines:
1. Follow the [**PEP8 Style Guide**](https://www.python.org/dev/peps/pep-0008/).
   Developers are advised to use IDEs with automated tools for following this style.

1. All source code is encapsulated into classes and methods for ease of use.  

1. Any **runnable script** must have the scripted part within the [**standard main scope check**](https://docs.python.org/library/__main__.html) of Python (see below for an example of a source-file). We encourage developers to include a main scope check at the bottom of most source files, containing simple tests or exemplary usage of the code of the file.

1. It is recommended to develop features and tools in normal Python files and them integrate them with notebooks afterwards. All general tools should be usable outside of Jupyter as well. 

1. All classes and functions follow the general structure of the existing repository and have useful documentation strings. The doc-strings can follow the [PEP257 Docstring Conventions](https://www.python.org/dev/peps/pep-0257/) or the styles of the used IDE, but should be easily readable by other developers.

1. Make doc-strings for your classes and methods, but avoid doc-string for files. Eg. do not specify author, python-path, encoding, creation date (we use VS) and other fun stuff at the top of the files. 

1. All imports at top of files and [no starred imports](https://stackoverflow.com/questions/2386714/why-is-import-bad).

1. When working with paths, use `Path`-object from `pathlib`. All path-operations can be handled in an object-oriented manner and integrates with all operating systems.  
   Runnable example:
   ```Python 
   from pathlib import Path

   working_directory = Path.cwd()
   relative_path = Path("relative", "path", "to", "a", "file.txt")  # This path is relative
   absolute_path = relative_path.resolve()  # This path is absolute
   print(working_directory)
   print(absolute_path)
    ```

#### Source File Example
```Python
import numpy as np  # Imports at top


class SomeClass:  # Class that can be used throughout project
    def __init__(self, var1):
        """
        Description of class.
        :param list var1: Description of parameter.
        """
        self.var1 = np.array(var1)


def some_method(x, y, z):  # Method that can be used throughout project
    """
    Description of method.
    :param int x: Description of parameter.
    :param int y: Description of parameter.
    :param int z: Description of parameter.
    """
    return x + y + z 


if __name__ == "__main__":  # This is the script-part of the file.
    test = some_method(1, 2, 3)
    test2 = SomeClass([1, 2, 3])
```

## Notebooks
Notebooks should in general be very simple to use and require basically no knowledge of programming. We expect students to be in programming courses in parallel with working with the notebooks.  
We therefore encourage encapsulation of notebook-related code into files stored in `AI_playground/notebooks/src/` and the usage of [IPython Widgets](https://ipywidgets.readthedocs.io) for interacting with the tools.

#### Guidelines
1. **Imports**
   - You may need to move up a directory or add a path the the PATH-variable to import correctly.  
     Look at the existing notebooks for solutions.
   - Keep all import at the very top
   - [No starred imports](https://stackoverflow.com/questions/2386714/why-is-import-bad)
   - Jupyter does not look for unused variables and imports, so make sure to check whether all imports are used.  
     You can download you notebooks as a Python-file (`File -> Download as -> Python (.py)`) if you want to check unused parts in an IDE.  
     Remove unused parts, as they slow down the notebooks.  

#### Committing Notebooks
**Do not** commit with outputs when committing notebooks.  
In Jupyter, select `Cell -> All Outputs -> Clear` before committing.  

If a notebooks is committed with outputs, then other developers may have to merge VERY large files with little and possibly no code-difference, but simple different outputs. 


## Repository Structure
The main structure of the repository is:
```
AI_playground/
   notebooks/         <- Interactive notebooks for teaching and showing.
      exercises/      <- Notebooks with exercises for understanding AI.
         src/
         figures/
      experiments/    <- Notebooks with interactive experiments for training and using AI.
         src/
         figures/
        
   src/               <- Content of main code and tools.
      real_time/      <- Generic tools for running real-time systems.
      image/          <- Tools for images and video.
      text/           <- Tools for textual data.
      audio/          <- Tools for audio.
      utility/        <- Generic tools that belong nowhere.
```