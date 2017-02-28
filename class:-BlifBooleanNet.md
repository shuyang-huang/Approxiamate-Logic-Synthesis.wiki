# `class BlifBooleanNet`
***

This class implements an implementation of a Boolean network defined by a `.blif` file.

+ Interface in file `MFFC/interface.h`
+ Implementation in `MFFC/interface.cpp`
+ Implementation of algorithms in `MFFC/net_algorithms.cpp`

Functionalities includes:

(*Currently this list is not complete!*)

* `CircuitProfile profile(int samples);` function profiles a circuit by randomly generate `samples` number of samples and for each node record number of times it being true. The inputs are supposed to be generated randomly. 

