Here is a quick summary of the steps to run the code from nanoAOD to a data/MC plot. Example codes can be expanded in the text. <br/> <br/>
**We run here an example analysis to select ttbar events with 1mu + 1ele, 2 b-tagged jets**

## 1. Download and setup

Download, setup compile the code following the instructions [here](https://github.com/UF-HH/sixB/blob/master/analysis/sixBanalysis/README.md)

From here on, we will work within the ``sixB/analysis/sixBanalysis`` folder.

## 2. List input files

Find the needed nanoAOD datasets and list their files with DAS or ``dasgoclient``, or use ``input/makeFileList.sh``
<details>
<summary>View code example</summary>

<br/>With a valid GRID proxy (create with ``voms-proxy-init -voms cms``)
```bash
source input/makeFileList.sh /TTJets_TuneCP5_13TeV-amcatnloFXFX-pythia8/RunIISummer20UL18NanoAODv2-106X_upgrade2018_realistic_v15_L1v1-v1/NANOAODSIM input/Run2_UL/2018/TTJets.txt
```
will create the file list ``input/Run2_UL/2018/TTJets.txt``

</details>

_Tip:_ samples extensions generated with the same conditions and gridpacks (usually CMSSW ``_ext`` samples), or data from data taking eras in the same year, can be handled as a single entity in the downstream code by concatenating the individual input lists. Note that this does not apply to stitched samples because each sample, e.g. HT bins, must be normalised to different xs.

<details>
<summary>View code example</summary>

```bash
source input/makeFileList.sh /JetHT/Run2018A-UL2018_MiniAODv1_NanoAODv2-v1/NANOAOD input/Run2_UL/2018/JetHT_Run2018A.txt
source input/makeFileList.sh /JetHT/Run2018B-UL2018_MiniAODv1_NanoAODv2-v1/NANOAOD input/Run2_UL/2018/JetHT_Run2018B.txt
source input/makeFileList.sh /JetHT/Run2018C-UL2018_MiniAODv1_NanoAODv2-v1/NANOAOD input/Run2_UL/2018/JetHT_Run2018C.txt
source input/makeFileList.sh /JetHT/Run2018D-UL2018_MiniAODv1_NanoAODv2-v1/NANOAOD input/Run2_UL/2018/JetHT_Run2018D.txt
cat input/Run2_UL/2018/JetHT_Run2018A.txt input/Run2_UL/2018/JetHT_Run2018B.txt input/Run2_UL/2018/JetHT_Run2018C.txt input/Run2_UL/2018/JetHT_Run2018D.txt > input/Run2_UL/2018/JetHT_Run2018_full.txt
```

</details>


## 3. Launch the skims

"Skims" are set of ntuples that filter and reduced the nanoAOD inputs. They are produced with the ```skim_ntuple.exe``` code.<br/>
More info on the structure of this code is reported [here](https://github.com/UF-HH/sixB/wiki/sixB-analysis-description) .

Skims for MC can process several hundreds to a few thousands of nanoAOD events per second (depending on acceptance, signal/data/MC etc).
Skimming 100k signal events takes ~3 mins.<br/>
Skims can be submitted to HTcondor to parallelise them using ``scripts/submitSkimOnBatch.py``. More info on the submission to HTcondor can be found [here](https://github.com/UF-HH/sixB/wiki/Submitting-skims-on-the-LPC-HTCondor-cluster)

A set of skims of different samples with the same code is organised around a "tag", used to store output files under the same repository. It is practical to submit skims within a script such as ``scripts/submit_all_ttbar.sh`` 

<details>
<summary>View code example</summary>

This is the content of the script ``scripts/submit_all_ttbar.sh`` . It defined the name of the tag for the submission and the output directory to store the files. The call to ``scripts/submitSkimOnBatch.py`` takes care of creating the submission script, tarring the analysis repo if needed, and synchronising everything with EOS. All the flags passed to the script are forwarded to the execution of ``skim_ntuple.exe`` with some exceptions that will raise an error if used.

<details>
<summary>Submission script example</summary>

```bash
TAG="ttbar_2018_1Mag2021_2b"
ODIR="/store/group/lpchbb/lcadamur/sixb_ntuples/"

echo "... tag       : ", $TAG
echo "... saving to : ", $ODIR

python scripts/submitSkimOnBatch.py --tag $TAG --outputDir $ODIR --cfg config/skim_ntuple_2018_ttbar.cfg --njobs 100 --input input/Run2_UL/2018/TTJets.txt         
python scripts/submitSkimOnBatch.py --tag $TAG --outputDir $ODIR --cfg config/skim_ntuple_2018_ttbar.cfg --njobs 100 --input input/Run2_UL/2018/SingleMuon_Run2.txt --is-data
```

</details>

To launch the skims on HTCondor, go in the sixBanalysis folder and do :

```
voms-proxy-init -voms cms
source scripts/submit_all_ttbar.sh
```

</details>

## 4. Check and list skims output

You can monitor the advancement of the skims with ``scripts/getTaskStatus.py``. It gives an aggregated version of the skims for a specific tag, the list of failures to inspect, and options to resubmit. More info on this script are available [here](https://github.com/UF-HH/sixB/wiki/Submitting-skims-on-the-LPC-HTCondor-cluster)

<details>
<summary>View code example</summary>

```python scripts/getTaskStatus.py --tag ttbar_2018_10Jan2022```

Print a message like this one, showing all skims were successful:

<details>
<summary>Script output</summary>

```
[INFO] running on tag: ttbar_2018_10Jan2022
...... tag contains 2 folders

==================================
==== TTJets
==== skim_jobs/ttbar_2018_10Jan2022/TTJets
-- N. jobs prepared  : 100
-- N. jobs submitted : 100 (100.0%)
-- N. jobs running   : 0 (0.0%)
-- N. jobs finished  : 100 (100.0%)
   ** SUCCESS        : 100 (100.0%)
   ** Skim failed    : 0 (0.0%)
   ** Copy failed    : 0 (0.0%)

==================================
==== SingleMuon_Run2
==== skim_jobs/ttbar_2018_10Jan2022/SingleMuon_Run2
-- N. jobs prepared  : 100
-- N. jobs submitted : 100 (100.0%)
-- N. jobs running   : 0 (0.0%)
-- N. jobs finished  : 100 (100.0%)
   ** SUCCESS        : 100 (100.0%)
   ** Skim failed    : 0 (0.0%)
   ** Copy failed    : 0 (0.0%)

--- SUMMARY : there are 0 skims stll running or with some jobs failed

```

</details>

Check the list of options (``python scripts/getTaskStatus.py --help``) for useful debug option. ``--long`` gives extended information.

</details>

Data should succeed at 100% to use the total luminosity, while for MC a small portion of failures can be accepted for a loss of statistics. Failed MC jobs do no affect the correct normalisation of the downstream code.

Once skims succeeded, ``scripts/getTaskStatus.py`` can be used to generate filelist of successful jobs.

<details>
<summary>View code example</summary>

```python scripts/getTaskStatus.py --tag ttbar_2018_10Jan2022 --makeflist --flistdest skim_filelists/ttbar_2018_10Jan2022/```

This builds a filelist for every element submitted with the tag ``ttbar_2018_10Jan2022``, and stores it in the folder ``skim_filelists/ttbar_2018_10Jan2022/``. The filelist name is automatically built from the dataset skim name.

</details>


## 5. Make histograms

Skimmed samples can be aggregated in histograms using ``plotter/histogrammer.py``. The execution is steered by a python config file such as ``plotter/config/test_cfg.py`` . These scripts use ROOT's RDataFrame to efficiently make histograms, and handle the automatic normalisation of MC sample.

More information about the configuration can be found [here](https://github.com/UF-HH/sixB/wiki/Creating-histograms)

**NOTE:** since the ROOT version linked in CMSSW_10_2_18 does not contain the latest version of the RDataFrame, you need to source it **from a fresh shell** from LCG doing ``. /cvmfs/sft.cern.ch/lcg/views/LCG_100/x86_64-centos7-gcc8-opt/setup.sh``

<details>
<summary>View code example</summary>

```python histogrammer.py --cfg config/test_cfg.py --out prova_ttbar_fullstat.root```

This creates a ``prova_ttbar_fullstat.root`` file containing the histograms requested, normalised to the expected yield (MC), or containing the observed events (data). An example script to plot them in a stack plot is ``plotter/make_stack_plot.py`` 

```python make_stack_plot.py --file prova_ttbar_fullstat.root --var bjet1_pt --sel tight```


</details>


## 6. Prepare datacards

ROOT histograms are the input to the template analysis. Datacards can be build for HiggsCombine with the central tools or the same datacard building scripts as the HH->bbbb analysis.