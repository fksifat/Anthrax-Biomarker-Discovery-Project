# Anthrax Biomarker Discovery Project

## Overview

This project focuses on identifying potential biomarkers for anthrax infection through differential gene expression (DEG) analysis using gene expression data from multiple GEO datasets. The analysis combines data harmonization techniques (ComBat), statistical testing (t-tests and limma), and machine learning for biomarker discovery and validation.

## Project Structure

```
anthrax_biomarker_2/
├── data/
│   ├── processed/          # Processed and harmonized datasets
│   │   ├── combat_data_combat.csv
│   │   ├── final_biomarkers.txt
│   │   ├── GSE12131_gene_expression.csv
│   │   ├── GSE14390_gene_expression.csv
│   │   └── merged_expr_scaled_common_genes.csv
│   └── raw/                # Raw data files
├── image/                  # Generated plots and visualizations
├── models/                 # Trained machine learning models
│   └── best_model.joblib
├── notebooks/              # Jupyter notebooks for analysis
│   ├── 01_EDA_GSE14390.ipynb
│   ├── 02_EDA_GSE12131.ipynb
│   ├── 03_Harmonization.ipynb
│   ├── 03_Multi-dataset_Harmonization.ipynb
│   ├── 04_DEG_analysis.ipynb
│   ├── 05_Feature_selection.ipynb
│   ├── 06_Model_training.ipynb
│   └── 07_External_validation.ipynb
└── README.md
```

## Datasets

The project uses gene expression data from two GEO datasets:
- **GSE14390**: Discovery dataset with control and infected samples
- **GSE12131**: Validation dataset

Data is processed and harmonized using ComBat to remove batch effects between datasets.

## Requirements

### Python Environment
- Python 3.8+
- Required packages:
  - pandas
  - numpy
  - matplotlib
  - seaborn
  - scipy
  - statsmodels
  - scikit-learn
  - GEOparse
  - rpy2

### R Environment
- R 4.0+
- Required packages:
  - limma
  - sva (for ComBat)

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd anthrax_biomarker_2
```

2. Create a conda environment:
```bash
conda create -n anthrax-biomarker python=3.9
conda activate anthrax-biomarker
```

3. Install Python dependencies:
```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels scikit-learn GEOparse rpy2
```

4. Install R and required packages:
```bash
# Install R if not already installed
conda install r-base

# Install R packages
R -e "install.packages(c('limma', 'sva'))"
```

## Analysis Pipeline

### 1. Exploratory Data Analysis (EDA)
- **01_EDA_GSE14390.ipynb**: Initial exploration of GSE14390 dataset
- **02_EDA_GSE12131.ipynb**: Initial exploration of GSE12131 dataset

### 2. Data Harmonization
- **03_Harmonization.ipynb**: Batch effect correction using ComBat
- **03_Multi-dataset_Harmonization.ipynb**: Advanced harmonization techniques

### 3. Differential Gene Expression Analysis
- **04_DEG_analysis.ipynb**: DEG analysis using both t-tests and limma
  - Volcano plots
  - Heatmaps of top differentially expressed genes

### 4. Feature Selection and Modeling
- **05_Feature_selection.ipynb**: Selection of candidate biomarkers
- **06_Model_training.ipynb**: Machine learning model training

### 5. Validation
- **07_External_validation.ipynb**: Validation on external datasets

## Key Results

- Identified significant differentially expressed genes between control and infected samples
- Developed machine learning models for biomarker classification
- Validated findings across multiple datasets

## Usage

1. Start Jupyter notebook:
```bash
jupyter notebook
```

2. Run notebooks in numerical order (01 through 07)

3. Processed data and results are saved in the `data/processed/` and `models/` directories

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contact

For questions or collaborations, please contact the project maintainer.