## `class Path; class FileClass; class: File;`
***
These classes implements a very simple path manager.

+ Interface in file `common/resource.h`
+ Implementation in `common/resource.cpp`

Constants:
+ `Path ProjectBase` Base path of the project (folder containing top "CMakeLists.txt")
+ `Path McncPath` suppose to contain original MCNC blif files.
+ `Path McncAigPath` suppose to contain the aig version of MCNC test cases.
+ `FileClass fBlif` ".blif" file class

Here comes a very simple (3 minute) tutorial:

*  Defines a "Path" object, you can also end it with "/", which is the same.
```cxx
Path circuit("/home/circuit"); 
std::cout << path.toString() << std::endl;
```
You can use `.sub()` method to construct a path under a given path. No need to worry about the backslashes, they are automatically taken care of.
```cxx
Path subdir = circuit.sub("/abc").sub("ccc//");
// Prints "/home/circuit/abc/ccc/"
std::cout << subdir.toString() << std::endl;
```

* Accesses a file under a directory
```cxx
//prints '/home/circuit/Myfile.blif', this overloads the "/" operator on path
std::cout << circuit / "Myfile.blif" << std::endl; 
```
* Defines a "template" for files ends with `.blif`
```cxx
FileClass fBlif(".blif");
// prints an example of such file
std::cout << fBlif.toString() << std::endl;
```
* This generates a "File" Object with name "test.blif".
A File Object is compatible with `std::string:`
```cxx
File test = fBlif("test");
// prints "/home/circuit/test.blif"
std::cout << circuit / test << std::endl;
```
* Files can have extra "tags", e.g.
```cxx
// This prints "/home/circuit/test_0.blif"
std::cout << circuit / test["0"] << std::endl;
```
`[] operator` again returns File object, so that you can do:
```cxx
// prints "/home/circuit/test_0_1.blif"
std::cout << circuit / fBlif("test")["0"]["1"] << std::endl;
```
Specially this tags also overloads integers, you can also
```cxx
// prints "/home/circuit/test_0_abc.blif"
std::cout << circuit / fBlif("test")[0]["abc"] << std::endl;
```

