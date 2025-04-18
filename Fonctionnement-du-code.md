# Gestion des données : `data`

## Explications sur le PlanktonDataset:

* Chargement des images et des masques.
* Extraction des patchs (avec ou sans chevauchement).
* Gestion des cas où l’image n’est pas divisible par la taille du patch.

## Avantages des patchs :

* Réduction des besoins en mémoire.
* Facilite l’entraînement par lots.

# Modèles: `models`

## Description des architectures :

* BaseModel : Classe parent pour les modèles.
* CNNModel : Modèle utilisé, basé sur des convolutions.
* Visualisation du pipeline (schéma des couches CNN).

## Explications sur les choix d’implémentation :

* Pourquoi des convolutions ?
* Pourquoi ne pas utiliser des modèles comme U-Net ou Transformers ?

# Entraînement: `optim`

## Pipeline d’entraînement :

* Chargement des données via le DataLoader.
* Optimiseur utilisé (e.g., Adam, SGD).
* Perte : Focal Tversky loss (pour gérer le déséquilibre des classes).

## Commandes pour lancer l’entraînement.

Méthodes pour sauvegarder et évaluer les modèles.

# Inférence: `main` 

## Comment générer des prédictions (fichier submission.csv).

## Techniques avancées :

* Ensemble Method : Combiner plusieurs modèles pour des résultats robustes.
* Test-Time Augmentation (TTA) : Augmenter les performances en appliquant des transformations (rotations, flips).
