The framework is organized around a few core concepts:
* Experiment
* Parameter
* Computation
* Environment
* Result
* State
* Parser

## Experiment, Parameter, Computation
The experiment represents the computation you are doing together with the parameters you are giving to the computation. You usually want to start by defining your computation thanks to the `Computation` class.

### Computation
As its name suggests a `Computation` represent calculation that is just waiting for its inputs to run:
```python
TODO
```
There is a priori no need to instantiate directly a `Computation`, other objects will take care of that.

### Parameters
Parameters are generated through a `ParameterSet` instance. The most basic class generates the cartesian product of all parameter domain


## Environment


## Result, Datacube

## State, Monitor
![States](https://github.com/jm-begon/clustertools/blob/master/states.svg)

## Parser