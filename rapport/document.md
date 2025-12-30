---
title: "Rapport projet de Base de Système d'Exploitation"
subtitle: "Client/serveur local d'application de filtres sur fichiers BMP"
author: "Tristan GROULT"
institute: "Université de Rouen Normandie"
lang: "fr"
theme: "light" # <-- thème clair : light | thème sombre : dark
no-cover-page: false # <-- Activer/désactiver la page de garde
no-toc: false # <-- Activer/désactiver la table des matières
fontsize: 12pt
geometry: margin=2.5cm
bibliography: references.bib
---

# Architecture

Le projet s'articule autour de deux axes principaux :

- Une partie **client** qui dépose des requêtes d'application de filtres sur une image 24 bits au format BMP.
- Un unique **serveur** qui traite les différentes requêtes reçues en appliquant les filtres demandés, puis en renvoyant l'image traitée aux clients respectifs.

Afin de compartimenter ces deux axes, tout en conservant des fichiers communs, l'arborescence du projet se présente ainsi :

```text
.
├── client
│   ├── build
│   │   └── ...
│   ├── Makefile
│   └── src
│       └── main.c
├── include
│   ├── bmp.h
│   ├── filters.h
│   ├── full_io.h
│   ├── opt_to_request.h
│   └── utils.h
├── Makefile
├── MANUEL_UTILISATEUR.md
├── rapport
│   └── ...
├── server
│   ├── build
│   │   └── ...
│   ├── Makefile
│   └── src
│       ├── config.c
│       ├── config.h
│       └── main.c
└── shared
    ├── bmp.c
    ├── full_io.c
    └── opt_to_request.c
```

## Le dossier `client`

Il contient un fichier `Makefile` pour compiler le client ainsi qu'un dossier `src` contenant le fichier `main.c`, qui implémente la logique du client (analyse des arguments, envoi de la requête, réception de l'image).

## Le dossier `include`

Il contient l'ensemble des fichiers d'en-tête suivants :

- `bmp.h` : Définit les structures et fonctions pour le traitement et l'application de filtres sur les images au format BMP 24 bits.
- `filters.h` : Déclare l'ensemble des filtres utilisables par le client et supportés par le serveur.
- `full_io.h` : Définit des fonctions pour des lectures et écritures complètes et sécurisées sur des descripteurs de fichiers, avec gestion d'erreurs.
- `opt_to_request.h` : Spécifie les structures et macros utilisées pour la gestion de la file d'attente des requêtes. Ce fichier permet également la génération automatique de la gestion des options en ligne de commande et de l'aide, en se basant sur `filters.h`.
- `utils.h` : Définit des constantes et macros utilitaires pour l'ensemble du projet.

## Le fichier `Makefile` racine

Ce fichier permet de compiler le serveur et le client simultanément ou séparément. Il permet également le nettoyage du projet.

## Le fichier `MANUEL_UTILISATEUR.md`

Ce fichier contient les instructions de compilation et la notice d'utilisation du client et du serveur.

## Le dossier `server`

Il contient un `Makefile` pour compiler le serveur ainsi qu'un dossier `src`. Ce dernier contient :

- `main.c` : Implémente le serveur (gestion des signaux, boucle principale, gestion des workers).
- `config.c` et `config.h` : Spécifient et implémentent la gestion du fichier de configuration et son rechargement dynamique (SIGHUP).

## Le dossier `shared`

Ce dossier contient les fichiers sources partagés entre le client et le serveur, correspondant aux en-têtes du dossier `include` (`bmp.c`, `full_io.c`, `opt_to_request.c`).

# Gestion des options et des filtres associé

La gestion des options et des filtres associés est assurée par le module `opt_to_request`, dont les filtres sont déclarés dans `filters.h`.

L'objectif est de fournir une gestion unifiée des paramètres de la ligne de commande et de les transformer en une requête déposée dans la file d'attente du serveur. Cette gestion est générée automatiquement par le préprocesseur.

Le principe est de définir à un seul endroit (`filters.h`) les filtres que le serveur sait traiter et que le client peut demander, évitant ainsi la duplication de code. Cela inclut la gestion des options (drapeaux courts/longs), les messages d'aide, l'énumération des filtres, et l'association avec les fonctions de traitement.

Le fichier `filters.h` utilise des ["X-macros"](https://en.wikipedia.org/wiki/X_macro). Il définit deux macros principales : `OPT_TO_REQUEST_SIMPLE_FILTERS` et `OPT_TO_REQUEST_COMPLEX_FILTERS`. Ces macros contiennent une suite d'appels à une macro-fonction (par exemple `OPT_TO_REQUEST_SIMPLE_FILTER`), qui n'est pas définie dans `filters.h` mais au moment de l'utilisation.

Chaque appel de macro-fonction prend les arguments suivants :

- Identifiant unique
- Option courte
- Option longue
- Description
- Fonction associée

Exemple de fonctionnement :

```c
// Dans filters.h
#define OPT_TO_REQUEST_SIMPLE_FILTERS \
  OPTION(nom1, "n1", "nom1", "desc1", func1) \
  OPTION(nom2, "n2", "nom2", "desc2", func2)

// Utilisation pour compter les filtres
#define OPTION(id, s, l, d, f) + 1
int nb_filtres = 0 OPT_TO_REQUEST_SIMPLE_FILTERS;
#undef OPTION
```

Le préprocesseur remplace `OPT_TO_REQUEST_SIMPLE_FILTERS` par la suite d'appels, qui sont eux-mêmes remplacés par `+ 1`, donnant `int nb_filtres = 0 + 1 + 1;`.

# Implémentation des filtres

Le projet distingue deux catégories de filtres : les filtres simples et les filtres complexes. Cette distinction repose sur la nature du traitement effectué sur chaque pixel et impacte directement la stratégie de parallélisation et de gestion mémoire.

On associe à chaque filtre une fonction qui applique cellui ci sur une zonne de l'image passé en paramètre.

## Filtres Simples

Les filtres simples (ex: niveaux de gris, négatif, extraction de canal) sont des opérations "pixel-indépendantes". La valeur du pixel de sortie ne dépend que de la valeur du pixel d'entrée correspondant.

### Fonctionnement

Pour ces filtres, chaque thread peut travailler de manière totalement isolée sur sa bande d'image. Aucune information sur les pixels voisins n'est nécessaire.

Exemple du filtre "Niveaux de gris" (`blackAndWhite_filter`) :
Pour chaque pixel $(x, y)$, on calcule la luminance $L$ :
$$ L = 0.299 \times R + 0.587 \times G + 0.114 \times B $$
Puis on assigne $R = G = B = L$.

### Avantages

- **Performance maximale** : Accès mémoire séquentiel et localisé.
- **Pas de copie** : Le traitement peut se faire "in-place" (directement sur l'image source), car la modification d'un pixel n'affecte pas le calcul des suivants.

## Filtres Complexes (Convolution)

Les filtres complexes (ex: flou, détection de contours, repoussage) reposent sur le principe de la convolution matricielle. La valeur d'un pixel de sortie dépend de ses voisins.

### Matrices de Convolution (Kernel)

Une matrice de convolution (ou noyau) est une petite matrice (généralement $3 \times 3$ ou $5 \times 5$) qui définit les poids à appliquer aux pixels voisins.

Pour un noyau $K$ de taille $N \times N$ (avec $k = \lfloor N/2 \rfloor$), la valeur d'un canal $C$ au pixel $(x, y)$ est calculée ainsi :

$$
C_{\text{out}}(x,y) \;=\; \sum_{i=-k}^{k}\sum_{j=-k}^{k} C_{\text{in}}(x+j,\,y+i)\;\cdot\;K(i+k,\,j+k)
$$

Si la somme des poids du noyau est différente de 0 et 1, le résultat est normalisé (divisé par la somme des poids) pour conserver la luminosité globale.

### Gestion des bords

Lorsqu'un pixel est au bord de l'image, ses voisins peuvent être hors limites. L'implémentation choisie utilise la technique du **clamping** (ou extension) : on répète la valeur du pixel de bord le plus proche pour les coordonnées hors limites.

### Problématique de la parallélisation

Contrairement aux filtres simples, on ne peut pas modifier l'image "in-place". Si un thread modifie un pixel $(x, y)$, le calcul du pixel voisin $(x+1, y)$ (qui utilise $(x, y)$ comme entrée) serait faussé car il utiliserait la nouvelle valeur au lieu de l'ancienne.

**Solution implémentée :**
L'utilisation d'une **copie de référence** de l'image est indispensable.

1.  Avant de lancer les threads, le worker effectue une copie complète de l'image en mémoire (`memcpy`).
2.  Cette copie sert de **lecture seule** (source `ref_img` dans `apply_convolution`).
3.  Les threads écrivent le résultat dans l'image originale (destination `img`).

Cette approche garantit que tous les calculs sont basés sur l'état initial de l'image, assurant un résultat déterministe et correct, quel que soit l'ordre d'exécution des threads.

# Client

Le client a pour rôle d'analyser les arguments de la ligne de commande pour construire une requête, de l'envoyer au serveur, et de récupérer l'image traitée.

## Analyse des arguments

Utilise `process_options_to_request` (généré via les macros) pour valider l'entrée, la sortie et le filtre choisi.

## Préparation de la communication

- Crée un tube nommé (FIFO) unique pour la réponse, basé sur son PID.
- Ouvre les sémaphores partagés.
- Projette le segment de mémoire partagée contenant la file de requêtes.

## Envoi de la requête

- Attend qu'une place soit libre dans la file (`P(mutex_empty)`).
- Verrouille l'accès en écriture (`P(mutex_write)`).
- Écrit la structure `filter_request_t` (contenant le PID, le chemin du fichier d'entrée, et le filtre) dans le tampon circulaire.
- Met à jour l'index d'écriture de manière circulaire.
- Déverrouille l'écriture (`V(mutex_write)`) et signale qu'une requête est disponible (`V(mutex_full)`).

## Réception

- Ouvre son tube nommé en lecture.
- Attend le code de retour du serveur (succès ou erreur) via le tube de réponse.
- Si succès, lit les données de l'image depuis le tube et les écrit dans le fichier de sortie.

## Nettoyage

Supprime le tube nommé et ferme les ressources.

# Serveur

Le serveur est un démon qui traite les requêtes des clients de manière concurrente.

## Initialisation et Démonisation

Au démarrage, le serveur :

1.  Charge sa configuration (par défaut ou depuis un fichier).
2.  Passe en mode démon (double `fork`, `setsid`, fermeture des descripteurs standards).
3.  Crée et initialise les ressources (mémoire partagée pour le tampon circulaire, sémaphores).
4.  Installe les gestionnaires de signaux :
    - `SIGTERM` : Arrêt propre (nettoyage des IPC).
    - `SIGCHLD` : Récupération des processus fils terminés (zombies).
    - `SIGHUP` : Rechargement de la configuration à chaud.

## Traitement des requêtes

Le serveur exécute une boucle infinie tant qu'il ne recoit pas un signal `SIGTERM` :

1.  Attend qu'une requête soit disponible (`P(mutex_full)`).
2.  Gère la limitation du nombre de processus workers via un sémaphore interne (`P(g_mutex_worker_count)`).
3.  Lit la requête depuis le tampon circulaire.
4.  Signale qu'une place est libre (`V(mutex_empty)`).
5.  Crée un processus fils (`fork`) pour traiter la requête.

## Worker (Processus fils)

Chaque worker :

1.  Lit l'image source spécifiée dans la requête.
2.  Applique le filtre demandé (identifié par l'enum `filter_t`).
3.  Ouvre le tube nommé du client (`/tmp/fifo_rep_<PID>`).
4.  Envoie le code de statut (0 pour succès).
5.  Envoie les données de l'image modifiée.
6.  Se termine.

## File d'attente des requêtes

La file d'attente est un tampon circulaire stocké en mémoire partagée. Elle permet de stocker plusieurs requêtes (`REQUEST_FIFO_SIZE`) en attente de traitement. L'accès concurrent est régulé par trois sémaphores nommés :

- `mutex_empty` : Compte le nombre de places libres.
- `mutex_full` : Compte le nombre de requêtes en attente.
- `mutex_write` : Assure l'exclusion mutuelle pour l'accès aux index du tampon.

## Tube de retour client

Pour renvoyer l'image traitée, le serveur utilise un tube nommé créé par le client. Le chemin de ce tube est déduit du PID du client (transmis dans la requête). Ce mécanisme permet un système de retour bloquant, assurant que le client attend la fin du traitement.
