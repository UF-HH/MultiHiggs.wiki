The following repositories are contained in the sixBanalysis folder:

* ``interface`` : definition of C++ classes
* ``src`` : implementation of C++ classes
* ``test`` : C++ code that is built as executable
* ``config`` : text config files used to configure the executables
* ``scripts`` : scripts to setup and run the analysis code (batch submission, etc)
* ``data`` : all the additional information that is used in analysis and passed to executables (SF, lumi JSONs, etc)
* ``input`` : txt input files for datasets file lists
* ``studies`` : container for all type of code for standalone studies for analysis development
* folders for building and storing executables (``bin``, ``lib``, ``obj``), no work done there


## Installation
```
cmsrel CMSSW_10_2_18
cd CMSSW_10_2_18/src
cmsenv
git cms-addpkg CommonTools/Utils CondFormats/JetMETObjects CondFormats/Serialization FWCore/MessageLogger FWCore/Utilities JetMETCorrections/Modules
scram b -j 4
git clone https://github.com/UF-HH/sixB
cd sixB/analysis/sixBanalysis/
source scripts/setup.sh
make exe -j
```

## Setting up and running
You need to run the setup command once for every new shell, from ``sixB/analysis/sixBanalysis``
```
source scripts/setup.sh
```

To compile all code:
```
make exe -j
```

Now code under ``test/`` is available as an executable and is in the local execution path, e.g. you can type ``skim_ntuple.exe``
