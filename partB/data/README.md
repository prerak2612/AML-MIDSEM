# Dataset

## GunPoint (UCR Time Series Archive)

**Source:** UCR Time Series Classification Archive  
**Loaded via:** `aeon.datasets.load_classification("GunPoint")`

The GunPoint dataset contains motion-capture time series of a person either drawing a gun from a hip-mounted holster or simply pointing their index finger. Each series has 150 time points. The training set has 50 instances and the test set has 150 instances, with two classes.

**How it is used:**  
- `task_2_reproduction.ipynb` loads the dataset, saves CSV copies to this folder, and uses it for the simplified COTE reproduction.
- `task_3_1_ablation.ipynb` and `task_3_2_failure.ipynb` reuse the same dataset for ablation and failure-mode experiments.

**Files generated after running the notebook:**  
- `X_train.csv` — Training feature matrix (50 × 150)  
- `X_test.csv` — Test feature matrix (150 × 150)  
- `y_train.csv` — Training labels  
- `y_test.csv` — Test labels  
