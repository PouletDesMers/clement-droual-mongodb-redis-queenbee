# QueenBee – Environnement MongoDB & Redis

Environnement Docker utilisé dans le cadre de la formation MongoDB et Redis – Projet QueenBee.

## 1. Prérequis

- Docker
- Docker Compose

Vérifier les installations :

```bash
docker --version
docker compose version
```

## 2. Démarrer les services

Depuis le répertoire du projet, exécuter :

```bash
docker compose up -d
```

Cette commande démarre les deux services :

- MongoDB : base de données documentaire.
- Redis : système de stockage en mémoire.

## 3. Vérifier les conteneurs

```bash
docker compose ps
```

Les deux conteneurs doivent être à l'état `Up`.

## 4. Accéder à MongoDB

Ouvrir le shell MongoDB :

```bash
docker exec -it queenbee-mongodb mongosh
```

Quelques commandes de vérification :

```javascript
// Afficher la version
db.version()

// Créer ou sélectionner la base de données
use queenbee

// Créer une collection
db.createCollection("hives")

// Afficher les collections
show collections

// Quitter MongoDB
exit
```

**Accès MongoDB :**

- Conteneur : `queenbee-mongodb`
- Port : `27017`
- Base de données de travail : `queenbee`

## 5. Accéder à Redis

Ouvrir le terminal Redis :

```bash
docker exec -it queenbee-redis redis-cli
```

Tester la connexion :

```redis
PING
```

Résultat attendu :

```text
PONG
```

Tester l'écriture et la lecture :

```redis
SET formation "MongoDB et Redis"
GET formation
```

Supprimer la clé de test :

```redis
DEL formation
```

Quitter Redis :

```redis
EXIT
```

**Accès Redis :**

- Conteneur : `queenbee-redis`
- Port : `6379`

## 6. Consulter les logs

Logs MongoDB :

```bash
docker compose logs -f mongodb
```

Logs Redis :

```bash
docker compose logs -f redis
```

## 7. Arrêter et redémarrer les services

Arrêter les conteneurs sans supprimer les données :

```bash
docker compose stop
```

Redémarrer les conteneurs :

```bash
docker compose start
```

Arrêter et supprimer les conteneurs :

```bash
docker compose down
```

**Attention :** ne pas utiliser `docker compose down -v` sauf si vous souhaitez supprimer également les volumes et donc les données persistantes.

---

*Formation MongoDB & Redis – Cas pratique QueenBee*
