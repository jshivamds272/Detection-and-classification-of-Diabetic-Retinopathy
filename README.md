# Diabetic Retinopathy Detection and Classification

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)](https://www.python.org/) [![Jupyter](https://img.shields.io/badge/Notebooks-Jupyter-orange?logo=jupyter&logoColor=white)](https://jupyter.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An image-classification project that explores diabetic retinopathy grading from retinal fundus photographs. The notebook documents an image preprocessing and feature-learning workflow using transfer-learning models and an autoencoder.

## Project contents

| File | Description |
| --- | --- |
| [`Detection_and_classification_of_Diabetic_retinopathy_ (1).ipynb`](Detection_and_classification_of_Diabetic_retinopathy_%20(1).ipynb) | End-to-end notebook for image preparation, feature extraction, and classification. |

## Dataset

The project references the [APTOS 2019 Blindness Detection competition dataset](https://www.kaggle.com/competitions/aptos2019-blindness-detection/data). The image dataset is not included in this repository. Follow Kaggle’s current competition rules and dataset terms to obtain and use it. If using the Kaggle API, configure credentials locally and never commit them.

## Getting started

1. Obtain the dataset from Kaggle and arrange it as expected by the notebook.
2. Open the notebook in JupyterLab or Jupyter Notebook.
3. Run the cells in order, installing the Python and deep-learning packages imported by the notebook as needed.

```bash
python -m venv .venv
# Activate the environment, then install Jupyter and notebook-specific packages.
python -m pip install jupyter
jupyter lab
```

## Important medical disclaimer

This repository is for educational and research use only. Its models are not clinically validated and must not be used to diagnose, screen, or guide treatment. Clinical use requires rigorous validation, appropriate regulatory review, and qualified medical oversight.

## License

Project code is available under the [MIT License](LICENSE). The dataset and any third-party model assets are governed by their own terms.
