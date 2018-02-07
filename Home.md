Clustertools
============
See the [repository](https://github.com/jm-begon/clustertools) for the code.

Clustertools is a framework for running Python code on super computer. It aims at easing the programmers workload by providing the following facilities:
 - Keeping things simple: one file = one experiment, not one set of parameters.
 - Managing the logs and the results.
 - Manipulating the results through an OLAP interface.
 - Monitoring the states of the computations.
 - Offering an easy to (re)launch only what is not computed yet.

Typical use-case: embarrassingly parallel code
----------------
You have a piece of code and you must run it many times with different parameters.

For illustration purposes, suppose you want to compute the multiplication x*y for x = [4, 5, 6] and y = [6, 7, 8], which yields 9 computations.

In practice, however, you might have a meteorological model to predict the weather and run it with several initial conditions. Or--more likely in Python--some machine learning algorithm to run under several combinations of hyper-parameters. In any case, you probably have like 1,000 or 10,000 computations.

### On your laptop
You quickly write the following
```python
for x in [4, 5, 6]:
    for y in [6, 7, 8]:
        result = x * y
        with open("my_awesome_result_{}_{}.txt".format(x, y), "w) as handle:
            handle.write(str(result))
```
except that if you have 10,000 computations which take some decent time each, you will never get your results in time.

**Drawbacks**: Way too long

### On super computer
You go on your local super computer where you can run your code totally in parallel. Hourray! You write a first script to do the computation (`my_awesome_experiment.py`):
```python
import sys

# argv[0] program name
# argv[1], argv[2] integers
if __name__ == "__main__":
        x, y = sys.argv[1], sys.argv[2]
	with open("my_awesome_result_{}_{}.txt".format(x, y), "w") as f:
		result = int(x) * int(y)
		f.write(str(result))
```
You can now do one of the following:
 - Submit each computation through the scheduler command line (only 10,000 commands)
 - Create 10,000 bash files to launch each computation individually (only 10,000 files)
 - Wrap something to generate all the commands you need, for example [clusterlib](https://github.com/arjoly/clusterlib)

**Drawbacks**: Way too annoying. c'mon, you won't be launching a 10,000 computations by hands. Let's just skip to the next section

### Clusterlib
Instead of managing 10,000 commands/files, you can do with only one (`my_awesome_launcher.py`):
```python
Import os
from clusterlib.scheduler import submit	

if __name__ == "__main__":		
	for x in [4, 5, 6]:
		for y in [6, 7, 8]:
		    job_name = "my_awesome_result_{}_{}".format(x, y)
		    job_command = "python my_awesome_experiment.py {} {} {}" \
				  "".format(job_name+".txt", x, y)
		    script = submit(job_command, job_name=job_name
				    time="10:00", memory="100")	
		    os.system(script)
```
**Drawbacks**: there are things that could be improved upon:
 - Still needs two files: one for the experiment and one launcher.
 - Still some code to launch the the computations (giving the name, etc.)

Note that there are some facilities with clusterlib to save your results in a structured manner.

**Drawbacks**: several things that are still not covered:
 - Still needs two files: one for the experiment and one launcher.
 - Still some code to launch the the computations (eg: explicit cartesian product of the parameters)
 - Monitoring and managing code is not straightforward
 - Nothing is provided to navigate through results easily

as long as using a third party library, it would be nice to tackle several i
### Clustertools
Clustertools alleviate the need for two files as well as some low level details:
```python
from clustertools import ParameterSet, SlurmEnvironment, Computation, Experiment

class AwesomeComputation(Computation):
    def run(self, x, y):
        from clustertools import Result
        result = Result("Multiply")
        result["Multiply"] = x*y
        return result


if __name__ == "__main__":		
    param_set = ParameterSet().add_parameters(x=[4, 5, 6], y=[6, 7, 8])
    experiment = Experiment("my_awesome_experiment", param_set, AwesomeComputation)
    Environment(time="10:00", memory="100").run(experiment)
```
You only need to think in term of experiment, computation and results. 

As long as using a third party library, the more it does, the better. Here are some other advantages:
 - Monitoring computations is straightforward
 - Browsing the result is easy thanks to the OLAP nature of the `Datacube` class.
 - No need to worry about the files
 - Relaunching only those experiments which failed is straightforward