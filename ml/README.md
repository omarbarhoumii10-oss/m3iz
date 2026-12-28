# Modèle vision M3IZ

Classification de photos de bovins en trois classes, pour orienter l'éleveur vers un vétérinaire quand une maladie est suspectée. C'est la base du futur scan par photo de M3IZ.

## ⚠️ Sécurité

**Ce modèle oriente. Il ne remplace JAMAIS un vétérinaire.**

- Son résultat n'est pas un diagnostic, même avec un pourcentage de confiance élevé.
- Un résultat `healthy` ne garantit pas que l'animal est sain : le modèle rate des cas.
- Il ne donne lieu à aucune prescription de médicament ou de dose.
- En cas de doute ou de signe inquiétant, contacter un vétérinaire quel que soit le résultat.

## Fichiers

| Fichier | Contenu |
| --- | --- |
| `m3iz_train_model.ipynb` | Notebook d'entraînement complet (Google Colab, GPU T4) |
| `m3iz_cattle_model.tflite` | Modèle entraîné, format TensorFlow Lite (environ 2,4 Mo) |
| `class_names.json` | Noms des classes, dans l'ordre des sorties du modèle |

Le modèle Keras (`.keras`), le dataset et `kaggle.json` ne sont pas versionnés.

## Classes

| Index | Classe | Signification | Images |
| --- | --- | --- | --- |
| 0 | `foot-and-mouth` | Fièvre aphteuse | 746 |
| 1 | `healthy` | Sain | 1291 |
| 2 | `lumpy` | Dermatose nodulaire contagieuse (lumpy skin disease) | 1207 |

## Dataset

[cattle-diseases-datasets](https://www.kaggle.com/datasets/devang03mgr/cattle-diseases-datasets) sur Kaggle, licence DbCL-1.0 : 3244 images de bovins, réparties aléatoirement en 2596 pour l'entraînement (80 %) et 648 pour la validation (20 %).

## Architecture et entraînement

- Base **MobileNetV2** pré-entraînée sur ImageNet, puis pooling global, dropout (0,3) et couche softmax à 3 sorties.
- Augmentation : retournement horizontal, rotation, zoom et luminosité.
- **Phase 1, transfer learning** : base gelée, 10 époques, Adam à 1e-3.
- **Phase 2, fine-tuning** : 30 dernières couches de la base dégelées, 8 époques, Adam à 1e-5.
- Export en TFLite avec l'optimisation par défaut.

**Entrée :** image RGB 224 × 224, `float32`, pixels de 0 à 255. La normalisation est incluse dans le modèle, il ne faut pas la refaire avant l'appel.

**Sortie :** 3 probabilités, dans l'ordre de `class_names.json`.

## Résultats

Précision sur la validation : **environ 91 %** après fine-tuning (0,9105 à la dernière époque).

Métriques par classe, sur les 648 images de validation :

| Classe | Précision | Rappel | F1 |
| --- | --- | --- | --- |
| `foot-and-mouth` | 0,88 | 0,94 | **0,91** |
| `healthy` | 0,92 | 0,87 | **0,89** |
| `lumpy` | 0,90 | 0,92 | **0,91** |

Ce rapport par classe a été calculé **à la fin de la phase 1, avant le fine-tuning** (précision globale de 0,90 à ce stade). Il reste à le recalculer sur le modèle final.

## Limites

- **Des cas sont ratés.** Dans ce même rapport, 21 des 381 animaux malades (5,5 %) ont été classés `healthy` : 14 `lumpy` et 7 `foot-and-mouth`.
- **Confusion entre sain et lumpy**, l'erreur la plus fréquente : 23 animaux sains classés `lumpy`, et 14 `lumpy` classés sains.
- **Pas de jeu de test indépendant.** La précision est mesurée sur les images de validation suivies pendant l'entraînement. Elle pourrait être plus basse sur des photos prises en élevage.
- **Fichier TFLite non évalué séparément.** Les chiffres viennent du modèle Keras, avant conversion.
- **Bovins uniquement.** Le modèle n'a pas été entraîné sur des ovins ou des caprins.
- **Trois réponses possibles seulement.** Une autre maladie, ou une photo sans bovin, sera quand même rangée dans l'une des trois classes.

## Refaire l'entraînement

Ouvrir le notebook dans Google Colab avec un GPU, puis exécuter les cellules dans l'ordre. La deuxième demande un fichier `kaggle.json` personnel : c'est un secret, à ne jamais ajouter au dépôt.
