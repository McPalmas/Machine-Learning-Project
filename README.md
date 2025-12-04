<div align="center">
<h1>Fake News Detection: DistilBERT Classification</h1> 
<em>This project implements a binary classification model to distinguish between real and fake news articles using <b>DistilBERT</b>, a distilled version of BERT. The model is fine-tuned on the <b>ISOT Fake News Dataset</b>. The system was tested also on a new dataset (<b>WELFake</b>) to make sure it works well and hasn't just memorized the examples. Performance analysis is based on standard metrics like accuracy, precision, recall, F1 score, also visualized through Confusion Matrices and ROC curves.</em>
</div>

---

## Repository Contents

* **`Machine_Learning_Project.ipynb`**: The Google Colab notebook containing all the code for data loading, model fine-tuning, and evaluation.
* **`Datasets/`**: A directory containing the datasets used for this project:
    * `Fake.csv`: The subset of fake news articles used for training (ISOT Dataset).
    * `True.csv`: The subset of real news articles used for training (ISOT Dataset).
    * `new_dataset.csv`: An external dataset (WELFake) used to test the model's generalization capabilities on unseen data.

## How to Run the Project

1.  Clone this repository or download the files.
2.  Ensure the **`Datasets`** folder containing `Fake.csv`, `True.csv`, and `new_dataset.csv` is present in the root directory (or mount your Google Drive as configured in the notebook).
3.  Open the `Machine_Learning_Project.ipynb` file in an environment such as Google Colab or Jupyter Notebook.
4.  Run the cells in order.

---

### Note on External Dataset Evaluation
During the evaluation on the external `new_dataset.csv` (WELFake), a discrepancy was identified between the dataset documentation and the actual data labels. The labels in the CSV were inverted compared to the training set logic (0=Real, 1=Fake in the CSV vs 1=Real for the Model). The notebook includes a specific preprocessing step to invert these labels, ensuring the model's high accuracy is correctly reflected in the final metrics.
