```cxx
#include <common.h>
#include <resource.h>
#include <random>
#include <ctime>
#include <iostream>

#include "../circuit/interface.h"
#include "../abc_expansion/ex_abc.h"


int main() {

    auto& abc = ExAbc::getInstance();

    auto& abc = ExAbc::getInstance();
    abc.reboot();
    abc.loadBlif(TempPath / "C880__0.blif");
    abc.execute("sweep");
    abc.map();
    std::cout << abc.postMapArea() << std::endl;

    return 0;
}
```