Clustertools
============
See the [repository](https://github.com/jm-begon/clustertools) for the code.

Clustertools is a framework for running Python code on super computer. It aims at easing the programmers workload by providing the following facilities:
 - Keeping things simple: one file = one experiment, not one set of parameters.
 - Managing the logs and the results.
 - Manipulating the results through an OLAP interface.
 - Monitoring the states of the computations.

Typical use-case
----------------
Embarrassingly parallel code: you have a piece of code (eg: a meteorological model that predict the weather given some initial conditions) and you must run it many times with different parameters (eg: different initial conditions). 

Okay, meteorological model are rarely used with Python. Let's say we are doing some machine learning !

### On your laptop
Let's say there are four parameters that can each take ten values. This already leads us to 10,000 computations. Doing it sequentially is not an option (better sit and watch the weather through your window).

**Drawbacks**: Way too long

### On super computer
Now you can run your code totally in parallel, but you have to share resources with others, so there is a nasty scheduler slowing you down somewhere. You write a script to run the code and then only need to call it a 10,000 times from the command line or write 10,000 launcher. Easy!

**Drawbacks**: Way too annoying. Also you end up with 10,000 result files: way too messy.


### [Clusterlib](https://github.com/arjoly/clusterlib)
Using a simple lib, you can reduce the overhead by much.

**Drawbacks**: several things that are still not covered:
 - Still needs two files: one for the experiment and one launcher.
 - Still some code to launch the the computations (eg: explicit cartesian product of the parameters)
 - Monitoring and managing code is not straightforward
 - Nothing is provided to navigate through results easily

### Clustertools
Clustertools solves all these issues.
