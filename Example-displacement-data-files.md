One example displacement data file in each of the [five compatible formats](https://github.com/MatthewRiding/Chorus/wiki/Data-format-requirements:-Displacement-data-file-formats) is available in [this dedicated Dropbox folder](https://www.dropbox.com/scl/fo/bqf9bvajrskhc1wjylktu/AGfuBo2EGW_gTGvYjn2L7Lk?rlkey=x08hqwktb6k2pab08iejls286&st=hrtfi4gl&dl=0).

Inside, the dropbox folder should look like this:

<p align="center" width="100%">
<img src="https://github.com/user-attachments/assets/c6de249e-baa2-4923-9617-e7dcee0d6a3f" width="505" height="422" />
</p>

Each of the example files contains the same dataset, simply in different formats.

## About the example dataset

The example dataset is a full matrix captured from a 1D, periodic array with the following array parameters:
* Number of array elements $n$: $105$
* Number of displacement measurements per A-scan $m$: $1000$
* Array pitch (centre-to-centre spacing between elements): $0.25$ mm

The array was formed on the surface of the following sample:

<p align="center" width="100%">
<img width="497" height="429" src="https://github.com/user-attachments/assets/cbfd7f96-42a3-43be-8bbd-71e2e7b993e9" />
</p>

The sample was made of tungsten, for which the following elastic wave speeds may be taken:
* $c_\mathrm{L}=5182\mathrm{ms^{-1}}$
* $c_\mathrm{T}=2870\mathrm{ms^{-1}}$
* $c_\mathrm{LSAW}=5182\mathrm{ms^{-1}}$

The time basis for each A-scan begins at -1 $\mu$s, and ends at 18.98 $\mu$s.

The displacement measurements recorded inside each of the files are not in units of nanometres, but volts output from a laser interferometer.
These can be converted from V to nm by multiplying by a scalar conversion factor of 10 nm per volt (this can be performed in Chorus during the import).

The displacement measurements feature a non-zero DC offset, which should be removed by selecting the 'detrend' option in the Chorus import dialog.

## Creating TFM images from the example dataset

To create TFM images using this dataset, the elastic wave speeds for tungsten given above may be used.

An imaging grid with a width of 30mm in the $x$-axis and a height of 12mm in the $z$-axis captures most of the features of the sample.

### Example images:

<img width="702" height="282" alt="LL" src="https://github.com/user-attachments/assets/7e2e1475-be17-456f-b440-29a458ef9e80" />

<img width="702" height="282" alt="TL" src="https://github.com/user-attachments/assets/cc24f74d-8464-479c-9f36-70d1417c9c91" />

