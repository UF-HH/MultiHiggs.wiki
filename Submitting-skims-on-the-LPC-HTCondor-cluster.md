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

In every ``sample`` folder the following files are contained:
- the ``skim_6b.sh`` script executed by condor (it received the job idx number from the ``$(Process)`` condor variable as input argument to select the filelist)
- the ``skim_6b.jdl`` file for submission to condor
- the .log, .stdout, and .stderr files that are created by condor
- a ``sub_info.txt`` file with metadata on the jobs submitted (njobs, output name etc)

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

You can check advancement, success and failures of the condor jobs with ``getTaskStatus.py``. You can instruct it to check a folder as:
- ``--folder`` : directly inspect the folder passed
- ``--tag``    : inspect all folders in ``skim_jobs/<tag>``

the two options are mutually exclusive.

The script inspects the condor working folder and determines
- total number of jobs created (from the num. of filelist)
- total number of submitted to condor (from the num. of .log files)
- total number of jobs finished (from the num. of .stdout files, that are transmitted once the job is over. NOTE: early killing might affect this)
- total number of jobs successful (determined by inspecting the content of .stdout and checking execution codes and skim messages)

The script prints a summary of the status for every folder.

### Example command

``` python scripts/getTaskStatus.py --tag UL2018_test```

# Resubmitting

Failed jobs, as determined above, can be resubmitted within the ``getTaskStatus.py`` script using ``--resub``.
**NOTE:** only jobs submitted to condor but failed are resubmitted (failure to submit to condor is very rare and can be handled manually)

The .log, .stdout and .stderr files are moved in a backup folder and a new .jdl file is created to submit only failed jobs.
In order to just check what are the resubmission commands without actually execute any, use ``--test-resub``.

To manually force the resubmission of specific jobs use ``--force-resub-idx 12 13 18 40`` to resubmit the jobs n. 12, 13, 18, 40.  This overrides the automatic list determined from failed jobs.
Typical use case: jobs were removed by the system -> no log -> they still appear as "running".   
You can ignore potential error messages on files not found when they are moved to the backup folder.

### Example command

``` python scripts/getTaskStatus.py --tag UL2018_test --resub```

# Generating skim output filelist

A filelist of successful jobs can be generated automatically with ``getTaskStatus.py`` using the flag ``--makeflist``.
This is useful to be sure to run the subsequent step of the analysis on jobs that ended up successfully.  
The filelist name is generated automatically from the folder name analysed. If you run on a single folder (with ``--folder``) you can set a custom name with ``--flistname``.  
The folder in which this filelist is stored is set with ``--flistdest``.

### Example command

``` python scripts/getTaskStatus.py --tag UL2018_test --makeflist```
