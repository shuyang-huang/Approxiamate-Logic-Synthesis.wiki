# Precomp: Enumerating through functions with < 6 inputs
---

This is an independent utility program:

* Location: `util/precomp`
* Entry point: `util/precomp/gen.cpp`
* Major implementation: `util/precomp/{lut3, lut4, lut6}.cpp`, `util/precomp/common.h`

This program enumerates all decomposable functions with less than 6 inputs.

The result of the enumerations are in `decomp_lut3`, `decomp_lut4`, `decomp_lut5` respectively.

A function is represented by an integer, for a 3 input function, its truthtable has 8 terms, thus an 8 bit integer. The minterms are store, from m0 to m7, in the least bit to the most bit.

Currently we doesn't take down what the decomposition is, just the fact that it can be decomposed. We can change that in the future.

## Probably interesting:
* [Approximate string matching](https://en.wikipedia.org/wiki/Approximate_string_matching)
* [Hamming distance](http://stackoverflow.com/questions/6389841/efficiently-find-binary-strings-with-low-hamming-distance-in-large-set)
* [BK-tree](https://en.wikipedia.org/wiki/BK-tree)