# Manuel Utilisateur - Système de Filtres BMP

## Table des matières

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Configuration du serveur](#configuration-du-serveur)
4. [Démarrage du serveur](#démarrage-du-serveur)
5. [Utilisation du client](#utilisation-du-client)
6. [Filtres disponibles](#filtres-disponibles)
7. [Gestion du serveur daemon](#gestion-du-serveur-daemon)
8. [Dépannage](#dépannage)

---

## Introduction

Cette application permet d'appliquer différents filtres sur des images au format BMP. Elle fonctionne selon une architecture client-serveur :

- **Le serveur** traite les requêtes de filtrage en arrière-plan
- **Le client** envoie les demandes de traitement d'images au serveur

Le serveur peut fonctionner en mode **foreground** (premier plan) ou en mode **daemon** (arrière-plan).

---

## Installation

### Compilation

Pour compiler l'ensemble du projet (serveur et client) :

```bash
make
```

Pour compiler uniquement le serveur :

```bash
make server
```

Pour compiler uniquement le client :

```bash
make client
```

### Nettoyage

Pour nettoyer les fichiers de compilation :

```bash
make clean
```

Pour un nettoyage complet :

```bash
make distclean
```

---

## Configuration du serveur

### Fichier de configuration

Le serveur peut être configuré via un fichier de configuration qui permet de définir les paramètres de performance. Le serveur recherche le fichier de configuration dans l'ordre suivant :

1. **Fichier local** : `./bmp_server.conf` (dans le répertoire courant)
2. **Fichier système** : `/etc/bmp_server.conf` (configuration globale)

Si aucun fichier n'est trouvé, le serveur utilise les valeurs par défaut.

### Emplacement du fichier

Vous pouvez placer le fichier de configuration à deux endroits :

**Option 1 : Configuration locale**

```bash
./bmp_server.conf
```

Créez ce fichier dans le même répertoire que l'exécutable du serveur.

**Option 2 : Configuration système**

```bash
/etc/bmp_server.conf
```

Nécessite les droits administrateur pour créer/modifier ce fichier.

### Format du fichier de configuration

Le fichier de configuration utilise un format simple `clé=valeur`. Voici un exemple complet :

```ini
# Configuration du serveur BMP
# Les lignes commençant par # ou ; sont des commentaires

# Nombre maximum de processus workers simultanés
# Valeur par défaut : 10
# Plage autorisée : 1-100
max_workers=10

# Nombre minimum de threads pour le traitement d'images
# Valeur par défaut : 4
# Plage autorisée : 1-32
min_threads=4

# Nombre maximum de threads pour le traitement d'images
# Valeur par défaut : 8
# Plage autorisée : 1-32
# Note : min_threads doit être ≤ max_threads
max_threads=8
```

### Paramètres de configuration

| Paramètre     | Description                                                                    | Par défaut | Plage valide |
| ------------- | ------------------------------------------------------------------------------ | ---------- | ------------ |
| `max_workers` | Nombre maximal de processus workers pouvant traiter des requêtes simultanément | 10         | 1-100        |
| `min_threads` | Nombre minimal de threads utilisés pour traiter une petite image               | 4          | 1-32         |
| `max_threads` | Nombre maximal de threads utilisés pour traiter une grande image               | 8          | 1-32         |

**Note importante :** Le nombre de threads utilisé pour traiter une image est calculé dynamiquement en fonction de la taille du fichier, entre `min_threads` et `max_threads`.

### Rechargement de la configuration

Pour recharger la configuration sans arrêter le serveur (mode daemon uniquement) :

```bash
kill -SIGHUP (cat /tmp/bmp_server.pid)
```

Le serveur lira à nouveau le fichier de configuration et appliquera les nouveaux paramètres. Les logs indiqueront si le rechargement a réussi.

### Validation de la configuration

Le serveur valide automatiquement la configuration au démarrage et lors du rechargement. En cas d'erreur :

- Les messages d'erreur sont affichés dans les logs
- Le serveur conserve la configuration précédente (lors d'un rechargement)
- Le serveur utilise les valeurs par défaut (au démarrage si la configuration est invalide)

---

## Démarrage du serveur

### Mode Foreground (premier plan)

Pour lancer le serveur au premier plan (affichage des logs dans le terminal) :

```bash
./server/build/server -f
```

Dans ce mode, le serveur s'exécute dans le terminal actuel et affiche les logs en temps réel. Vous pouvez l'arrêter avec `Ctrl+C`.

### Mode Daemon (arrière-plan)

Pour lancer le serveur en arrière-plan :

```bash
./server/build/server
```

Le serveur s'exécute alors en tant que service système et continue de fonctionner même après la fermeture du terminal.

---

## Utilisation du client

### Syntaxe de base

```bash
./client/build/client_bmp <input> <output> -<filtre>
```

**Arguments obligatoires :**

- `<input>` : Chemin absolu vers l'image BMP d'entrée (relatif à la racine du système)
- `<output>` : Chemin vers l'image BMP de sortie (relatif au répertoire de travail actuel)
- `-<filtre>` : Code du filtre à appliquer (voir la liste ci-dessous)

**Options :**

- `-h, --help` : Afficher l'aide et la liste des filtres disponibles

### Exemple d'utilisation

Appliquer un filtre noir et blanc :

```bash
./client/build/client_bmp /home/user/images/photo.bmp output.bmp -bw
```

### Points importants

⚠️ **Chemin d'entrée** : Le fichier d'entrée doit être spécifié avec un **chemin absolu** (commençant par `/`)

📁 **Chemin de sortie** : Le fichier de sortie peut être spécifié avec un chemin relatif au répertoire courant

✅ **Vérifications** :

- Le serveur doit être démarré **avant** d'utiliser le client
- Le fichier d'entrée doit exister et être au format BMP valide
- Vous devez avoir les droits d'écriture dans le répertoire de sortie

### Afficher l'aide

Pour voir la liste complète des filtres et leur description :

```bash
./client/build/client_bmp -h
```

ou

```bash
./client/build/client_bmp --help
```

**Note importante :** Si le serveur n'est pas lancé, vous obtiendrez un message d'erreur indiquant que le serveur n'est pas en cours d'exécution.

---

## Filtres disponibles

### Filtres de couleur

| Code   | Nom complet       | Description                    |
| ------ | ----------------- | ------------------------------ |
| `-id`  | `--identity`      | Aucun filtre (image identique) |
| `-bw`  | `--blackAndWhite` | Noir et blanc                  |
| `-r`   | `--red`           | Ne conserve que le canal rouge |
| `-g`   | `--green`         | Ne conserve que le canal vert  |
| `-b`   | `--blue`          | Ne conserve que le canal bleu  |
| `-c`   | `--cyan`          | Cyan (bleu + vert)             |
| `-m`   | `--magenta`       | Magenta (rouge + bleu)         |
| `-y`   | `--yellow`        | Jaune (rouge + vert)           |
| `-sep` | `--sepia`         | Effet sépia (vintage)          |
| `-inv` | `--invert`        | Inverse les couleurs (négatif) |

### Filtres de flou

| Code   | Nom complet           | Description                   |
| ------ | --------------------- | ----------------------------- |
| `-bl`  | `--blur`              | Flou en boîte 3x3 simple      |
| `-gb`  | `--gaussian-blur`     | Flou gaussien 3x3 (plus doux) |
| `-gb5` | `--gaussian-blur-5x5` | Flou gaussien 5x5 (très fort) |

### Filtres de netteté

| Code   | Nom complet         | Description          |
| ------ | ------------------- | -------------------- |
| `-sh`  | `--sharpen`         | Accentuation modérée |
| `-shi` | `--sharpen-intense` | Accentuation forte   |

### Détection de contours

| Code   | Nom complet          | Description                    |
| ------ | -------------------- | ------------------------------ |
| `-ed`  | `--edge-detect`      | Détection de contours générale |
| `-soh` | `--sobel-horizontal` | Contours horizontaux (Sobel)   |
| `-sov` | `--sobel-vertical`   | Contours verticaux (Sobel)     |
| `-lap` | `--laplacian`        | Détection Laplacienne          |

### Effets 3D

| Code   | Nom complet        | Description      |
| ------ | ------------------ | ---------------- |
| `-em`  | `--emboss`         | Embossage modéré |
| `-emi` | `--emboss-intense` | Embossage fort   |

### Flous de mouvement

| Code   | Nom complet                | Description     |
| ------ | -------------------------- | --------------- |
| `-mb`  | `--motion-blur`            | Flou diagonal   |
| `-mbh` | `--motion-blur-horizontal` | Flou horizontal |
| `-mbv` | `--motion-blur-vertical`   | Flou vertical   |

### Effets artistiques

| Code   | Nom complet      | Description                    |
| ------ | ---------------- | ------------------------------ |
| `-oil` | `--oil-painting` | Effet peinture à l'huile (5x5) |
| `-ch`  | `--crosshatch`   | Effet hachures croisées        |

---

## Gestion du serveur daemon

### Consultation des logs

Pour voir tous les logs du serveur :

```bash
journalctl -t bmp_server
```

Pour voir les logs en temps réel :

```bash
journalctl -t bmp_server -f
```

Pour ne voir que les erreurs :

```bash
journalctl -t bmp_server -p err
```

### Arrêt du serveur

Arrêt propre (recommandé) :

```bash
kill -SIGINT (cat /tmp/bmp_server.pid)
```

ou

```bash
kill -SIGTERM (cat /tmp/bmp_server.pid)
```

Arrêt forcé (non recommandé, utiliser uniquement si le serveur ne répond pas) :

```bash
kill -9 (cat /tmp/bmp_server.pid)
```

### Rechargement de la configuration

Pour recharger le fichier de configuration sans arrêter le serveur :

```bash
kill -SIGHUP (cat /tmp/bmp_server.pid)
```

---

## Dépannage

### Le client indique que le serveur n'est pas lancé

**Problème :** Message d'erreur "Server is not running"

**Solution :** Démarrez le serveur avec `./server/build/server` ou `./server/build/server -f`

---

## Notes importantes

- ⚠️ Seul le format **BMP** 24 bits est supporté pour les images
- 📁 Le chemin d'entrée doit être **absolu** (ex: `/home/user/image.bmp`)
- 📝 Le chemin de sortie peut être relatif au répertoire courant

---
