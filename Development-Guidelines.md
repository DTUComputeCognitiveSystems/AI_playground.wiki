This page contains guidelines for how to develop future features, tools and notebooks for the repository.

## Source files
#### Types
We have source-files separated into two types:
1. Source files with generic tools  
   These files contains the main systems for the playground, and can be borrowed and used by anyone who likes the tools, for example for student projects, startups etc.  
   They reside in `AI_playground/src/`
1. Source files with content for notebooks  
   These files only contain methods and classes used by the notebooks and are thus very specifically developed for teaching and visualization. They are not particularly handy for other projects, but may of course also be used if wanted.  
   They reside in `AI_playground/notebooks/src/`

#### Source Files Design
All source files show follow the following design guidelines:
1. They should follow the [PEP8 Style Guide](https://www.python.org/dev/peps/pep-0008/).
   Developers are advised to use IDEs with automated tools for following this style.

1. All source code is encapsulated into classes and methods for ease of use.  

1. Any runnable script must have the scripted part within the [standard main scope check](https://docs.python.org/library/__main__.html) of Python (see below for an example of a source-file). We encourage developers to include a main scope check at the bottom of most source files, containing simple tests or exemplary usage of the code of the file.

1. All classes and functions follow the general structure of the existing repository and have useful documentation strings. The doc-strings can follow the [PEP257 Docstring Conventions](https://www.python.org/dev/peps/pep-0257/) or the styles of the used IDE, but should be easily readable by other developers.

1. It is recommended to develop features and tools in normal Python files and them integrate them with notebooks afterwards. All general tools should be usable outside of Jupyter as well. 


## Notebooks
Notebooks should in general be very simple to use and require basically no knowledge of programming. We expect students to be in programming courses in parallel with working with the notebooks.  
We therefore encourage encapsulation of notebook-related code into files stored in `AI_playground/notebooks/src/` and the usage of [IPython Widgets](https://ipywidgets.readthedocs.io) for interacting with the tools.

#### Committing Notebooks
**Do not** commit with outputs when committing notebooks.  
In Jupyter, select `Cell -> All Outputs -> Clear` before committing.  

If a notebooks is committed with outputs, then other developers may have to merge VERY large files with little and possibly no code-difference, but simple different outputs. 


## Repository Structure
The main structure of the repository is:
```
AI_playground/
    documentation/
        installation    <- Toolbox installation instructions.

    notebooks/          <- Interactive notebooks for teaching and showing.
        figures/        <- Figures for notebooks.
        src/            <- Source files only made for the notebooks.
        
    src/                <- Content of main code and tools.
        real_time/      <- Generic tools for running real-time systems.
        image/  
        text/
        audio/
```

 

