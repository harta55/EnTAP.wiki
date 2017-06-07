# Requirements
* C++11 Compiler
* Perl
* Boost C++ Libraries

GeneMarkS-T must be downloaded separate to include its functionality in the pipeline.


# Installation
Either clone or download the zip archive from the repo.

Within the /enTAP folder (containing CMakeLists.txt), run 

    cmake

To compile enTAP, run

    make

enTAP requires some/all of the following software to run:
1. RSEM (Expression Analysis)
2. GeneMarkS-T (Frame Selection)
3. DIAMOND (Similarity Search)
4. Eggnog-Mapper OR InterProScan (Ontology)

It is entirely possible to run only certain portions of enTAP, although full functionality will be most useful!

If you already have the default software required by enTAP you can skip the following steps. If not, run

    ./setup.sh

This will prompt whether you would like to install/compile the related software. 

