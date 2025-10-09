## TL;DR summary

Chorus can import a full matrix of displacement data from five different displacement data file formats:

($d$= detection index ($0$ to $n-1$), $g$=generation index ($0$ to $n-1$), $t$=time index ($0$ to $m-1$), $n$=number of elements in array, $m$=number of temporal samples per A-scan)

1. **.npy 3D:** [`.npy`](https://numpy.org/doc/stable/reference/generated/numpy.lib.format.html#npy-format) file containing a 3D NumPy [`ndarray`](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html) in NumPy[d, g, t] format. $\color{lime}{\textsf{(Recommended)}}$

2. **.npy 2D:** [`.npy`](https://numpy.org/doc/stable/reference/generated/numpy.lib.format.html#npy-format) file containing a 2D NumPy [`ndarray`](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html) in NumPy[dn+g, t] format.

3. **.txt 2D:** `.txt` file containing rows of whitespace-separated values, where A-scans form rows.  When loaded with [`numpy.loadtxt`](https://numpy.org/doc/stable/reference/generated/numpy.loadtxt.html) using default parameters, a 2D [`ndarray`](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html) in NumPy[dn+g, t] format is returned.

4. **.mat 3D:** Version 7.2 or lower [`.mat`](https://uk.mathworks.com/help/matlab/import_export/mat-file-versions.html) file containing a single 3D MATLAB array in MATLAB(t+1, g+1, d+1) format.

5. **.mat 2D:** Version 7.2 or lower [`.mat`](https://uk.mathworks.com/help/matlab/import_export/mat-file-versions.html) file containing a single 2D MATLAB array in MATLAB(t+1, dn+g+1) format.

Inside the file, the displacement values should ideally be in units of nanometres (nm).  However, Chorus offers the option to multiply all values in the file by a conversion factor at import in order to convert to nanometres.

After the user supplies a path to their chosen file, the format is automatically detected out of the list of five formats above based on the file extension (`.npy`, `.txt` or `.mat`) and, for `.npy` and `.mat` files, the number of dimensions of the array stored inside (3D or 2D).

To import a new full matrix, select **File** > **Open full matrix...**.

In the dialog that opens, enter the path to your displacement data file, and the other required information.


## Introduction

Chorus requires multiple pieces of information regarding a 1D, periodic full matrix dataset in order to display and process it.

Many of these peices of information (such as the time basis of the A-scans, the material properties of the sample etc.) can be input manually by the user.  The largest single set of data Chorus requires is a file containing a full matrix of displacement measurements (the output of the ultrasound sensors used during the full matrix capture).

As illustrated in the [Array Requirements page](https://github.com/MatthewRiding/Chorus/wiki/Data-format-requirements:-Array-requirements) of this wiki, the displacements measured during full matrix capture using a 1D, periodic array can be organised into a 3D data array (the full matrix), where values of displacement are stored in a 3D data volume with dimensions of generation index $g$, detection index $d$, and time index $t$.

Following a Python-ready [zero-indexed](https://numpy.org/doc/stable/user/absolute_beginners.html#array-fundamentals) system:

* Both $g$ and $d$ range in value from $0$ to $(n-1)$ where $n$ is the number of elements in the 1D periodic array. 

* $t$ varies from $0$ to $(m-1)$ where $m$ is the number of displacement samples acquired per A-scan.

The number of individual displacement measurements forming a full matrix is therefore equal to $n^2m$.  For a 64-element array, capturing 1000 displacement measurements per A-scan, the full matrix would contain 4,096,000 values of displacement!

Full matrices of displacement measurements may be imported into Chorus from files following one of five different formats.  The purpose of this wiki article is to describe these five compatible file formats.  The five formats are:

1. **.npy 3D:** [`.npy`](https://numpy.org/doc/stable/reference/generated/numpy.lib.format.html#npy-format) file containing a 3D NumPy [`ndarray`](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html) in NumPy[d, g, t] format. $\color{lime}{\textsf{(Recommended)}}$

2. **.npy 2D:** [`.npy`](https://numpy.org/doc/stable/reference/generated/numpy.lib.format.html#npy-format) file containing a 2D NumPy [`ndarray`](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html) in NumPy[dn+g, t] format.

3. **.txt 2D:** `.txt` file containing rows of whitespace-separated values, where A-scans form rows.  When loaded with [`numpy.loadtxt`](https://numpy.org/doc/stable/reference/generated/numpy.loadtxt.html) using default parameters, a 2D [`ndarray`](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html) in NumPy[dn+g, t] format is returned.

4. **.mat 3D:** Version 7.2 or lower [`.mat`](https://uk.mathworks.com/help/matlab/import_export/mat-file-versions.html) file containing a single 3D MATLAB array in MATLAB(t+1, g+1, d+1) format.

5. **.mat 2D:** Version 7.2 or lower [`.mat`](https://uk.mathworks.com/help/matlab/import_export/mat-file-versions.html) file containing a single 2D MATLAB array in MATLAB(t+1, dn+g+1) format.

The following figure summarises these five compatible displacement data file formats and illustrates that, no matter the external file format, all imported displacement data will be converted to the internal format used within Chorus: a 3D NumPy `ndarray` in NumPy[d,g,t] format.

<p align="center" width="100%">
<img src="https://github.com/user-attachments/assets/be97ed32-9897-4a86-9bbe-592926ce41d8" width="695" height="928" />
</p>

## Internal format

The format used inside the Python code of Chorus to store the full matrix of displacement values (U) is illustrated in the figure above.  The displacement values are stored in a 3D NumPy `ndarray`, which may be indexed by NumPy[d,g,t].

When U is an `ndarray` in NumPy[d,g,t] format:
* Individual A-scans form **rows**.  An A-scan can be accessed as `U[d, g, :]` or simply `U[d, g]`.
* An iso-detection plane can be accessed as `U[d, :, :]` or simply `U[d]`.
* An iso-generation plane can be accessed as `U[:, g, :]` or simply `U[:, g]`.
* An iso-time plane can be accessed as `U[:, :, t]`.

The author considered this format to be the most logical and performant arrangement of the measurement as a NumPy `ndarray` (which is a widely used and well documented python class).  Documentation for the NumPy `ndarray` class can be found [here](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray).  The notation for indexing on NumPy ndarrays is documented [here](https://numpy.org/doc/stable/user/basics.indexing.html).

The smallest logical sub-group of displacement values within the full matrix is a single A-scan.  This is the series of displacement measurements recorded over time for a fixed combination of generation and detection element.  Chorus performs a variety of processing operations on individual A-scans (such as de-trending, frequency-domain filtering & 1D interpolation).  These can be performed most rapidly if the displacement values for a single A-scan are stored [contiguously](https://numpy.org/doc/stable/glossary.html#term-contiguous) in memory.  Since NumPy stores array data in [row-major](https://en.wikipedia.org/wiki/Row-_and_column-major_order) (C-contiguous) order by default, it is performant to store A-scans as the rows of a NumPy `ndarray`.  With A-scans stored as rows in an `ndarray`, they can be accessed without striding.  Many functions that operate on ndarrays (in NumPy and other Python libraries) operate along the last axis (rows) by default for this reason.

## .npy formats

The `.npy` file format is a simple format for saving a single NumPy `ndarray`.  Documentation for this file format can be found [here](https://numpy.org/doc/stable/reference/generated/numpy.lib.format.html#npy-format).

`.npy` files can be produced using the [`numpy.save`](https://numpy.org/doc/stable/reference/generated/numpy.save.html) function on an `ndarray` created in a Python session.

Chorus can import a full matrix of displacement data from `.npy` files containing an `ndarray` in one of two array formats:

1. **3D:** The `ndarray` is 3-dimensional, and indexable by numpy[d,g,t].  This is identical to the internal representation of the full matrix within Chorus, and is hence the $\color{lime}{\textsf{recommended}}$ file format.

2. **2D:** The `ndarray` is 2-dimensional, and indexable by numpy[dn+g,t].  With A-scans stored as rows in the 2D array, rows $0$ to $n-1$ contain the set of A-scans with detection index $d=0$, and increasing generation index $g$.  The detection index $d$ increments to $d=1$ at row $n$, which contains A-scan $d=1$, $g=0$.

Chorus automatically detects if the `ndarray` is 3D or 2D.  If 2D, Chorus automatically re-shapes the array to obtain its internal 3D numpy[d,g,t] format.

Internally, Chorus uses the [`numpy.load`](https://numpy.org/doc/stable/reference/generated/numpy.load.html) function to import data from `.npy` files.  See the function [`load_full_matrix_from_npy_file`](https://github.com/MatthewRiding/Chorus/blob/master/functions/modloadfullmatrixfromnpyfile.py) in the Chorus codebase.

## .txt format

Chorus can import a full matrix of displacement data from a `.txt` file with the following format:

* Displacement values are separated by whitespace (default setting of [`numpy.savetxt`](https://numpy.org/doc/stable/reference/generated/numpy.savetxt.html)).
* Rows are separated by newline characters `'\n'` (default setting of [`numpy.savetxt`](https://numpy.org/doc/stable/reference/generated/numpy.savetxt.html)).
* Displacement data from one A-scan forms one row, with time index $t$ increasing from left to right.
* Rows $0$ to $n-1$ contain the set of A-scans for detection index $d=0$, with generation index $g$ increasing by 1 every row.
* Row $n$ contains the A-scan for $d=1$, $g=0$.
* Detection index increases by 1 every $n$ rows.
* The total number of rows is $n^2$.

A `.txt` file of this format can be produced using the [`numpy.savetxt`](https://numpy.org/doc/stable/reference/generated/numpy.savetxt.html) function, passing a 2D `ndarray` in numpy[dn+g,t] format and using default parameters otherwise.

Internally, Chorus uses the [`numpy.loadtxt`](https://numpy.org/doc/stable/reference/generated/numpy.loadtxt.html) with default parameters to load displacement measurements from `.txt` files with the above format.  See the function [load_full_matrix_from_txt_file](https://github.com/MatthewRiding/Chorus/blob/master/functions/modloadfullmatrixfromtxtfile.py) in the Chorus codebase.

## .mat formats

Chorus can import a full matrix of displacement measurements from a MATLAB [`.mat`](https://uk.mathworks.com/help/matlab/import_export/mat-file-versions.html) file with the following characteristics:

* The `.mat` file must contain only one variable (the array of displacement values).
* The `.mat` file must be of version 7.2 or earlier.

The variable stored inside the `.mat` file can have any name.  The version requirement is set by the [`scipy.io.loadmat`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.io.loadmat.html) function which Chorus uses internally to load data from binary HDF-based `.mat` files.  Current versions of MATLAB will save `.mat` files in version 7.3 by default.  This is not compatible with the `scipy.io.loadmat` function, and hence not compatible with Chorus.

`.mat` files of version 7 (which is compatible with `scipy.io.loadmat`) can be saved easily from a MATLAB workspace using the MATLAB function [`save`](https://uk.mathworks.com/help/matlab/ref/save.html), specifying the `'version'` parameter as `'-v7'`.

Chorus further requries that the MATLAB array stored within the `.mat` file obeys one of the following two formats:

* **3D:** The MATLAB array is 3-dimensional, and indexable in MATLAB via MATALB(t+1, g+1, d+1).
* **2D:** The MATLAB array is 2-dimensional, and indexable in MATLAB via MATLAB(t+1, dn+g+1).

Remember that MATLAB uses 1-based indexing, which differs from the 0-indexing used in Python and NumPy.

In both the 3D and 2D array formats specified above, the displacement values for one A-scan form a column of the MATLAB array (and are hence contiguous in memory, as MATLAB arrays are [Fortran-contiguous](https://uk.mathworks.com/help/matlab/matlab_external/matlab-data.html#f22019)).

`scipy.io.loadmat` builds a NumPy `ndarray` using the data contained within the .mat file.  Chorus automatically detects if the `ndarray` returned by `scipy.io.loadmat` is 3D or 2D, and applies appropriate transpositions and/or reshaping to convert to the internal numpy[d,g,t] format.

See the function [load_full_matrix_from_mat_file](https://github.com/MatthewRiding/Chorus/blob/master/functions/modloadfullmatrixfrommatfile.py) in the Chorus codebase.

## Units

Internally, Chorus expects displacement values to be expressed in units of nanometres (nm).  Therefore, external files would ideally store displacement values in nm to match.  However, converting between units is typically a trivial operation of multiplying by a scalar conversion factor (e.g. to convert m to nm, multiply by $10^9$).  Chorus offers the option to input a conversion factor into the [DialogImportFMCLP](https://github.com/MatthewRiding/Chorus/blob/master/qtdesigner/dialogs/moddialogfileimportparamsfmclp.py) dialog window, by which all values in the data array will be multiplied during the import.  Hence, external files can store displacement measurements in any unit that can be converted to nm through multiplication by a scalar.

Chorus was originally designed to handle displacement measurements from a laser interferometer, which output voltage values (in V) that could be converted to units of nm according to the scale factor $10$ nm $\textrm{V}^{-1}$.  Chorus can import files containing voltage values in the above formats, as long as the user requests multiplication by a conversion factor of 10.