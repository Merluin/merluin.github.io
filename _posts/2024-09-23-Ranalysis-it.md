---
layout: distill
lang: it
permalink: /blog/2024/Ranalysis/
title: Template per l'analisi dei dati
date: 2024-09-23
description: Template di progetto R per l'analisi dei dati
tags: analysis template open_science
categories: sample-posts
giscus_comments: true
related_posts: true
featured: true
thumbnail: assets/img/R.png
---

# Template per l'analisi dei dati: un framework R riproducibile per esperimenti comportamentali in PsychoPy

Sono felice di presentare un nuovo progetto open source pensato per semplificare l'analisi dei dati comportamentali raccolti con [PsychoPy](https://www.psychopy.org/):

👉 **[Data_analysis_template su GitHub](https://github.com/Merluin/Data_analysis_template)**

Questo template è ideale per chi raccoglie file `.csv` da esperimenti PsychoPy e vuole un flusso di analisi in R coerente e riutilizzabile.

## Cosa fa

Il template offre:

- Una struttura di progetto R ordinata (`R/`, `data/`, `original_data/`, ecc.)
- Funzioni pronte all'uso per i passaggi di pre-elaborazione più comuni
- Il salvataggio dei risultati in `.RData` e `.xlsx`
- Un repository GitHub pulito, con licenza MIT e il pulsante di template

## Perché usarlo

Il template nasce per affrontare problemi frequenti nella ricerca comportamentale:

- Organizzazione disordinata dei file
- Codice ripetuto copiato tra un esperimento e l'altro
- Uso non uniforme delle funzioni statistiche
- Scarsa riproducibilità

Con una struttura R chiara e modulare e funzioni di supporto, il progetto favorisce la trasparenza e rende facile replicare il proprio lavoro o quello degli altri.

## Cos'è un progetto R (`.Rproj`)?

Un file di progetto R (`.Rproj`) definisce un **ambiente autonomo** in RStudio. Pensalo come una sandbox:

- Tutti gli script, i dati e i risultati restano nello stesso posto
- Non devi gestire percorsi di file complicati: `here::here()` o i percorsi relativi funzionano subito
- È facile da **condividere**, **versionare** e **riprodurre** su un altro computer

In breve: **apri il file `.Rproj` e sei pronto a partire.**

## Come iniziare

Puoi iniziare a usare il template in **tre modi semplici**:

### 1. Usalo direttamente da GitHub

Clicca sul pulsante verde **"Use this template"**:  
👉 [https://github.com/Merluin/Data_analysis_template](https://github.com/Merluin/Data_analysis_template)

Si crea una copia nel tuo account GitHub, con la stessa struttura di cartelle e lo stesso codice.  
✨ Non dimenticare di lasciare una ⭐ al repository se ti è utile!

### 2. Clonalo manualmente

```bash
git clone https://github.com/Merluin/Data_analysis_template.git
```

Poi apri Data_analysis.Rproj in RStudio e inizia ad analizzare.

### 3. Scarica lo ZIP

Clicca sul pulsante "Code" e seleziona "Download ZIP".
Decomprimilo dove preferisci, apri il file .Rproj e sei pronto, senza bisogno di Git.

## 📁 Struttura del progetto

```bash
Data_analysis_template/
├── DESCRIPTION             # Metadati del pacchetto R
├── R/                      # Tutte le funzioni principali di analisi
├── data/                   # Dati puliti salvati come .RData
├── original_data/          # File .csv grezzi di PsychoPy
├── scripts/                # Script di analisi personalizzati (per esperimento)
├── LICENSE                 # Licenza MIT
├── README.md               # Descrizione del progetto
└── Data_analysis.Rproj     # File di progetto RStudio
```

## ☕ L'angolo della macchinetta del caffè

Questo blog, The Coffee Machine, è il posto dove le idee prendono forma.
Se il progetto ti è stato utile, pensa a sostenere il tempo e la caffeina che ci sono dietro.

Sei invitato a fare il fork del repository, a contribuire o a scrivermi se lavori a strumenti simili. La collaborazione fa nascere l'innovazione!

👉 Scorri in basso e lascia un commento! Mi farebbe piacere sentirti.
