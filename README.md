# Beyond Accuracy: A Reproducible Evaluation Framework for Hybrid Quantum–Classical Brain Tumor Classification

Official research repository for the manuscript **"Beyond Accuracy: A Reproducible Evaluation Framework for Hybrid Quantum–Classical Brain Tumor Classification."**

This repository contains the experimental implementation, evaluation results, explainability analyses, and supporting materials for investigating a Hybrid Quantum–Classical Convolutional Neural Network (HQCNN) for four-class brain tumor MRI classification.

## 1. Research Overview

This study investigates the predictive performance, architectural behavior, and computational characteristics of a hybrid quantum–classical learning framework for brain tumor MRI classification.

The proposed HQCNN combines a classical convolutional neural network (CNN) feature extractor with a simulated variational quantum circuit (VQC) and a classical classification head.

The evaluation framework examines:

- Internal classification performance.
- Architectural ablations and model comparisons.
- Statistical significance and prediction consistency.
- Confidence-based decision-boundary behavior.
- External dataset generalization.
- Model explainability and predictive uncertainty.
- Quantum-related measurements.
- Computational complexity and inference efficiency.

All quantum operations are performed using classical quantum circuit simulation. No physical quantum hardware is used.

## 2. Datasets

### 2.1 Internal Dataset

The internal dataset is the **Brain Tumor MRI Dataset**, published by Masoud Nickparvar on Kaggle.

Dataset source: [Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset)

Four MRI image categories are considered:

1. Glioma
2. Meningioma
3. No Tumor
4. Pituitary

Following the study-specific data preparation and exclusion procedures, 7,085 images were retained.

| Split | Number of images |
|---|---:|
| Training | 4,664 |
| Validation | 821 |
| Testing | 1,600 |
| **Total** | **7,085** |

The images are resized to 224 × 224 pixels and normalized using ImageNet normalization statistics.

Dataset auditing and duplicate checks are included in the experimental workflow. The resulting dataset records and split information are available under `results/training/`.

### 2.2 External Validation Dataset

External validation uses **BDNeuro-MRI**, a Bangladeshi clinical brain tumor MRI dataset published through Mendeley Data.

Dataset citation:

Hira, M. I. K., Hossain, M. S., Bithee, M. M. A., Sara, U. S., Hasan, M. M., Towsif, A. A., & Ahmed, M. K. (2026). *BDNeuro-MRI: A Bangladeshi Clinical Brain Tumor MRI Dataset for Four-Class Deep Learning Classification* (Version 9). Mendeley Data. https://doi.org/10.17632/zwr4ntf94j.9

The external dataset contains 889 original images. Exact pixel-level overlaps with the internal dataset were identified and excluded.

| External dataset audit | Images |
|---|---:|
| Original images | 889 |
| Exact overlaps excluded | 458 |
| Retained for evaluation | 431 |

Near-duplicate candidates were flagged and retained under the study's overlap-handling protocol.

The final manuscript's external comparison reports HQCNN-Full and pretrained ResNet-50. External evaluation results are reported separately from internal test results.

**Dataset availability:** MRI images are not redistributed in this repository. Researchers should obtain both datasets from their original sources and follow their respective access and usage conditions.

## 3. Model Architectures

### 3.1 HQCNN-Full

The proposed HQCNN consists of four main stages:

1. Classical convolutional feature extraction.
2. Feature transformation and dimensionality reduction.
3. Variational quantum circuit processing.
4. Classical classification.

The classical feature extractor uses convolutional blocks with progressively increasing channel dimensions, followed by adaptive pooling.

The resulting representation is transformed through a fully connected feature-mapping stage into a five-dimensional latent vector.

### 3.2 Quantum Circuit

The quantum component is implemented using PennyLane's `default.qubit` simulator.

The circuit configuration includes:

| Component | Configuration |
|---|---|
| Number of qubits | 5 |
| Feature encoding | AngleEmbedding |
| Encoding rotation | Y-axis |
| Variational ansatz | StronglyEntanglingLayers |
| Number of variational layers | 5 |
| Measurement outputs | 15 Pauli expectation values |
| Variational parameters | 75 |
| Simulator | PennyLane `default.qubit` CPU |

The five-dimensional classical feature representation is angle-scaled before quantum encoding.

The measured expectation values are passed to a classical classification layer that produces four-class predictions.

### 3.3 Model Configurations

Nine configurations are evaluated.

| Model | Description |
|---|---|
| HQCNN-Full | Complete hybrid quantum–classical architecture |
| HQCNN-QRemoved | Ablation without the quantum component |
| HQCNN-Frozen | Frozen quantum-related parameters |
| HQCNN-Scrambled | Scrambled quantum parameter configuration |
| HQCNN-Attention | Attention-enhanced HQCNN configuration |
| ResNet-50 Pretrained | Pretrained classical baseline |
| ResNet-50 Scratch | Classical baseline trained from scratch |
| EfficientNet-B0 Pretrained | Pretrained classical baseline |
| EfficientNet-B0 Scratch | Classical baseline trained from scratch |

These configurations provide comparisons between the proposed hybrid architecture, its ablations, and conventional deep learning baselines.

## 4. Experimental Protocol

### 4.1 Random Seeds

HQCNN-Full is evaluated using three random seeds:

- 42
- 7
- 123

The other model configurations are evaluated using seed 42.

The repeated HQCNN-Full experiments provide an assessment of performance variability across different initializations.

### 4.2 Training and Validation

The training subset is used for model optimization, while the validation subset supports training monitoring and model selection.

The independent internal test subset is used for final performance evaluation.

The exact optimizer, learning rate, batch size, scheduler, epoch limit, and early-stopping configuration are implemented in the main experimental notebook.

### 4.3 Classification Evaluation

The evaluation includes:

- Accuracy.
- Precision.
- Recall.
- F1-score.
- Macro-averaged F1-score.
- Class-wise performance.
- Raw-count confusion matrices.
- Normalized confusion matrices.

### 4.4 Probability and Calibration Evaluation

Additional probability-based analyses include:

- Receiver Operating Characteristic (ROC) curves.
- Reliability diagrams.
- Expected Calibration Error (ECE).
- Confidence-based decision analysis.

### 4.5 Statistical Evaluation

Pairwise model comparisons include:

- McNemar's test for paired prediction comparisons.
- Holm correction for multiple comparisons.
- Cluster bootstrap analysis for uncertainty estimation.

### 4.6 Boundary-Sample Analysis

Prediction confidence is examined to investigate model behavior on uncertain and boundary-region samples.

The analysis includes confidence-window comparisons, boundary-sample membership, and class-wise examination.

## 5. Explainability and Uncertainty

### 5.1 Grad-CAM

Gradient-weighted Class Activation Mapping (Grad-CAM) is used to visualize image regions contributing to model predictions.

Selected visualizations are included for the evaluated model configurations.

### 5.2 Explanation Faithfulness

Deletion and insertion analyses are used to examine the faithfulness of Grad-CAM explanations.

### 5.3 Predictive Uncertainty

Monte Carlo Dropout is used to investigate predictive uncertainty, including the behavior of selected uncertain and boundary-region samples.

### 5.4 Quantum Analysis

Quantum-related analyses include entanglement entropy measurements across samples and training progression.

These measurements provide additional characterization of the simulated quantum component. They should not be interpreted as evidence of quantum advantage.

## 6. Computational Complexity

The computational evaluation records:

- Total model parameters.
- Trainable parameters.
- Estimated classical multiply-accumulate operations per image.
- Estimated classical GFLOPs per image.
- Batch-size-one inference latency.
- Inference latency standard deviation.
- Peak CUDA memory usage.
- Quantum circuit configuration.
- Simulator information.

The measurements are available in:

`results/computational_cost/computational_complexity.csv`

The reported classical GFLOPs represent estimated classical operations. They do not capture the complete computational cost of quantum circuit simulation.

## 7. Repository Structure

```text
HQCNN-Reproducible-Evaluation/
│
├── notebooks/
│   ├── hqcnn_experiments.ipynb
│   └── posthoc_analysis.ipynb
│
├── results/
│   ├── training/
│   ├── evaluation/
│   ├── explainability/
│   ├── external_validation/
│   └── computational_cost/
│
├── figures/
│   ├── research_pipeline.png
│   └── hqcnn_architecture.png
│
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
└── .gitignore
```

### Repository Contents

**Notebooks**

- `hqcnn_experiments.ipynb`: Main experimental implementation, model training, and evaluation.
- `posthoc_analysis.ipynb`: Post-hoc analyses, including explainability and additional evaluation procedures.

**Results**

- `training/`: Training histories, dataset split records, and experiment metadata.
- `evaluation/`: Classification metrics, confusion matrices, ROC curves, reliability analysis, statistical comparisons, and boundary-sample analysis.
- `explainability/`: Grad-CAM, faithfulness, uncertainty, and quantum-related analyses.
- `external_validation/`: External dataset evaluation and overlap-audit records.
- `computational_cost/`: Model complexity and computational measurements.

**Figures**

- `research_pipeline.png`: Overall research workflow.
- `hqcnn_architecture.png`: Proposed hybrid architecture.

## 8. Reproducing the Experiments

The experimental workflow was executed using fresh notebook environments. The post-hoc analyses were performed using outputs generated by a fresh experimental run.

### 8.1 Environment Setup

Clone or download the repository:

```bash
git clone https://github.com/YOUR-USERNAME/HQCNN-Reproducible-Evaluation.git
cd HQCNN-Reproducible-Evaluation
```

Install the required packages:

```bash
pip install -r requirements.txt
```

### 8.2 Dataset Setup

1. Obtain the internal Brain Tumor MRI Dataset from Kaggle.
2. Add the dataset as an input to the Kaggle notebook environment.
3. Obtain BDNeuro-MRI from Mendeley Data for external validation.
4. Add the external dataset as a notebook input when performing external evaluation.

The notebook automatically searches the available input directories and identifies the expected dataset files. Manual dataset path modification should not be necessary when the expected input structure is maintained.

### 8.3 Experimental Execution

1. Open `notebooks/hqcnn_experiments.ipynb`.
2. Add the required datasets as notebook inputs.
3. Select a compatible Kaggle execution environment.
4. Execute the notebook to perform the experiments and generate the corresponding outputs.
5. Open `notebooks/posthoc_analysis.ipynb`.
6. Provide the outputs generated by the experimental notebook and execute the post-hoc analyses.

GPU availability, memory requirements, and execution time depend on the selected hardware and simulator configuration.

For exact training configurations and implementation details, consult the corresponding notebook sections.

## 9. Computational Environment

The implementation uses:

- Python.
- PyTorch for classical deep learning.
- PennyLane for quantum circuit simulation.
- Classical GPU acceleration where available.

The specific package versions used in the experimental environment are documented in `requirements.txt`.

## 10. Citation

If you use this repository in your research, please cite the associated manuscript.

The repository will be archived through Zenodo. Its DOI will be added to this section following the initial GitHub release.

### Dataset References

1. Nickparvar, M. *Brain Tumor MRI Dataset*. Kaggle. https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset
2. Hira, M. I. K., Hossain, M. S., Bithee, M. M. A., Sara, U. S., Hasan, M. M., Towsif, A. A., & Ahmed, M. K. (2026). *BDNeuro-MRI: A Bangladeshi Clinical Brain Tumor MRI Dataset for Four-Class Deep Learning Classification* (Version 9). Mendeley Data. https://doi.org/10.17632/zwr4ntf94j.9

## 11. License

The original code and notebooks in this repository are released under the MIT License. See the `LICENSE` file for details.

The MIT License applies to the original materials in this repository and does not grant rights to redistribute third-party datasets or externally sourced materials. Their respective licenses and usage conditions apply.
