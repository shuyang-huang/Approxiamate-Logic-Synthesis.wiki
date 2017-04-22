```
//
// Created by tripack on 17-3-29.
//

#include <common.h>
#include <resource.h>
#include <random>
#include <ctime>
#include <iostream>

#include "../circuit/interface.h"
#include "../abc_expansion/ex_abc.h"


int main() {

    auto& abc = ExAbc::getInstance();

    abc.loadBlif(TempPath / "C880__0.blif");

    return 0;
}
```