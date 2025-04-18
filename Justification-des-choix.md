# 1. Introduction et mise en contexte

Dans le cadre du cours de Deep Learning de 3ᵉ année, le projet à réaliser est un [challenge Kaggle](https://www.kaggle.com/competitions/3md4040-2025-challenge). L’objectif était de concevoir un modèle capable de détecter des planctons à l’échelle du pixel sur des images en niveaux de gris (environ 22 000 x 14 000 pixels).

Nous allons donc exposer ici nos choix, la méthodologie adoptée et les enseignements tirés de nos expérimentations.

## Précisions
* **Problème de segmentation** : distinction entre deux classes plancton et non-plancton.
* **Segmentation binaire** : deux classes à prédire en sortie du modèle.
* **Traitement de l’image** : les données en entrés sont des images. Il est donc probable que le modèle choisi intègre des couches d’un réseau de neurones convolutifs (CNN).
* **Pixel en teinte de gris** : les pixels en entrée ont une dimension avec des valeurs allant de 0 à 255.

## Kaggle Challenge
*  **Données disponibles** : 21 photo de plancton et leur masque (photo avec le label de chaque pixel) sont disponibles sur la plateforme.
* **Données à Prédire** : 2 photo de plancton sans leur masque. C'est sur ces deux fichiers que notre modèle doit être éprouvé et envoyer à la plateforme les fichiers résultants.
* **Score** : le score des fichiers prédits est calculé à partir du F1 score.


# 2. Problématique et défis identifiés

* **Problème de détection déséquilibre** : la proportion de pixel labellisé comme des plantons est bien plus faible que ceux labellisés comme des non-plancton (de l’ordre du 1 pour 100 pixels).
* **Images de très grande dimension** : la puissance de calcul disponible n’est pas capable de traité des images de cette dimension.
* **Image de taille inégale** : les images en entrée sont de dimension différente (approximativement 22 000 x 14 000 pixels).
* **Différentes variétés de plancton** : Il y a plusieurs formes de plancton à détecter sur les images. Certains ressemblent davantage à des ovales et d’autre sont très longitudinales.
* **Fichier de résultat lourd** : le fichier résultat est un fichier CSV de 22 000 * 14 000 valeurs.
* **Annotation Manuelle** : les image sont annotées par des humains qui sont susceptibles d’avoir fait des erreurs dans l'annotation des pixels.

# 3. Approches explorées

## Traitement des images envisagées

* **Découpage** : le découpage des images permet de réduire leur dimension.
* **Taille universelle** : les patchs résultat du découpage des images ont les mêmes dimensions.
* **Augmentation des données** : appliquer de la transformation conservatrice sur les patchs.
* **Chiffrer** : chiffrer les données pour réduire la taille du fichier en sortie.
* **Chevauchement des patchs** : possibilité de faire se chevaucher les patchs pour augmenter le nombre de données.


## Modèles envisagés

* **Expressivité** : le modèle doit être suffisamment expressif pour apprendre la forme des différents planctons.
* **Couches** : Pour prendre en compte la forme des planctons dans les connaissances. Le modèle choisi utilisera des CNN.
* **Modèle UNet** : 
* **[SMP Modele](https://segmentation-modelspytorch.readthedocs.io/en/latest/)** :

## Fonction de pertes envisagées

* **Propriété** : la fonction de perte doit prendre en compte le déséquilibre entre les classes. Elle doit prendre en compte que des pixels aient pu être mal annotés.
* **BCE loss** : binary cross entropie.
* **Dice loss** : prend en compte le déséquilibre entre les classes.

## Optimiseurs envisagés

* **AdamW**
* **Sheduler**

# 4. Justification des choix techniques

## Things to explain (section a intégré dans les autres) :

- square patch: why?
- size of the batch: why?
- patch of the image no overlapping: why?
- incomplete last batch: why?
- number of epoch : why ?
- init of the neurones: why ?
- model shape: why? + schema

## Prétraitement des images

- Méthodes choisies pour gérer la haute résolution (downsampling, tiling…).
- Stratégie d’augmentation de données.

## Modèle sélectionné

- Justification du modèle utilisé (architecture, pourquoi celui-ci est pertinent).
- Stratégies de fine-tuning et réglages d’hyperparamètres.

## Gestion des ressources

- Comment le volume de données a influencé les choix d’implémentation.
- Utilisation de GPU/TPU pour l’entraînement.

# 5. Expérimentations et résultats

- Présentation des expériences menées.
- Comparaison des performances des différentes versions du modèle.
- Analyse des métriques et leur pertinence pour le problème (IoU, Dice Score, etc.).

# 6. Retour critique et apprentissages

- Ce qui a bien fonctionné et pourquoi.
- Ce qui a moins bien marché et les leçons tirées.
- Ce qui aurait pu être fait autrement avec plus de temps ou de ressources.

# 7. Conclusion et perspectives

À l’issue de ce projet, nous avons pu concevoir une solution capable d’effectuer une détection précise du plancton. Le modèle a atteint un score de 91,1% en F1-Score.

Cependant, plusieurs limitations persistent. Notre modèle semble atteindre une limite de performance autour de 0.90 au F1-score. De plus, la précision du modèle pourrait être améliorée avec une meilleure annotation des données.

Ce projet nous a permis de mieux comprendre les défis de l’apprentissage profond appliqué aux images scientifiques.