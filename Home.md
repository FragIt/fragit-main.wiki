# FragIt Wiki
FragIt is a tool to generate input files for fragment based methods in quantum chemistry codes from [any molecule](http://openbabel.org/docs/2.3.0/FileFormats/Overview.html).
FragIt uses [SMARTS](http://www.daylight.com/dayhtml/doc/theory/theory.smarts.html) to fragment molecules and the [FragIt paper](http://www.plosone.org/article/info%3Adoi%2F10.1371%2Fjournal.pone.0044480) details the choice in style for the SMARTS patterns.
FragIt was created out of a need to fast and reliably generate input files for fragment based methods because the input files tend to be difficult to manage by hand, especially for large systems such as proteins and polymers.
You can always find the [latest stable release of FragIt on Github](https://github.com/FragIt/fragit-main/releases).

Currently it supports the [Fragment Molecular Orbital (FMO)](http://en.wikipedia.org/wiki/Fragment_Molecular_Orbital) method which is available in [GAMESS](http://www.msg.ameslab.gov/gamess/).
Additional support to generate input for the [Molecular Fractionation with Conjugate Caps](http://scitation.aip.org/content/aip/journal/jcp/119/7/10.1063/1.1591727) is included.
New input generators for other formats can be added easily to enable your favorite method to take full advantage of FragIt.

The FragIt API is used in an assistant script for in the [Polarizable Embedding](http://pubs.acs.org/doi/abs/10.1021/ct1003803) method to help generate embedding potentials based on the Molecular Fractionation with Conjugate Caps principle.

### Introduction

* [How do I use FragIt?](wiki/How-do-I-use-FragIt%3F)