# Writer Verification with Handcrafted Features

This repository contains the code and report for a Computational Vision project on offline writer verification using IAM handwriting line images.

The task is formulated as binary pair classification: given two handwriting line images, decide whether they were written by the same writer or by different writers.

## Project summary

The pipeline includes:

1. preprocessing of IAM line images;
2. handcrafted feature extraction;
3. writer-independent pair generation;
4. threshold-based verification using cosine similarity;
5. SVM verification using absolute pairwise feature differences;
6. scale-up from 10 writers to 30 writers;
7. feature fusion of selected descriptors.

The extracted descriptors are:

* global projection features;
* connected-component statistics;
* full HOG;
* LBP;
* compact HOG.

## Repository structure

```
notebooks/
  01_preprocessing.ipynb
  02_feature_extraction.ipynb
  03_pair_classification.ipynb
  04_scale_up_experiment.ipynb
  05_feature_fusion.ipynb

data/
  features/
  features_30w5l/
  pairs/
  pairs_30w5l/

ComputationalVisionFinalProject.pdf
```

## Data

The IAM handwriting images are not redistributed in this repository.

To reproduce the experiments, download the IAM dataset separately and place it locally as:

```
data/raw/iam/
  ascii/forms.txt
  lines/
```

The generated feature tables and pair files used in the experiments are included when available.

## Notebooks

Run the notebooks in order:

1. `01_preprocessing.ipynb`
2. `02_feature_extraction.ipynb`
3. `03_pair_classification.ipynb`
4. `04_scale_up_experiment.ipynb`
5. `05_feature_fusion.ipynb`

## Requirements

The project uses Python with:

* NumPy
* pandas
* matplotlib
* OpenCV
* scikit-image
* scikit-learn
* Jupyter
* Pillow

Install the required packages with:

```
pip install -r requirements.txt
```
