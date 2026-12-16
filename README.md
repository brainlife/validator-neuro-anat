<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/brand/brainlife-mark-on-dark.svg">
    <img src=".github/brand/brainlife-mark-on-light.svg" alt="brainlife.io" width="140">
  </picture>
</p>

<h1 align="center">validator-neuro-anat</h1>

<p align="center">
  Checks <code>neuro/anat/t1w</code>, <code>neuro/anat/t2w</code>, <code>neuro/anat/flair</code> datasets before brainlife.io archives them.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-maintained-blue.svg" alt="Status: maintained">
  <a href="https://brainlife.io"><img src="https://img.shields.io/badge/brainlife.io-site-3b9fd0.svg" alt="brainlife.io"></a>
  <a href="https://brainlife.io/docs"><img src="https://img.shields.io/badge/Docs-brainlife.io%2Fdocs-005981.svg" alt="Documentation"></a>
  <a href="https://doi.org/10.1038/s41592-024-02237-2"><img src="https://img.shields.io/badge/DOI-10.1038%2Fs41592--024--02237--2-e57536.svg" alt="Nature Methods paper"></a>
</p>

## 🧠 At a glance

| | |
|---|---|
| 🗂️ **Datatype** | `neuro/anat/t1w` · `neuro/anat/t2w` · `neuro/anat/flair` |
| 🐳 **Container** | brainlife/dipy:1.1.1 |
| 📜 **Script** | [`run.py`](run.py) |
| 🕰️ **Last change** | 2021-05-19 |

## ✅ What it checks

- The image is a gzipped NIfTI that nibabel can read
- The image is 3D
- Warns if the transformation matrix is not the identity

## 🖼️ QC images

After an App job (not after an upload), the validator also runs
[brainlife/qc-render](https://github.com/brainlife/qc-render), which writes quality-control images to
`secondary/qc/` with an index, `qc.json`:

- `slices.png`: three axial and three coronal cuts, placed so that no image shows a face
- `template.png`: the template's brain outline over the output, when the App names a template (for example ACPC
  alignment to MNI152)
- `input.png`: the output's region outlined on the App's input, when both share a grid (for example brain extraction)

Comparisons read the App's own inputs and settings where they already are; nothing is copied. A QC problem is
reported as a warning and never fails validation.

## ⚙️ How brainlife.io runs it

Each brainlife datatype names a validator. When a dataset of that datatype is uploaded (or written by an App), brainlife.io runs this repository like an App: `main` reads `config.json` (one key per file of the datatype), runs `run.py`, writes `product.json` with `errors` and `warnings` (and sometimes tags, datatype tags or summary plots) and links the normalized files into `output/`. Errors fail the validation; warnings are shown with the dataset.

## 💻 Run it locally

```bash
git clone https://github.com/brainlife/validator-neuro-anat && cd validator-neuro-anat
cp config.json.sample config.json        # point each key at your files
./main
cat product.json
```

Needs Singularity/Apptainer.

## 👥 Credits

Authors: Soichi Hayashi; Franco Pestilli (project director).

## 🔗 Related

[warehouse-next](https://github.com/brainlife/warehouse-next) (datatypes and validation) · [abcd-spec](https://github.com/brainlife/abcd-spec) (how Apps and validators run) · [all validators](https://github.com/brainlife?q=validator-&type=all)

## 📚 Citing

If you use brainlife.io in your work, please cite:

> Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)

## 🤝 Contributing

Issues and pull requests are welcome in this repository. For help using brainlife.io, see the [documentation](https://brainlife.io/docs).

## ⚖️ License

This repository does not include a license file yet.

<p align="center"><sub>brainlife.io · Brain data across scales. One place to analyze, share and publish it. · The University of Texas at Austin</sub></p>
