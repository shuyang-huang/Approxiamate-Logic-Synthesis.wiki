# Precomp: Enumerating through functions with <= 6 inputs
---

This is an independent utility program:

* Location: `util/precomp`
* Entry point: `util/precomp/gen.cpp`
* Major implementation: `util/precomp/{lut3, lut4, lut6}.cpp`, `util/precomp/common.h`

This program enumerates all decomposable functions with less **or equal to** 6 inputs.

The result of the enumerations are in `decomp_lut3`, `decomp_lut4`, `decomp_lut5` respectively.

A function is represented by an integer, for a 3 input function, its truthtable has 8 terms, thus an 8 bit integer. The minterms are store, from m0 to m7, in the least bit to the most bit.

Currently we doesn't take down what the decomposition is, just the fact that it can be decomposed. We can change that in the future.

* Updated on Apr.3
The computation returns a templated type `PRECOM_RESULT(size)` where `size` being the templated parameter. It is the number of the inputs of the function under decomposition. This type is actually an unordered map. It becomes `std::unordered_map<std::bitset<1ul << size>, PrecompResultAttribute<size> >` after macro substitution. Let's break it down as follows:

`std::bitset<1ul << size>` is basically the truth table. `1ul << size` is `(unsigned long int)1` shift left `size` bits, essentially `2^size`. This is number of entries of an Boolean function of size `size`. `std::bitset<>` is an library object that packs bits together. Notice the size is a template parameter rather than a construction parameter, thus it must by known compile time. (Forbids `int n = 2; std::bitset<n> x;`). 

The other half is `PrecompResultAttribute<size>`, which is a templated class as follows:

```c++
template<size_t k>
struct PrecompResultAttribute {
    std::bitset<k> maskLeft;       // Inputs of the left function
    std::bitset<k> maskRight;      // Inputs of the right function
    std::bitset<k> maskDiscard;    // Inputs that NOT affacting output
    std::string leftFun;  // string representation of the lhs function
    std::string rightFun; // string representation of the rhs function
    std::string combine;  // The function that combines lhs and rhs
    size_t nLeftInput() const {return maskLeft.count();}
    size_t nRightInput() const  {return maskRight.count();}
    size_t nDiscard() const {return maskDiscard.count();}

    void print() const;
}
```

Here combine can be one of `AND`, `NAND`, `XOR`, `NXOR`, `LEFT`, `RIGHT`. The meaning of the previous 4 are self explanatory. `LEFT` means the function depends only on the `LEFT` function. `RIGHT` means the function only depends on the right function. 

The three functions that begins with `n` counts how many `1`s in the corresponding attribute. attributes begins with `mask` works as follows. Suppose we have a 5 input function `F`. Suppose its 1st, 4t input (count from left) is connect to the left function, and the other to the right function. This is the case where `F` has a decomposition of `F(x1,..,x5) = D(G1(x1,x4), G2(x2,x3,x5))`. Since in the code we require the number of inputs in the lhs is always <= # of inputs in rhs. We have the left `maskLeft = std::bitset<5>("10010")` and the `maskright = std::bitset<5>("01101")`. 

One special mask is the `maskDiscard` attribute. This attribute means that the input **IS NOT** relavant to the output, i.e. the function actually doesn't depend on it. This means we can further reduce number of gates in the circuit. Since for every funtion `f(x, y0, y1, ..., yn) = x f(1, y0, ..., yn) + x' f(0, y0, ...,yn)`, if `x` is irrelavant, we must have `f(1, y0, ..., yn) == f(0, y0, ..., yn)`. These two are called *cofactor*s of `x`. This is used to verify the correctness of `maskDiscard` attribute in the code. 

## Probably interesting:
* [Approximate string matching](https://en.wikipedia.org/wiki/Approximate_string_matching)
* [Hamming distance](http://stackoverflow.com/questions/6389841/efficiently-find-binary-strings-with-low-hamming-distance-in-large-set)
* [BK-tree](https://en.wikipedia.org/wiki/BK-tree)