<p align="center"><img src="assets/banner.webp" alt="Gradient boosting hyperparameter tuning on the Wine dataset with Weights & Biases" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/-Learning%20project%202024-0b1120?style=flat-square" alt="Learning project 2024"> <img src="https://img.shields.io/badge/license-MIT-22d3ee?style=flat-square&labelColor=0b1120" alt="License"></p>
<p align="center"><a href="#english">English</a> · <a href="#español">Español</a></p>

## English

# Gradient boosting hyperparameter tuning on the Wine dataset with Weights & Biases

> **Learning project (2024, UpgradeHub).** Kept as a record of how I learned. It is not maintained; see my [current work](https://arielgiamportone.github.io/en/).

A grid search over Gradient Boosting Classifier hyperparameters on scikit-learn's Wine dataset, with every run logged to Weights & Biases. Each run records accuracy, macro F1 and macro ROC AUC on a 30 % test split. The README reports the best configuration and links to the public W&B report.

### What it does

- 70/30 train-test split (random_state=357)
- Nested loops over learning rate, depth, estimators, subsample, min split and min leaf (384 combinations)
- Early stopping with validation_fraction=0.1 and n_iter_no_change=5
- Logging of accuracy, F1 macro, ROC AUC macro to W&B per run

### Results

- Best test accuracy in the logged run summaries: 0.9815
- README: best configuration gbm_lr0.55_depth7_est150_lossdeviance_subsample1.0_minsplit4_minleaf2; 'The model max-accuracy results: 0.9815'

### Data

Wine dataset from scikit-learn (load_wine)

### Stack

`scikit-learn` · `numpy` · `wandb`

### Run it

```bash
pip install scikit-learn numpy wandb
wandb login
jupyter notebook wandb.ipynb
```

### Notes and limitations

Needs a W&B account. loss='deviance' was removed in scikit-learn 1.3, so the code fails on current versions (use 'log_loss'). Hyperparameters are chosen on the test set, so 0.98148 is an optimistic estimate.

### Links

- [Public W&B report](https://wandb.ai/algiamp/vinitoupgrade/reports/Gradient-Boosting-Classifier-Machine-Learning-for-Wine-Classification---Vmlldzo2NjgzMjUy)

## Español

# Ajuste de hiperparámetros de gradient boosting en el dataset Wine con Weights & Biases

> **Proyecto de aprendizaje (2024, UpgradeHub).** Lo conservo como registro de cómo aprendí. No se mantiene; mi [trabajo actual](https://arielgiamportone.github.io/) está en el portfolio.

Búsqueda en rejilla de hiperparámetros de un Gradient Boosting Classifier sobre el dataset Wine de scikit-learn, registrando cada ejecución en Weights & Biases. Cada ejecución guarda la exactitud, el F1 macro y el ROC AUC macro sobre un 30 % de prueba. El README indica la mejor configuración y enlaza al informe público de W&B.

### Qué hace

- División entrenamiento/prueba 70/30 (random_state=357)
- Bucles anidados sobre tasa de aprendizaje, profundidad, estimadores, subsample, mínimo de división y mínimo por hoja (384 combinaciones)
- Parada temprana con validation_fraction=0.1 y n_iter_no_change=5
- Registro en W&B de exactitud, F1 macro y ROC AUC macro por ejecución

### Resultados

- Mejor exactitud de prueba en los resúmenes de ejecución registrados: 0,9815
- README: mejor configuración gbm_lr0.55_depth7_est150_lossdeviance_subsample1.0_minsplit4_minleaf2; «The model max-accuracy results: 0.9815»

### Datos

Conjunto Wine de scikit-learn (load_wine)

### Tecnologías

`scikit-learn` · `numpy` · `wandb`

### Cómo ejecutarlo

```bash
pip install scikit-learn numpy wandb
wandb login
jupyter notebook wandb.ipynb
```

### Notas y limitaciones

Necesita una cuenta de W&B. loss='deviance' se eliminó en scikit-learn 1.3, así que el código falla con versiones actuales (usar 'log_loss'). Los hiperparámetros se eligen sobre el conjunto de prueba, así que 0,98148 es una estimación optimista.

### Enlaces

- [Informe público en W&B](https://wandb.ai/algiamp/vinitoupgrade/reports/Gradient-Boosting-Classifier-Machine-Learning-for-Wine-Classification---Vmlldzo2NjgzMjUy)

---

<p align="center"><sub>Ariel Luján Giamportone · <a href="https://arielgiamportone.github.io">arielgiamportone.github.io</a> · MIT</sub></p>
