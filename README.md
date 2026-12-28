# M3IZ

Assistant IA B2B pour les éleveurs d'ovins, de caprins et de bovins, en Tunisie et dans la région MENA.

M3IZ aide l'éleveur à repérer tôt un problème de santé, à suivre son troupeau et à garder un œil sur sa rentabilité, depuis son téléphone, en français ou en arabe.

> **État du projet :** un premier modèle vision pour bovins est entraîné (voir [`ml/README.md`](ml/README.md)). Aucune fonctionnalité n'est encore disponible dans l'application ; ce README décrit ce qui est prévu.

## ⚠️ Sécurité : M3IZ ne remplace jamais un vétérinaire

**M3IZ oriente l'éleveur. Il ne remplace JAMAIS un vétérinaire.**

- **Pas de diagnostic définitif.** Un scan photo ou une analyse de symptômes donne une indication, qui peut être fausse, même avec un pourcentage de confiance élevé.
- **Pas de prescription.** M3IZ ne recommande jamais de médicament ni de dose.
- **Un résultat « sain » n'est pas une garantie.** Si l'animal semble malade, il faut consulter, quel que soit le résultat affiché.
- **En cas d'urgence ou de doute, contacter un vétérinaire** sans attendre.

Ces règles s'appliquent à toutes les fonctionnalités, et l'interface devra les rappeler en français et en arabe à côté de chaque résultat de santé.

## Fonctionnalités prévues

### 1. Scan maladie par photo
Un modèle de vision entraîné sur mesure (CNN, transfer learning) classe la photo parmi quatre catégories : lumpy skin disease (dermatose nodulaire), pox (variole/clavelée), dermatite ou sain. Le résultat affiche un pourcentage de confiance et un niveau d'urgence.

### 2. Pré-diagnostic par symptômes
L'éleveur décrit ce qu'il observe. Gemini renvoie les causes probables, le niveau d'urgence et les premiers gestes à faire, jamais de médicament ni de dose.

### 3. Gestion de la reproduction
Suivi des cycles, prédiction des mises bas et alertes sur les femelles improductives.

### 4. Fiche animal et registre du troupeau
Un profil par animal avec sa photo et son historique, regroupés dans un registre.

### 5. Vaccins et rappels
Suivi des vaccinations et rappels automatiques.

### 6. Suivi économique
Coûts, revenus et rentabilité, dans une version volontairement simple.

### 7. Interface mobile-first bilingue
Interface simple, pensée d'abord pour le téléphone, en français et en arabe avec prise en charge du RTL.

## Roadmap

- [ ] **1. Scan maladie par photo**
  - [x] Choix et préparation du dataset Kaggle
  - [x] Modèle ML vision entraîné sur Google Colab : 91% sur 3 classes bovines (fièvre aphteuse, lumpy skin disease, sain), voir [`ml/README.md`](ml/README.md)
  - [ ] Extension aux classes pox et dermatite, puis aux ovins et caprins
  - [ ] Résultat avec classe, % de confiance et niveau d'urgence
- [ ] **2. Pré-diagnostic par symptômes (Gemini)**
  - [ ] Causes probables, urgence et premiers gestes
  - [ ] Garde-fous : aucun médicament, aucune dose
- [ ] **3. Gestion de la reproduction**
  - [ ] Suivi des cycles
  - [ ] Prédiction des mises bas
  - [ ] Alertes sur les femelles improductives
- [ ] **4. Fiche animal et registre du troupeau**
  - [ ] Profil, historique et photo
  - [ ] Registre du troupeau
- [ ] **5. Vaccins**
  - [ ] Suivi des vaccinations
  - [ ] Rappels automatiques
- [ ] **6. Suivi économique**
  - [ ] Coûts et revenus
  - [ ] Rentabilité
- [ ] **7. Interface**
  - [ ] Base mobile-first
  - [ ] Bilingue FR/AR avec RTL

La numérotation suit la liste des fonctionnalités, pas un ordre de développement figé.

## Stack prévue

| Partie | Technologies |
| --- | --- |
| Frontend | React + Vite |
| Backend | Node.js + Express (API et appels à Gemini) |
| Modèle vision | CNN en transfer learning, entraîné sur Google Colab avec un dataset Kaggle |

La clé Gemini reste côté backend, dans un fichier `.env` non versionné. Elle ne doit jamais se retrouver dans le frontend.

## Structure

```text
m3iz/
├── frontend/   # Application React + Vite
├── backend/    # API Node/Express et appels à Gemini
├── ml/         # Entraînement et évaluation du modèle vision
└── docs/       # Documentation du projet
```

Les datasets et les modèles entraînés ne sont pas versionnés (voir `.gitignore`).

## Workflow Git

`main` reste stable. Chaque changement passe par une branche dédiée et une Pull Request :

1. Créer une branche depuis `main` à jour, par exemple `feat/scan-photo`, `fix/...` ou `chore/...`.
2. Pousser la branche et ouvrir une Pull Request vers `main`.
3. Relire, puis fusionner.
