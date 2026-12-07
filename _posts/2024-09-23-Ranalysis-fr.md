---
layout: distill
lang: fr
permalink: /blog/2024/Ranalysis/
title: Modèle d'analyse de données
date: 2024-09-23
description: Modèle de projet R pour l'analyse de données
tags: analysis template open_science
categories: sample-posts
giscus_comments: true
related_posts: true
featured: true
thumbnail: assets/img/R.png
---

# Modèle d'analyse de données : un cadre R reproductible pour les expériences comportementales PsychoPy

Je suis ravi de présenter un nouveau projet libre conçu pour simplifier l'analyse des données comportementales recueillies avec [PsychoPy](https://www.psychopy.org/) :

👉 **[Data_analysis_template sur GitHub](https://github.com/Merluin/Data_analysis_template)**

Ce modèle s'adresse aux chercheurs qui recueillent des fichiers `.csv` issus d'expériences PsychoPy et qui souhaitent un flux de travail d'analyse en R cohérent et réutilisable.

## Ce qu'il fait

Le modèle propose :

- Une structure de projet R claire (`R/`, `data/`, `original_data/`, etc.)
- Des fonctions prêtes à l'emploi pour les étapes courantes de prétraitement
- La sauvegarde des résultats au format `.RData` et `.xlsx`
- Un dépôt GitHub propre, sous licence MIT, avec le bouton de modèle

## Pourquoi l'utiliser

Ce modèle répond à des problèmes fréquents en recherche comportementale :

- Une organisation désordonnée des fichiers
- Du code recopié d'une expérience à l'autre
- Un usage inégal des fonctions statistiques
- Un manque de reproductibilité

Grâce à une structure R claire et modulaire et à des fonctions d'aide, ce projet favorise la transparence et facilite la réplication de son propre travail ou de celui des autres.

## Qu'est-ce qu'un projet R (`.Rproj`) ?

Un fichier de projet R (`.Rproj`) définit un **environnement autonome** dans RStudio. Considérez-le comme un bac à sable :

- Tous vos scripts, données et résultats restent au même endroit
- Inutile de gérer des chemins de fichiers complexes : `here::here()` ou les chemins relatifs fonctionnent directement
- Il est facile à **partager**, à **versionner** et à **reproduire** sur un autre ordinateur

En bref : **ouvrez le fichier `.Rproj` et vous êtes prêt à commencer.**

## Pour commencer

Vous pouvez utiliser le modèle de **trois façons simples** :

### 1. L'utiliser directement depuis GitHub

Cliquez sur le bouton vert **« Use this template »** :  
👉 [https://github.com/Merluin/Data_analysis_template](https://github.com/Merluin/Data_analysis_template)

Une copie est créée sur votre compte GitHub, avec la même structure de dossiers et le même code.  
✨ N'oubliez pas de laisser une ⭐ au dépôt si vous le trouvez utile !

### 2. Le cloner manuellement

```bash
git clone https://github.com/Merluin/Data_analysis_template.git
```

Ouvrez ensuite Data_analysis.Rproj dans RStudio et commencez à analyser.

### 3. Télécharger le ZIP

Cliquez sur le bouton « Code » puis sur « Download ZIP ».
Décompressez-le où vous voulez, ouvrez le fichier .Rproj et vous êtes prêt, sans Git.

## 📁 Structure du projet

```bash
Data_analysis_template/
├── DESCRIPTION             # Métadonnées du paquet R
├── R/                      # Fonctions d'analyse principales
├── data/                   # Jeux de données nettoyés enregistrés en .RData
├── original_data/          # Fichiers .csv bruts issus de PsychoPy
├── scripts/                # Scripts d'analyse personnalisés (par expérience)
├── LICENSE                 # Licence MIT
├── README.md               # Description du projet
└── Data_analysis.Rproj     # Fichier de projet RStudio
```

## ☕ Le coin de la machine à café

Ce blog, The Coffee Machine, est l'endroit où les idées mijotent.
Si ce projet vous a été utile, pensez à soutenir le temps et la caféine qui s'y cachent.

Vous êtes invités à forker le dépôt, à y contribuer ou à me contacter si vous travaillez sur des outils similaires. La collaboration fait naître l'innovation !

👉 Descendez en bas de la page et laissez un commentaire ! Je serai ravi de vous lire.
