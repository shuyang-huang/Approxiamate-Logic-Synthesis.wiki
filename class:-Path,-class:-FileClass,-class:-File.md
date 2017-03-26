# class: Path, class: FileClass, class: File
***
These classes implements a very simple path manager.
You can easily manipulate path as follows:
```cxx
// Defines a "Path" object, you can also end it with "/", which is the same.
Path circuit("/home/circuit"); 
// prints '/home/circuit/Myfile.blif', this overloads the "/" operator on path
std::cout << circuit / "Myfile.blif" << std::endl; 
// Defines a "template" for files ends with '.blif"
FileClass fBlif(".blif");
// Generates a "File" Object with name "test.blif"
File test = fBlif("test");
// A File Object is compatible with std::string:
// prints "/home/circuit/test.blif"
std::cout << circuit / test << std::endl;
// Files can have extra "tags", e.g.
// This prints "/home/circuit/test_0.blif"
std::cout << circuit / test["0"] << std::endl;
// [] operator again returns File object, so that you can do:
// prints "/home/circuit/test_0_1.blif"
std::cout << circuit / fBlif("test")["0"]["1"] << std::endl;
// Specially this tags also overloads integers, you can also
// prints "/home/circuit/test_0_abc.blif"
std::cout << circuit / fBlif("test")[0]["abc"] << std::endl;
```

