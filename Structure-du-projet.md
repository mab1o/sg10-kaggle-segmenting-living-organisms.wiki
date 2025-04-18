# Arborescence des fichiers

```plaintext
.
├── docs
├── LICENSE
├── pyproject.toml
├── README.md
├── setup.py
├── submit-slurm.py
├── torchtmpl
│   ├── data/
│   ├── __init__.py
│   ├── main.py
│   ├── models/
│   ├── optim/
│   └── utils.py
```

# Rôle de chaque fichier

## Racine

* `submit-slurm`: Automatise le lancement d'un job avec slurm.
* `docs`: Contient les images et documents afficher dans le `README`.

## `torchtmpl`

* `data` : Contient toutes les fonctions interagissant avec les données, comme leur chargement, leur prétraitement, ou leur visualisation.
* `models` : Regroupe la structure et la logique des modèles de deep learning utilisés.
* `optim` : Implémente la logique des optimizers, schedulers et fonctions de perte utilisées pendant l'entraînement.
* `main` : Fichier central qui orchestre les fonctions principales du projet, comme l’entraînement, l’évaluation et la soumission.
* `utils` : Contient des fonctions utilitaires appelées par main.

# Graphe

Le fichier main fait appel à toutes les classes et voici un graphe de leurs interactions :

```mermaid
graph TD
    main["main.py"] --> data["data/"]
    main --> models["models/"]
    main --> optim["optim/"]
    main --> utils["utils/"]
```

# Fonctions disponibles

## data

* `def get_dataloaders(data_config: dict, use_cuda: bool)-> train_loader: DataLoader, test_loader: Dataloader, input_size: int, num_classes: int` : Prépare les DataLoaders pour entraîner et valider un modèle avec un dataset PlanktonDataset.
* `class PlanktonDataset(image_mask_dir: str, patch_size: [int,int], mode:str, transform: Albumentation.Compose, apply_transform: bool)-> Dataset`
* show functions :
    * `def show_image_mask_from(ds: PlanktonDataset, idx: int, image_name: str)-> None`: Show the complete image and its reconstructed mask.
    * `def show_mask_predict_compare_to_real(ds: PlanktonDataset, idx: int, real_dataset: PlanktonDataset, image_name: str)-> None`: Compare the real mask and predicted mask for an image.
    * `def show_plankton_patch_image(ds: PlanktonDataset, idx: int, image_name:str)-> None`: Display a patch of the plankton image at a specific index.
    * `def show_predicted_mask_proba_vs_real_mask_binary( ds: PlanktonDataset, idx: int, real_dataset: PlanktonDataset, image_name: str) -> None`: Compare the predicted probability heatmap with the real mask for an image, and estimate the best threshold (for F1) using a ternary search across [0,1].
    * `def show_validation_image_vs_predicted_mask(ds: PlanktonDataset, idx: int, validation_dataset: PlanktonDataset, image_name: str)-> None`: Compare the validation image with the predicted mask (probability heatmap) for a given index.

## models

* `def build_model(cfg: dict, input_size: [int, int, int, int], num_classes: int)-> model`

## optims

* `def get_loss(lossname: str, config_loss)-> loss`
* `def get_optimizer(cfg, params)-> optimizer`
* `def get_scheduler(optimizer, config_scheduler)-> scheduler`

## utils

* `def train(model:model, loader: DataLoader, f_loss: loss, optimizer, device, dynamic_display=True)-> total_loss / num_samples :float`
* `def test(model: model, loader: DataLoader, f_loss: loss, device)-> avg_loss: int, avg_f1: int, avg_precision: int, avg_recall: int`

## main

* `def test(config)-> None`: Visualize and validate results with binary prediction
* `def sub(config)-> None`: Create submit CSV for Kaggle challenge
* `def train(config)-> None` Train a Model
