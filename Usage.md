This library can be used in two ways: either directly as command line tool, or the prediction can be called from other python code.

## Command Line Tool
If you only want to predict the difficulty for a single MSA, you can query the predictor using the command line interface, for example like this:
```commandline
pythia --msa examples/example.phy --raxmlng /path/to/raxml-ng
```
The output will be something like `The predicted difficulty for MSA examples/example.phy is: 0.08.`, telling us that example.phy is an easy dataset. In fact, this dataset exhibits a single likelihood peak.  
*Note that Pythia can also handle FASTA input files, see section Input Data below.*

The following options are available:
```commandline
PyPythia version 1.0.1 released by The Exelixis Lab
Developed by: Julia Haag
Latest version: https://github.com/tschuelia/PyPythia
Questions/problems/suggestions? Please open an issue on GitHub.

usage: pythia [-h] -m MSA -r RAXMLNG [-p PREDICTOR] [-o OUTPUT] [-prec PRECISION] [-sT] [--removeDuplicates] [-v] [-b]
              [-q]

Parser for optional config file setting.

options:
  -h, --help            show this help message and exit
  -m MSA, --msa MSA     Multiple Sequence Alignment to predict the difficulty for. Must be in either phylip or fasta format.
  -r RAXMLNG, --raxmlng RAXMLNG
                        Path to the binary of RAxML-NG. For install instructions see https://github.com/amkozlov/raxml-ng.
  -t THREADS, --threads THREADS
                        Number of threads to use for parallel parsimony tree inference. If none is set, Pythia uses the parallelization scheme of RAxML-NG that
                        automatically detects the optimal number of threads for your machine.
  -p PREDICTOR, --predictor PREDICTOR
                        Filepath of the predictor to use. If not set, assume it is 'predictors/latest.pckl' in the project directory.
  -o OUTPUT, --output OUTPUT
                        Option to specify a filepath where the result will be written to. The file will contain a single line with only the difficulty.
  -prec PRECISION, --precision PRECISION
                        Set the number of decimals the difficulty should be rounded to. Recommended and default is 2.
  -sT, --storeTrees     If set, stores the parsimony trees as '{msa_name}.parsimony.trees' file.
  --removeDuplicates    Pythia refuses to predict the difficulty for MSAs containing duplicate sequences. If this option is set, PyPythia removes the duplicate
                        sequences, stores the reduced MSA as '{msa_name}.{phy/fasta}.pythia.reduced' and predicts the difficulty for the reduced alignment.
  -v, --verbose         If set, additionally prints the MSA features.
  -b, --benchmark       If set, time the runtime of the prediction.
  -q, --quiet           If set, Pythia does not print progress updates and only prints the predicted difficulty.
```


## From Code
You can also use the library as a regular python library by installing it in your current environment. 
Then you can query the prediction like this:

```python
from pypythia.predictor import DifficultyPredictor
from pypythia.prediction import get_all_features
from pypythia.raxmlng import RAxMLNG
from pypythia.msa import MSA

predictor = DifficultyPredictor(open("pypythia/predictors/latest.pckl", "rb"))
raxmlng = RAxMLNG("/path/to/raxml-ng")
msa = MSA("examples/example.phy")

msa_features = get_all_features(raxmlng, msa)
difficulty = predictor.predict(msa_features)
print(difficulty)
```
*Note that Pythia can also handle FASTA input files, see section Input Data below.*

#### Using Python multiprocessing
There are reported issues with multiprocessing in Python and LightGBM based predictors (see for example the [LightGBM FAQ](https://lightgbm.readthedocs.io/en/latest/FAQ.html#lightgbm-hangs-when-multithreading-openmp-and-using-forking-in-linux-at-the-same-time)). 
We added a type check in the `predictor.py` prediction code that sets the number of threads to 1 for the prediction (`num_threads=1`) if the predictor is a LightGBM predictor. 
This should not affect the previous Pythia versions using the scikit-learn predictors. Since the multithreading issues do not occur consistently, this issue is hard to debug. 
If you encounter any issues with Python multiprocessing and Pythia please open a GitHub issue.

## Usage Without Installation
As of version 1.0.1, PyPythia includes a script `prediction_no_install.py` in the root directory. This script contains the single function `predict_difficulty`. 
Provided a path to an MSA, a path to a trained difficulty predictor (e.g. `pypythia/predictors/latest.pckl`), and a path to an executable of RAxML-NG, this fucntion
returns the predicted difficulty without requiring an installation of PyPythia. Note that this script can only be called from PyPythia's root directory.

To use this script, open it using your favorite text editor / python IDE and add the following at the end:
```python
msa_file = "path/to/your/msa"  # the file path of your MSA, can be either relative or absolute
raxmlng_exe_path = "path/to/raxml-ng/bin/raxml-ng"  # path pointing to the RAxML-NG executable on your system
predictor_path = "pypythia/predictors/latest.pckl"
predict_difficulty(msa_file, predictor_path, raxmlng_exe_path)
```

# Input data
### Supported file types
The input for Pythia is an MSA file in either Phylip or FASTA format. 

### Supported  data types
Pythia supports DNA, AA, and morphological data.

Please note that by morphological data we refer to biological data. According to our analyses, the attributes of biological morphological data are similar to the attributes of DNA and AA data.
However, when analyzing language data (cognate, sound-class, and morphosyntactic data) we observed substantially distinct attributes and concluded that morphological language data is not 
comparable to DNA, AA, or biological morphological data. Thus, at the moment Pythia is not able to reliably predict the difficulty for language alignments.

### Taxon names
Make sure that the MSA only contains RAxML-NG compatible taxon names. 
In particular, taxon labels with spaces, tabs, newlines, commas, colons, semicolons and parenthesis are invalid.

### MSAs with duplicate sequences
As of version 1.0.0 Pythia refuses to predict the difficulty for MSAs containing multiple exactly identical sequences (duplicate sequences).
The reason for this is that duplicate sequences can have a substantial impact on the resulting topologies during the maximum parsimony tree inference 
and therefore on the topological distance measures. 

If you set the command line option `--removeDuplicates`, Pythia will create a reduced alignment with all duplicates removed and predict the difficulty for this reduced alignment.
For duplicate sequences, the first occurrence of the sequence is kept.
WARNING: The resulting predicted difficulty is only applicable to the reduced MSA! We recommend to only use the created reduced alignment for your subsequent analyses. 


# Predictors
To continuously and automatically improve the prediction accuracy of Pythia, we regularly extend the training data set and subsequently retrain the predictor. 
We extend the training data using the anonymized MSAs that we continuously obtain during our RAxML Grove database updates. 
Note that these MSAs are only available internally in RAxML Grove and are not publicly available.
As per default, PyPythia uses the lastest predictor `predictors/latest.pckl`. Older versions of the trained predictors are available in the `predictors` directory and can be passed to Pythia (see Usage instructions above). All predictors of versions >= 1.0.0 are trained using DNA, AA, and morphological MSAs. 
