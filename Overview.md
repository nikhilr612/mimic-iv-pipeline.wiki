# MIMIC-IV Pipeline Overview

This report provides a comprehensive analysis of the MIMIC-IV multimodal data processing pipeline, including its architectural flow and detailed documentation of all files accessed during execution of the wizard-based interface in `mainPipeline.ipynb`.

## Pipeline Architecture

### System Flow Diagram

```mermaid
graph TD
    A[mainPipeline.ipynb] --> B[Setup & Imports]
    B --> C[Version Selection Widget]
    C --> D[Prediction Task Widget]
    D --> E[Cohort Configuration]
    
    E --> F{Data Source}
    F -->|ICU| G[ICU Data Processing]
    F -->|Non-ICU| H[Hospital Data Processing]
    F -->|Notes| I[Notes Processing]
    
    G --> J[day_intervals_cohort_v2.py]
    H --> K[day_intervals_cohort.py]
    I --> L[notes_preproc.py]
    
    J --> M[Feature Selection ICU]
    K --> N[Feature Selection Hospital]
    L --> O[NLP Processing]
    
    M --> P[feature_selection_icu.py]
    N --> Q[feature_selection_hosp.py]
    
    P --> R[Data Preprocessing]
    Q --> R
    O --> R
    
    R --> S[Time Series Generation]
    S --> T{Modeling Choice}
    
    T -->|Machine Learning| U[ml_models.py]
    T -->|Deep Learning| V[dl_train.py]
    T -->|BEHRT| W[behrt_train.py]
    
    U --> X[Evaluation]
    V --> X
    W --> X
    
    X --> Y[evaluation.py]
    X --> Z[fairness.py]
    X --> AA[callibrate_output.py]
    
    subgraph "Data Sources"
        BB[MIMIC-IV Core Tables]
        CC[MIMIC-IV ICU Tables]
        DD[MIMIC-IV Hospital Tables]
        EE[MIMIC-IV Notes]
        FF[External Mappings]
    end
    
    subgraph "Generated Data"
        GG[./data/cohort/]
        HH[./data/features/]
        II[./data/summary/]
        JJ[./data/dict/]
        KK[./data/csv/]
        LL[./data/output/]
    end
    
    subgraph "Utility Modules"
        MM[hosp_preprocess_util.py]
        NN[icu_preprocess_util.py]
        OO[labs_preprocess_util.py]
        PP[outlier_removal.py]
        QQ[uom_conversion.py]
    end
```

### Key Components

#### 1. **Interactive Wizard Interface** (`mainPipeline.ipynb`)
- Provides step-by-step guidance through data processing pipeline
- Uses ipywidgets for user configuration selection
- Supports multiple MIMIC-IV versions (1.0, 2.0, 3.1, Notes)
- Configurable prediction tasks: Mortality, Length of Stay, Readmission, Phenotype

#### 2. **Data Processing Modules**
- **Cohort Generation**: `day_intervals_cohort.py`, `day_intervals_cohort_v2.py`
- **Feature Selection**: `feature_selection_hosp.py`, `feature_selection_icu.py`
- **Notes Processing**: `notes_preproc.py`
- **Data Generation**: `data_generation.py`, `data_generation_icu.py`

#### 3. **Modeling Framework**
- **Machine Learning**: `ml_models.py`
- **Deep Learning**: `dl_train.py`
- **BEHRT (Clinical BERT)**: `behrt_train.py`

#### 4. **Evaluation & Fairness**
- **Performance Evaluation**: `evaluation.py`
- **Fairness Assessment**: `fairness.py`
- **Output Calibration**: `callibrate_output.py`

## File Access Analysis

### Input Files (Read Operations)

#### MIMIC-IV Core Data Files
| File Path | Description | Usage |
|-----------|-------------|--------|
| `{mimic4_path}/core/patients.csv.gz` | Patient demographics and basic information | Patient cohort generation, age filtering |
| `{mimic4_path}/core/admissions.csv.gz` | Hospital admission records | Admission-based cohort creation |
| `{mimic4_path}/icu/icustays.csv.gz` | ICU stay records | ICU-specific cohort generation |

#### MIMIC-IV Clinical Data Files
| File Path | Description | Usage |
|-----------|-------------|--------|
| `{mimic4_path}/hosp/diagnoses_icd.csv.gz` | Diagnosis codes (ICD-9/10) | Disease-based filtering, phenotype prediction |
| `{mimic4_path}/hosp/procedures_icd.csv.gz` | Procedure codes | Procedure feature extraction |
| `{mimic4_path}/hosp/prescriptions.csv.gz` | Medication prescriptions | Medication feature processing |
| `{mimic4_path}/hosp/labevents.csv.gz` | Laboratory test results | Lab value time-series generation |
| `{mimic4_path}/icu/chartevents.csv.gz` | Chart events (vitals, labs) | ICU monitoring data extraction |
| `{mimic4_path}/icu/outputevents.csv.gz` | Output events (fluid balance) | ICU output monitoring |
| `{mimic4_path}/icu/inputevents.csv.gz` | Input events (medications, fluids) | ICU medication administration |

#### Notes and Textual Data
| File Path | Description | Usage |
|-----------|-------------|--------|
| `{mimic4_path}/notes/discharge.csv.gz` | Discharge summaries | NLP processing, section splitting |
| `{mimic4_path}/notes/radiology.csv.gz` | Radiology reports | Clinical text analysis |

#### Mapping and Reference Files
| File Path | Description | Usage |
|-----------|-------------|--------|
| `./utils/mappings/ICD9_to_ICD10_mapping.txt` | ICD code conversion mapping | Standardizing diagnosis codes |
| `./utils/mappings/NDC_product_table.csv` | NDC medication mapping | Medication standardization |
| `./utils/mappings/ndc_product.txt` | NDC product information | Drug name normalization |

### Intermediate Files (Read/Write Operations)

#### Cohort Files
| File Path | Description | Stage |
|-----------|-------------|--------|
| `./data/cohort/{cohort_name}.csv.gz` | Generated patient cohorts | After cohort selection |
| `./data/cohort/stay_ids.csv.gz` | ICU stay identifiers | ICU data processing |
| `./data/cohort/hadm_ids.csv.gz` | Hospital admission identifiers | Hospital data processing |

#### Preprocessed Feature Files
| File Path | Description | Processing Stage |
|-----------|-------------|------------------|
| `./data/features/preproc_diag.csv.gz` | Processed diagnosis features | Feature preprocessing |
| `./data/features/preproc_diag_icu.csv.gz` | ICU diagnosis features | ICU feature processing |
| `./data/features/preproc_proc.csv.gz` | Processed procedure features | Procedure standardization |
| `./data/features/preproc_proc_icu.csv.gz` | ICU procedure features | ICU procedure processing |
| `./data/features/preproc_med.csv.gz` | Processed medication features | Medication normalization |
| `./data/features/preproc_med_icu.csv.gz` | ICU medication features | ICU medication processing |
| `./data/features/preproc_labs.csv.gz` | Processed laboratory features | Lab value processing |
| `./data/features/preproc_chart_icu.csv.gz` | ICU chart event features | Vital signs processing |
| `./data/features/preproc_out_icu.csv.gz` | ICU output event features | Fluid balance processing |

#### Summary and Configuration Files
| File Path | Description | Purpose |
|-----------|-------------|---------|
| `./data/summary/diag_features.csv` | Selected diagnosis features | Feature selection configuration |
| `./data/summary/med_features.csv` | Selected medication features | Medication feature filtering |
| `./data/summary/proc_features.csv` | Selected procedure features | Procedure feature selection |
| `./data/summary/lab_features.csv` | Selected laboratory features | Lab feature configuration |
| `./data/summary/chart_features.csv` | Selected chart event features | Chart event filtering |
| `./data/summary/out_features.csv` | Selected output event features | Output event selection |

### Output Files (Write Operations)

#### Dictionary Files (Pickled Data Structures)
| File Path | Description | Content |
|-----------|-------------|---------|
| `./data/dict/dataDic` | Main data dictionary | Time-series data structures |
| `./data/dict/hadmDic` | Hospital admission dictionary | Admission ID mappings |
| `./data/dict/metaDic` | Metadata dictionary | Feature metadata and statistics |
| `./data/dict/ethVocab` | Ethnicity vocabulary | Unique ethnicity values |
| `./data/dict/ageVocab` | Age vocabulary | Age value mappings |
| `./data/dict/insVocab` | Insurance vocabulary | Insurance type mappings |
| `./data/dict/medVocab` | Medication vocabulary | Drug name vocabularies |
| `./data/dict/condVocab` | Condition vocabulary | Diagnosis code vocabularies |
| `./data/dict/procVocab` | Procedure vocabulary | Procedure code vocabularies |
| `./data/dict/labsVocab` | Laboratory vocabulary | Lab test ID mappings |
| `./data/dict/chartVocab` | Chart events vocabulary | Chart event ID mappings |
| `./data/dict/outVocab` | Output events vocabulary | Output event vocabularies |
| `./data/dict/dataChartDic` | Chart data dictionary | Chart-specific data structures |

#### CSV Export Files
| File Path | Description | Usage |
|-----------|-------------|--------|
| `./data/csv/labels.csv` | Patient labels for training | Model training targets |
| `./data/csv/{hadm_id}/demo.csv` | Demographics per admission | Static patient features |
| `./data/csv/{hadm_id}/dynamic.csv` | Time-series data per admission | Temporal feature sequences |
| `./data/csv/{hadm_id}/static.csv` | Static features per admission | Non-temporal features |

#### Model Output Files
| File Path | Description | Usage |
|-----------|-------------|--------|
| `./data/output/{model_name}.csv` | Model predictions | Evaluation and analysis |
| `./data/behrt/behrt_preds.csv` | BEHRT model predictions | BEHRT-specific outputs |
| `./data/behrt/behrt_labels.csv` | BEHRT model labels | BEHRT training targets |

#### Saved Model Files
| File Path | Description | Type |
|-----------|-------------|------|
| `./saved_models/{model_name}.pkl` | Saved machine learning models | Scikit-learn models |
| `./saved_models/checkpoint/{model_name}.pt` | Deep learning checkpoints | PyTorch models |

## Data Processing Patterns

### 1. **Sequential Processing Strategy**
- Large files (e.g., `labevents.csv.gz`, `chartevents.csv.gz`) are processed in chunks
- Chunk sizes: 5-10 million records for memory management
- Progressive filtering applied at each stage

### 2. **Conditional File Access**
- Files accessed based on user widget selections
- ICU vs. Hospital data paths determined dynamically
- Feature selection drives which files are processed

### 3. **Hierarchical Data Transformation**
```
Raw MIMIC-IV Files → Preprocessed Features → Time-Series Dictionaries → Model-Ready Formats
```

### 4. **Caching and Reusability**
- Preprocessed files generated once and reused
- Dictionary structures enable fast model training
- Intermediate results cached for pipeline efficiency

## Memory and Performance Considerations

### Large File Handling
- **Chunked Processing**: Files >1GB processed in manageable chunks
- **Memory Management**: Explicit garbage collection and data filtering
- **Compression**: All intermediate files stored as `.csv.gz`

### Optimization Strategies
- **Early Filtering**: Patient cohorts filtered before feature extraction
- **Selective Loading**: Only required columns loaded from large files
- **Parallel Processing**: Potential for multi-threaded feature extraction

## Pipeline Flexibility

### Configurable Parameters
- **MIMIC-IV Versions**: Support for v1.0, v2.0, v3.1
- **Prediction Tasks**: Mortality, LOS, Readmission, Phenotype
- **Time Windows**: Customizable prediction and observation windows
- **Feature Selection**: User-defined feature subsets
- **Data Modalities**: Structured data, notes, images (extensible)

### Extensibility Points
- **Custom Cohorts**: Disease-specific filtering via ICD codes
- **New Features**: Modular feature extraction framework
- **Additional Models**: Pluggable model architecture
- **Evaluation Metrics**: Extensible evaluation framework

## Data Quality and Validation

### Quality Control Measures
- **Outlier Detection**: Configurable outlier removal/imputation
- **Missing Data Handling**: Forward-fill and mean imputation options
- **Data Validation**: Sanity checks for temporal consistency
- **Code Standardization**: ICD-9 to ICD-10 conversion

### Reproducibility Features
- **Configuration Tracking**: Widget selections recorded
- **Deterministic Processing**: Consistent results across runs
- **Version Control**: Support for multiple MIMIC-IV versions
- **Documentation**: Comprehensive logging and reporting

## Conclusion

The MIMIC-IV multimodal pipeline represents a sophisticated framework for healthcare data processing, offering:

1. **Comprehensive Coverage**: Handles multiple data modalities and MIMIC-IV versions
2. **User-Friendly Interface**: Wizard-driven configuration with minimal coding required
3. **Scalable Architecture**: Efficient processing of large-scale medical datasets
4. **Research-Ready Outputs**: Direct integration with machine learning frameworks
5. **Fairness and Evaluation**: Built-in bias assessment and performance evaluation
6. **Reproducible Science**: Standardized preprocessing with configuration tracking

This pipeline significantly reduces the barrier to entry for MIMIC-IV research while maintaining the flexibility needed for advanced healthcare analytics applications.