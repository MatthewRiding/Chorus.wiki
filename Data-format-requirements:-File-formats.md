Chorus requires multiple pieces of information regarding a 1D, periodic full matrix dataset in order to display and process it.

The largest single data file Chorus requires is a file containing a full matrix of displacement measurements (the output of the ultrasound sensors used during the full matrix capture).  As illustrated in the [Array Requirements page](https://github.com/MatthewRiding/Chorus/wiki/Data-format-requirements:-Array-requirements) of this wiki, the displacements measured during full matrix capture using a 1D, periodic array can be organised into a 3D data array (the full matrix), where values of displacement are stored in a 3D data volume with dimensions of generation index $g$, detection index $d$, and time index $t$.

Both $g$ and $d$ range in value from $0$ $(n-1)$ where $n$ is the number of elements in the 1D periodic array. 

$t$ varies from $0$ to $(m-1)$ where $m$ is the number of displacement samples acquired per A-scan.

The number of individual displacement measurements forming a full matrix is therefore equal to $n^2m$.  For a 64-element array, capturing 1000 displacement measurements per A-scan, the full matrix would contain 4,096,000 values of displacement!

Full matrices of displacement measurements may be imported into Chorus from files following one of five different formats.  The purpose of this wiki article is to describe these five compatible file formats.  The five formats are:
1. .npy file containing a 3D numpy array in numpy[d,g,t] format (recommended).
2. .npy file containing a 2D numpy array in numpy[dn+g,t] format.
3. .txt file containing rows of whitespace-separated values, where A-scans form rows.  When loaded with default numpy.loadtxt(), an ndarray in numpy[dn+g,t] format is returned.
4. .mat file 3D
5. .mat file 2D

<p align="center" width="100%">
<img src="https://github.com/user-attachments/assets/3d76055e-a7ff-4293-bf97-9a6feb326b37" width="691" height="925" />
</p>
