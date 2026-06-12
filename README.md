# Projet Deep Learning

Ce repository contient le travail réalisé dans le cadre du projet final de Deep Learning.

## Contenu du Repository

- **notebooks/** : Contient les notebooks Jupyter (`.ipynb`) détaillant les expérimentations et les modèles.
  - `PARTIE I.ipynb` : Entraînement de modèles Multi-Layer Perceptron (MLP) avec PyTorch sur des données de la Premier League.
  - `PARTIE II.ipynb` : Classification d'images (MNIST) à l'aide de réseaux de neurones convolutifs (CNN).
  - `PARTIE III.ipynb` : Traduction Anglais-Français avec des réseaux de neurones récurrents (RNN, LSTM, GRU).
- **data/** : Contient les jeux de données utilisés pour l'entraînement (gérés via Git LFS pour les fichiers volumineux).
- **outputs/** : Résultats générés, graphiques d'évaluation, matrices de confusion et modèles sauvegardés (`.pth`).
- **docs/** : Documentation et synthèses, incluant le rapport de projet (`RapportDeepLearning.pdf`).

## Utilisation de Git LFS

Certains fichiers de données étant volumineux, ce repository utilise [Git Large File Storage (LFS)](https://git-lfs.github.com/). 
Assurez-vous d'avoir installé Git LFS sur votre machine avant de cloner le repository :

```bash
git lfs install
git clone <URL_DU_REPOSITORY>
```
