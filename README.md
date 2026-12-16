# Malaria Detection with CNN Models

Convolutional neural networks that classify blood-cell images as parasitized or uninfected, built three ways in TensorFlow/Keras to compare the Sequential API, the Functional API and model subclassing.

## Notebooks

| Approach | Notebook |
|---|---|
| Sequential model | `malaria_classifiaction.ipynb` |
| Functional API | `functional_api_malaria.ipynb` |
| Subclassed model | `subclass_malaria.ipynb` |

Each notebook builds, trains and evaluates its model and reports precision, recall, F1, accuracy, a confusion matrix and the ROC/AUC curve.

## Results (test set, as printed in the notebook outputs)

| Approach | Precision | Recall | F1 |
|---|---|---|---|
| Sequential | 0.927 | 0.961 | 0.943 |
| Functional API | 0.961 | 0.902 | 0.930 |
| Subclassed | 0.915 | 0.976 | 0.945 (accuracy 0.942) |

## Run

Open any notebook in Jupyter or Google Colab and run all cells. Requires TensorFlow 2.x and `tensorflow-datasets`; the data is the `malaria` dataset loaded with `tfds.load('malaria')`.

## Contact

Mohamed Khalifa - mohamed.ml.eng@gmail.com
