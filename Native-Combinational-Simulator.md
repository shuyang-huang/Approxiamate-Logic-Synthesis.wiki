# Module: Native Simulator
***
This is piece of program that translate a blif file directly into C++ code and compiles it into a dynamic library.  The system load that library and simulates the circuit by executing functions on that. This is proved to be even more effective than VCS, due to the following 2 main reasons:

1. It only deal with combinational circuits, thus we could safely ignore timing issues and sequential effects, allows the code to run in maximum efficiency.
2. It provides native interface. Inputs and outputs of the circuits are made through native binding, other than textual inputs. This allows structure data being transfered being modules whithout copying/creating/parsing textual files. 

Implementation of the translator:
* Interface location: `MFFC/interface.h`,
* Method: `BlifNetwork::exportToCpp()`
* Implementation: `MFFC/convert_to_cpp.cpp`
* Notes: 

You can change the I/O datatype (from `int` to `char` etc.) by changing line 167 in `MFFC/convert_to_cpp.cpp`. The macro `TYPE` in the string literal determines the type. Note if you do this you would need to the change the simulation runner code for the function prototype.

* The generated `cpp`
The main circuit simulation function is called `circuit`, it takes 3 arrays as inputs (without size of the array), named (left to right) `input`, `output`, `node[]`. Where `node[]` refers to internal nodes. The correspondance between array elements and string name of a node is given by 2 special functions `inputNode()`, `outputNode()` and `internalNode()`. The return value of these functions provides map from array index to name of the node.

Implementation of the simulation runner:
* Interface location: `MFFC/interface.h`, 
* Methods: `BlifNetwork::verifySimulator()` and `BlifNetwork::profileBySimulation()`.
* Implementation: `MFFC/prof_sim.cpp`
* Notes:
`verifySimulator()` runs our native simulator and compares the result with the BDD evaluator. It requires a BDD to be built before using BDD evaluator. Thus this could be impossible for some circuits. 

`profileBySimulator()` as its name suggests, run the native simulation. It returns an instance of class `BlifNetwork::SimulationResult`. The definition is given in `MFFC/interface.h`. It's attribute name should be self explanatory. Note the `(\w+)Results` attributes are vector of vectors. The outermost layer is number of samples, and each internal layer corresponds to a node. For instance, given 2 samples and 3 inputs, the `inputResult` result would be like `{Vector<int>[3],Vector<int>[3]}`. The `(\w+)Name` attributes acquires the name of the nodes.

## Ordering of variables

All the ordering in the program follows the following 2 rules 
* Ordering begins with 0
* We order the inputs/variables etc. by their index. 
For example, when you use `vector<String> v{"x1", "x2", "x3"}`, to perform a projection on the simulation result, we see that `v[0]=="x1"`, `v[1]=="x2"`, `v[2]=="x3"`. Thus the order of the inputs (ascending) is `x1, x2, x3`. When you access them, for example you access them by `string s("110")`, we see that `s[0] == '0'`, `s[1]=='1'` and `s[2]=='0'`. This corresponds to `v[0]`, `v[1]`, `v[2]`. Thus you are selecting `v[1] == "xs"` and `v[2] == "x3"`