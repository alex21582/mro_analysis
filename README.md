# Analysis of Aviation Maintenance Text Reports using NLP

## About This Project

This repository contains the source code for the research paper titled:
**"COMPREHENSIVE ANALYSIS OF AVIATION MAINTENANCE TEXT REPORTS USING NATURAL LANGUAGE PROCESSING METHODS"**

The project demonstrates a comprehensive methodology for analyzing unstructured text data from aviation maintenance logs. The implemented method consists of three main stages:
1.  **Specialized Text Preprocessing:** A pipeline for cleaning and normalizing aviation-specific texts, including an algorithm for abbreviation detection and expansion.
2.  **Automated Defect Classification:** Implementation and comparison of various machine learning models (TF-IDF, Word2Vec, BERT) to automatically classify defect descriptions into their respective ATA Chapter-Section categories.
3.  **In-depth Topic Analysis:** Application of Latent Dirichlet Allocation (LDA) to identify and interpret latent sub-groups of failures within a specific defect category.

The code is provided to ensure the reproducibility of the results presented in the paper and to serve as a framework for similar analyses.

---

## ⚠️ Important Note on Data Availability

Due to a non-disclosure agreement (NDA) with the data provider, the raw dataset used in this study **cannot be shared publicly**.

However, the code in this repository is structured to be **data-agnostic**. You can adapt the notebooks to run on your own dataset by following the data format specifications outlined below. The primary purpose of this repository is to provide a transparent and reproducible implementation of the proposed methodology.

### Data Format Specification

To use your own data with the provided notebooks, please ensure your dataset is a XLSX (CSV) file containing at least the following columns:

*   `Defect`: A string column containing the raw, unstructured text description of the defect.
*   `Part`: A string column containing the target label for classification, formatted as `XX-YY` (e.g., `25-21`).
*   *(Optional)*: `Date Reported`, `A/C Reg`, `Action`, `Chapter`, `Section`. These columns are used for exploratory data analysis but are not strictly required for the core classification and topic modeling pipelines.

---

## Repository Structure

*   **notebooks**: Contains Jupyter notebooks implementing the key stages of the research.
    *   `0_abbr_search.ipynb`: Notebook with a code for searching abbreviations in test defect descriptions.
    *   `1_data_set.ipynb`: Notebook for initial data loading, analysis, and visualization (Figures 1, 2 in the paper).
    *   `2_preprocessing.ipynb`: Implementation of the text preprocessing pipeline, including the abbreviation detection algorithm (Figure 3, Table 2).
    *   `3_classification.ipynb`: Code for training and evaluating all four classification models (TF-IDF & LogReg, CountVectorizer & LinearSVC). Contains the logic for cross-validation and metric calculation (Table 3, 4,  Figure 4).
    *   `4_lda.ipynb`: Implementation of the LDA topic modeling for a selected category, including coherence analysis and visualization (Figures 5, 6).
*   **src**: *(Optional)* Contains helper Python scripts or utility functions used in the notebooks.
*   `environment.yml`: A list of all Python dependencies required to run the code.
*   `abbreviations.pkl`: Dictionary with abbreviations.
*   `README.md`: This file.

---
    
## Getting Started

### Prerequisites

*   [Anaconda](https://www.anaconda.com/products/distribution) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html) installed.
*   Python 3.10 or higher (the environment file specifies a compatible version).
*   Jupyter Notebook or JupyterLab.

### Installation

This project uses `conda` to manage dependencies for better reproducibility.

1.  Clone the repository to your local machine:
    ```bash
    git clone [URL]
    cd [repository-folder-name]
    ```

2.  Create the conda virtual environment using the provided `environment.yml` file. This will install all the necessary packages with the correct versions.
    ```bash
    conda env create -f environment.yml
    ```
    This command will create a new environment named `aviation-analysis-env` (or whatever name is specified in the `environment.yml` file).

3.  Activate the newly created environment:
    ```bash
    conda activate aviation-analysis-env
    ```


### Running the Notebooks

1.  **Activate your conda environment** if you haven't already:
    ```bash
    conda activate aviation-analysis-env
    ```

2.  **Start Jupyter:**
    ```bash
    jupyter notebook
    ```
    Or `jupyter lab` if you prefer.

3.  **Prepare your data:** Create a XLSX (CSV) file with your own maintenance data, ensuring it follows the format described in the "Data Format Specification" section.
4.  **Update file paths:** Open the Jupyter notebooks and update the file paths in the initial cells to point to your data file.
5.  **Execute the notebooks:** Run the cells in each notebook sequentially. It is recommended to follow the numerical order (`0_...`, `1_...`, etc.) as they build upon each other.

---

  

## Citation

If you use the code or methodology from this repository in your research, please consider citing our paper: