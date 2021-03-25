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


## Skim code structure

The core of this repo is the code to skim nanoAOD dataset and embedding the information into a flat ROOT TTree with all the high level information for subsequent manipulation (evaluation of derived quantities, plotting, datacards).
The main elements of the skim code are the following:

* the ``NanoAODTree`` class that provides interface to read and access a nanoAOD dataset
   * based on ROOT TTreeReader and implemented in ``NanoAODTree_ReaderImpl``
   * since the tree structure can change from dataset to dataset, it encapsulated the ROOT TTreeReaderValue/Array into a ``NanoReaderValue/Array`` class that handles the presence/absence of specific branches and can return default values if requested
   * the logic of verifying the trigger decision is handled by the class ``TriggerReader``

* lightweight object classes (``Jet``, ``GenJet``, ``GenPart``, ...) that inherit from ``Candidate``
    * they store the index in the nanoAOD arrays and the p4 of the object. This allows for an easy retrieval of information and copy/assignment of objects between functions, e.g. sending around a ``std::vector<Jet>``
    * Specific information not contained in the class can be accessed with the macro ``get_property(object, nanoAOD_branch_name)`` that reads directly the content of ``nanoAOD_branch_name`` corresponding to the index position of ``object``

* output tree classes. The main skim data is contained in the ``OutputTree`` and the basic normalisation weight events for all processed events are stored in the ``NormWeightTree``
    * both classes have the possibility to add userFloat or userInt (similar to PAT) that will be added to the tree output structure

* an ``EventInfo`` class to store high level information (reconstructed Higgs candidates, selected jets, etc..) to be sent across functions for access and filling
    * uses ``boost::optional`` variables to have an easy way to get unset variables
    * the general idea is to fill through the analysis the EventInfo and then copy from there to the OutputTree all the relevant information

* a ``SixB_functions`` that implements all the "custom" sixB code (selecting gen parsons, pairing jets, etc..)
    * usually a function accesses the NanoAODTree plus optionally the EventInfo (if it has to read/store info) and object collections

* classes that provide helper function of analysis operations
    * ``jsonLumiFilter`` to parse the luminosity certification JSON and check if run/lumi/event are good
    * ``Timer`` to provide a stopwatch for all the code operations and give a final summary
    * ``SkimUtils`` with helper functions to read an input file list and copy data from the EventInfo to the OutputTree
    * ``JetTools`` for applying JER smearing and JEC systematic shift on Jet objects
    * ``PUWeightsReader`` to read custom ROOT files for the pileup and derive the pileup reweight correction