Here is a quick summary of the steps to run the code from nanoAOD to a data/MC plot. <br/> <br/>
**We run here an example analysis to select ttbar events with 1mu + 1ele, 2 b-tagged jets**

## 1. Download and setup

Download, setup compile the code following the instructions [here](https://github.com/UF-HH/sixB/blob/master/analysis/sixBanalysis/README.md)

## 2. List input files

Find the needed nanoAOD datasets and list their files with DAS or ``dasgoclient``, or use ``input/makeFileList.sh``
<details>
<summary>Code example</summary>

<br/>With a valid GRID proxy (create with ``voms-proxy-init -voms cms``)
```
source input/makeFileList.sh /TTJets_TuneCP5_13TeV-amcatnloFXFX-pythia8/RunIISummer20UL18NanoAODv2-106X_upgrade2018_realistic_v15_L1v1-v1/NANOAODSIM input/Run2_UL/2018/TTJets.txt
```
will create the file list ``input/Run2_UL/2018/TTJets.txt``

</details>

## 3. Launch the skims

"Skims" are set of ntuples that filter and reduced the nanoAOD inputs. They are produced with the ```skim_ntuple.exe``` code.

## 4. Check and list skims output

## 5. Make histograms