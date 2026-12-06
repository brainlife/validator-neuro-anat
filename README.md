# neuro/anat datatype validator

Brainlife uses this code to validate and normalize input datasets uploaded by users to make sure that the content and format of the data matches the Brainlife datatype.

Currently this App performs following checks

* make sure mrinfo runs successfully on specified t1 file
* make sure t1 is 3d
* raise warning if t1 transformation matrix isn't unit matrix (identity matrix)

## QC images

After an App job (not after an upload), the validator also runs
[brainlife/qc-render](https://github.com/brainlife/qc-render), which writes quality-control images to
`secondary/qc/` with an index, `qc.json`:

* `slices.png`: three axial and three coronal cuts, placed so that no image shows a face
* `template.png`: the template's brain outline over the output, when the App names a template (for example ACPC
  alignment to MNI152)
* `input.png`: the output's region outlined on the App's input, when both share a grid (for example brain extraction)

Comparisons read the App's own inputs and settings where they already are; nothing is copied. A QC problem is
reported as a warning and never fails validation.

This service is not meant to be executed outside Brainlife.

In the future, this repo might be incooporated into to [brain-life/datatypes repo](https://github.com/brain-life/datatypes)

### Authors
- Soichi Hayashi (hayashis@iu.edu)

### Project directors
- Franco Pestilli (franpest@indiana.edu)

### Funding 
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-1636893](https://img.shields.io/badge/NSF_BCS-1636893-blue.svg)](https://nsf.gov/awardsearch/showAward?AWD_ID=1636893)
