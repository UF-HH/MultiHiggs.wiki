# Submitting skims

Processing of large datasets can be sped up by running several jobs on sub-portions of the input file lists.
The splitting of filelist and generation of condor jobs is handled by the ``submitSkimOnBatch.py`` script that performs the following actions:

- check and renew voms proxy if needed
- prepare the folder structure for local submission and on eos
- tar the analysis folder and send it to eos (this is done only if needed, as the code checks whether the tar is already present in the expected destination)
- split the input file list in njobs sublists
- generate the .sh script to run on condor and the .jdl file to submit it
- submit the jobs to condor

When submitting a skim, you need to pass a string to ``--tag`` that determines a group of samples to be skimmed with the same code.
A tag is associated to an individual .tar file of the analysis folder (so every skim in the tag group is done with the same code).
Reuse the same ``--tag`` on all the input file lists that you want to skim.

The individual sample name is created from the filelist name, or can be overridden with ``--outputName``.

**NOTE** : all the options that are not explicitly used by the argument parser of ``submitSkimOnBatch.py`` are forwarded to the C++ skim code with no changes. Pay attention to _not define in the script parser options that have the same name as in the C++ skim code_ (otherwise you loose the capability to use this option in the C++ skim).

### Working directory structure
```
skim_jobs/
|-------- /tag/
          |----- sample1/
          |----- sample2/
          |----- sample.../
``` 

### EOS directory structure
```
base_path/
|-------- /tag/
          |----- analysis_tar/
          |----- sample1/
                 |-------- filelist/
                 |-------- output/
          |----- sample2/
                 |-------- filelist/
                 |-------- output/
``` 

Note: ``base_path`` defaults to ``/store/user/<username>/sixb_ntuples/`` but can be overridden with ``--outputDir`` (xrootd server is added automatically).

Note: please execute the command from ``the base ``

### Example skim command

```
python scripts/submitSkimOnBatch.py --input input/Run2_UL/2018/TTJets.txt          --tag UL2018_test --cfg config/skim_ntuple_2018_ttbar.cfg
python scripts/submitSkimOnBatch.py --input input/Run2_UL/2018/SingleMuon_Run2.txt --tag UL2018_test --cfg config/skim_ntuple_2018_ttbar.cfg --is-data
```

this command submits jobs under the tag ``UL2018_test``, and the two samples created are named ``TTJets`` and ``SingleMuon_Run2`` . The fields ``--cfg`` and ``--is-data`` are forwarded to the C++ skim.

# Checking skim status

# Resubmitting

# Generating skim filelist