The output of the skims are flat ROOT TTrees.
The content of their branch can be plotted to histograms under user-defined selections with the tools described below.

# IMPORTANT NOTE

RDataFrame are available in recent ROOT releases and are not there in the default release from CMSSW.
Source a recent release from LCG with:

```
. /cvmfs/sft.cern.ch/lcg/views/LCG_100/x86_64-centos7-gcc8-opt/setup.sh
```

This code should not interfere with the CMSSW environment for this set of scripts, but better to run it in a fresh shell.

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
   * NOTE: computing these sums can be time-consuming but needs to be done only once. The class implements a cache mechanism that saves the computed norms in the ``plotter/norm_cache`` folder in pickle files:
      * the cache name is determined by a MD5 hash of the full path name to the filelist, so that it is uniquely associated to a specific filelist
      * this mechanism does not work if the NormSample is built from a python list of files (as it cannot determine the timestamp)
      * the cache is updated with new norms every time NormSample for this filelist is run
      * the value is read from the cache if it satisfies the following criteria:
         1. the cache exists
         2. the cache timestamp is more recent than the filelist timestamp (i.e. no updates on the filelist occurred)
         3. the cache contains the required norm. If not, only the missing norms are computed
         4. the NormSample weight has ``use_cache = True``

* ``Sample.py`` encapsulates the two above to provide high-level access. Usage:
   * build by passing ``name`` (sample name used for histograms), ``sampletype='data'|'mc'``, `filelist`` (txt) or ``files`` (python list), ``sampledesc`` for MC-only
   * ``sampledesc`` must contain (``required, [optional=default]``):
      - ``lumi`` and ``xs``
      - ``[lumi_units = pbinv]`` and ``[xs_units = pb]``
      - ``[scale = 1]`` arbitrary scale to be applied

# Config files

The classes above are steered with the script ``histogrammer.py --cfg [cfgname] --output [outputfile]``.

The config file is a regular python file that is imported as a module into the main script.
A python file, instead of more standard cfg files, is used to allow for manipulations of the selections and histograms choices.

The following variables must be defined in the config:

* ``samples`` : a list containing the samples to process (each entry must be an instance of the ``Sample`` class)
* ``declarations`` : list of C++ functions to be declared to the gInterpreter . Each entry must be a string. Empty list for nothing declared
* ``new_columns`` : a dictionary for new columns to be defined in each sample (key : column name [string], value : definition of the column [string])
* ``selections_defs`` : a dictionary that defines the selections (key : selection name [string], value : cut implemented [string])
* ``norm_weights`` : a list that defines which weights should be treated as normalisation ones. Each entry must be a string.
* ``histos`` : a list of histogram definitions. Each entry must be a dictionary with the fields needed to define histograms