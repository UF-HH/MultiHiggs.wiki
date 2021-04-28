The output of the skims are flat ROOT TTrees.
The content of their branch can be plotted to histograms under user-defined selections with the tools described below.

# IMPORTANT NOTE

RDataFrame are available in recent ROOT releases and are not there in the default release from CMSSW.
Source a recent release from LCG with:

```
. /cvmfs/sft.cern.ch/lcg/views/LCG_100/x86_64-centos7-gcc8-opt/setup.sh
```

This code should not interfere with the CMSSW environment, but better to run it in a fresh shell.

# Making histograms

The skim output is accessed and processed using ROOT's ``RDataFrame``, and the code is found in the ``plotter/`` folder.
Base code pieces are in ``plotter/modules/``:

* ``EventSample.py`` : the interface to the main skim TTree
   * Internally, the class does the following:
      * store all the histograms that have been booked when calling ``book_histo()``
      * determine the set of selections to be applied and produce filtered datasets (slices) for each of them
      * determine the set of weight expressions to be applied and produce new columns for each of them. New columns are called ``HISTOW_<idx>`` and retrievable as ``EventSample.weightdef`` (dictionary with unique tuple of weights to apply -> column name)
   * Functions are defined to:
      * open the dataset from a txt filelist (``build_dataframe_from_filelist``) or a python list of filenames (``build_dataframe``)
      * book new histograms. Every histogram must be described by a dictionary containing:
         - ``var`` : column to plot
         - ``binning``   : list of bin edges, or alternatively the ROOT style binning below
         - ``bins``      : list or tuple with ``nbins, xmin, max``
         - ``weightlist``: list of weights to be applied (empty list or None for no weights) 
         - ``sel``       : name of the selection to be applied
         - ``nametag``   : an additional name tag used to determine the final histogram name. NOTE: EventSample assigns a UUID to every new histogram. The name is set (and nametag used) by the higher level class ``Sample.py``
      * add user-defined columns to the dataframe (``add_column``). NOTE: you must use this before calling ``make_histos`` if you want to histogram these columns
      * fill all the booked histograms
      * NOTE: ``book_histo()`` only appends to the list of histograms to do, ``make_histos()`` does the sorting and RDataFrame booking, and ``fill_histos()`` triggers the actual event loop

* ``NormSample.py`` reads the NorwWeightTree and return the normalisation needed for computing acceptance (sum of all weights in the tree). Sums are computed for all the weights used in ``EventSample`` and loaded with ``load_weights()`` and their calculation triggered by ``build_norms()``. Results of the calculations are stored in ``NormSample.norms`` (dict. ``HISTOW_<idx>`` -> double)

* ``Sample.py`` encapsulates the two above to provide high-level access. Usage:
   * build by passing ``name`` (sample name used for histograms), ``sampletype='data'|'mc'``, `filelist`` (txt) or ``files`` (python list), ``sampledesc`` for MC-only
   * ``sampledesc`` must contain (``required, [optional=default]``):
      - ``lumi`` and ``xs``
      - ``[lumi_units = pbinv]`` and ``[xs_units = pb]``
      - ``[scale = 1]`` arbitrary scale to be applied