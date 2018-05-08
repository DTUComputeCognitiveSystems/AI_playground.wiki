For running real time systems, we have in this project created a set of classes, which can run a real time loop while interacting with the other components of the project. The following describes how these classes work.  

# General Idea
The idea is to create an object, called the **real time backend**, which is in charge of running the real time loop. Other classes can be attached to a real time loop through an **interface** allowing them to run some code at each iteration of the main loop.  
In pseudo-code this looks like (not an actual example):
```python
backend = RealTimeBackend()              # This creates a real time loop ready for running.
interface_class = IntefaceClass()        # This is some class that would like to run some code at each iteration.
backend.add_interface(interface_class)   # We add the interface to the loop.
backend.start()                          # We run the loop with all added interfaces. 
```

# Real Time Backends
`BackendLoop` is the base class of real time loops. We have a couple of implementations of this class:
- `MatplotlibLoop`  
   Matplotlib has some classes for making animations (updating a plot iteratively). This backend uses this functionality for running the real time loop and thus integrates well with systems that need to visualize something while running. 
- `BackgroundLoop`  
   A Python scheduler-based (`sched`) loop which is much more efficient that the Matplotlib-version, but is not made for making animation visualisations. 
- `TextInputLoop`  
   A special case of real time loops, where the loop only updates when the user passes it some text. The rate of the loop is thus very inconsistent and based on the users actions. 
- `IPythonLoop`  
   An attempt at making a version of `MatplotlibLoop`, which was more oriented at notebooks with inline plots. *Has not been finished yet*.


# Real Time Interface
`BackendInterface` is a class which defines a set of methods used for performing actions in the real time setup. If you wants to make a class which can run some code for a real time purpose then you can extend `BackendInterface`, implement its classes and add it to a backend.  
The methods in question are:
- `def _loop_initialization(self)`  
  This method is run before the loop and is used to initialise anything needed for the loop.  
  This can be initialisations of variables, models, figures, plots etc. 
- `def _loop_step(self)`  
  This is the method with all the "work". It contains everything done at each iteration. 
- `def _loop_stop_check(self)`  
  Can be used to say when the interface object is done with its job (optional - you can just return False always).
- `def _finalize(self)`  
  Used to finish up things after the process (optional). Could for example be to save some results or to close a figure. 
- `def _interrupt_handler(self)`  
  Used for when the loop exits prematurely (optional). Could be used for writing a crash report etc. 

`BackendInterfaceObject` is a dynamic version of `BackendInterface`.  
It can be initialised as it is (but won't do anything), and can be added some methods dynamically for the real time loop. 

# Examples
The script part of [background_backend.py](https://github.com/DTUComputeCognitiveSystems/AI_playground/blob/master/src/real_time/background_backend.py) contains two examples of how to use the real time backend and an interface.  
- [Example 1](https://github.com/DTUComputeCognitiveSystems/AI_playground/blob/master/src/real_time/background_backend.py#L86) shows how to make a simple set of prints in a real-time loop using `BackendInterfaceObject`.
- [Example 2](https://github.com/DTUComputeCognitiveSystems/AI_playground/blob/master/src/real_time/background_backend.py#L107) shows how to implement and interface-class, which is more flexible for advanced usage. 