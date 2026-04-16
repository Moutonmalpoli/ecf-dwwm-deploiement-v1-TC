
# MICRO API

**Auteurs : [Marcel Dubizou, Katniss Everdeen, Thibaud Clairet]**

## Description de l'application :

MICRO API est une application PHP reliée à un fichier JSON qui permet de consulter une TODO list.
Le fichier JSON contient une liste de tâches, avec un ID, un nom et un statut (En cours, à faire, terminé).

L'application lit le fichier et affiche l'ID, le nom et le statut de la tâche selon l'ID fourni dans l'URL.

Elle renvoie des logs dans la console à chaque action de l'utilisateur.
Le projet est en lecture seule, il n'est pas possible de modifier les tâches via l'API. 


## Fonctionnalités :

- Récupération de toutes les tâches (`http://localhost/`) avec ID, nom et statut
- Récupération d'une tâche spécifique par son ID (exemple : `http://localhost/?id=1` affiche la tâche avec l'ID 1)
- Logs dans la console à chaque requête
- Gestion des erreurs avec codes HTTP
- API en lecture seule (read-only)
- L'application écoute sur le port 80

## Stack Technique :
- **Backend :** PHP Version 8.x
- **Base de données :** Fichier JSON (data.json)

**Environnement d'exécution :**
- **PHP** Version 8.x ou supérieure
- **Port** : Port 80

## Installation :

### Via Docker :
- Ouvrir un terminal
- Naviguer jusqu'au répertoire de l'application (où se trouve le Dockerfile)
- Taper la commande `docker build -t micro-api .` pour générer l'image
- Taper la commande `docker run -p 80:80 micro-api` pour lancer l'application
- L'application sera accessible à l'adresse : `http://localhost/`

### Installation manuelle :
- Ouvrir un terminal
- Naviguer jusqu'au répertoire source (src)
- taper la commande `php -S localhost:80` pour lancer l'application
- L'application sera accessible à l'adresse : `http://localhost/`

### Cas d'erreurs :

- Erreur 404 : L'ID de la tâche est invalide ou introuvable
- Erreur 500 : Le fichier JSON n'existe pas ou est inaccessible