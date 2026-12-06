# TP3 — Une application multi-services avec Docker Compose

**Auteur :** Zobo Yvann Junior
**Formation :** Licence 3 Science informatique, spécialité Base de données et Génie logiciel — UFR Mathématiques et Informatique de Cocody
**Compte GitHub :** [yvannjr](https://github.com/yvannjr)
**Date :** 6 décembre 2026
**Travail :** individuel

Ce dépôt contient le TP3 du cours d'Introduction au Cloud Computing : une application composée de trois services (API Flask, base PostgreSQL, stockage objet MinIO) décrite et lancée avec Docker Compose. Le compte rendu suit les parties 0 à 4 du sujet.

## Sommaire

1. Objectifs
2. Environnement technique
3. Préparation (partie 0)
4. Description et lancement de l'application (partie 1)
5. Persistance des données (partie 2)
6. API branchée sur la base et le stockage (partie 3)
7. Gestion des secrets (partie 4)
8. Difficultés et remarques
9. Conclusion
10. Annexe — Sorties du terminal

## 1. Objectifs

- Décrire une application multi-services dans un fichier `docker-compose.yml`.
- Comprendre le réseau créé par Compose et la résolution des noms de services.
- Démontrer la persistance des données avec les volumes (`down` et `down -v`).
- Brancher une API sur une base de données relationnelle et un stockage objet compatible S3.
- Sortir les mots de passe du dépôt Git avec un fichier `.env`.

## 2. Environnement technique

| Élément | Valeur |
|---|---|
| Système | Ubuntu 24.04 LTS sous WSL2 (utilisateur `etudiant`) |
| Docker | 29.1.3 |
| Docker Compose | 2.40.3 |
| Base de données | PostgreSQL 17 (`postgres:17`) |
| Stockage objet | MinIO (`cgr.dev/chainguard/minio:latest`) |
| API | Flask 3, `psycopg` 3, `boto3`, image `python:3.12-slim` |

Architecture : trois services sur un réseau Compose privé (`tp3_default`).

| Service | Rôle | Port publié | Volume |
|---|---|---|---|
| `api` | API Flask, construite depuis `./api` | 5000 | aucun |
| `db` | PostgreSQL 17, healthcheck `pg_isready` | aucun | `db-data` |
| `minio` | Stockage objet, console web | 9001 | `minio-data` |

> **Remarque :** la machine virtuelle VirtualBox `ubuntu-srv2` est restée figée au démarrage à cause de l'hyperviseur Windows (voir la section 8). Le TP a donc été réalisé dans Ubuntu 24.04 sous WSL2, avec les mêmes commandes.

## 3. Préparation (partie 0)

```bash
docker rm -f $(docker ps -aq) 2>/dev/null
mkdir -p ~/tp3 && cp -r ~/api ~/tp3/api && cd ~/tp3
docker pull postgres:17
docker pull cgr.dev/chainguard/minio:latest
docker images
```

Le dossier `~/api` provient du TP précédent (API Flask minimale avec les routes `/` et `/sante`, un `Dockerfile` et un `.dockerignore`). Les deux images sont téléchargées.

## 4. Description et lancement de l'application (partie 1)

Le fichier `docker-compose.yml` déclare les trois services et les deux volumes. Il a été vérifié et lancé ainsi :

```bash
docker compose config -q
docker compose up -d --build
docker compose ps
docker compose logs --tail 5 minio
curl -s http://localhost:5000
```

Résultat : les trois conteneurs démarrent, la base passe à l'état `healthy`, et l'API répond avec le nom du binôme (ici mon nom) et le nom du conteneur.

Exploration du réseau :

```bash
docker network ls | grep tp3
docker network inspect tp3_default --format '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}'
docker compose exec api python -c "import socket; print(socket.gethostbyname('db'), socket.gethostbyname('minio'))"
nc -zv localhost 5432
docker compose exec db psql -P pager=off -U app -d app -c "SELECT version();"
```

Adresses observées sur `tp3_default` :

| Conteneur | Adresse IP |
|---|---|
| `tp3-db-1` | 172.18.0.2 |
| `tp3-minio-1` | 172.18.0.3 |
| `tp3-api-1` | 172.18.0.4 |

La console MinIO est accessible depuis le navigateur de l'hôte sur `http://127.0.0.1:9001`.

![Connexion à la console MinIO](assets/minio-connexion.png)

![Console MinIO, aucun bucket au départ](assets/minio-console-vide.png)

**Q1. Quels sont les noms des trois conteneurs ? D'où vient le préfixe `tp3` ?**
Les conteneurs sont `tp3-api-1`, `tp3-db-1` et `tp3-minio-1`. Le préfixe `tp3` est le nom du projet Compose, pris par défaut sur le nom du dossier (`~/tp3`). Le `-1` est le numéro d'instance du service.

**Q2. Quelles adresses IP ont les services ? À quelle adresse `db` se résout-il depuis l'API ?**
Voir le tableau ci-dessus. Depuis l'API, `db` se résout en `172.18.0.2` et `minio` en `172.18.0.3`. C'est le DNS interne de Docker qui traduit le nom du service en adresse du conteneur.

**Q3. Le port 5432 est-il joignable depuis la machine ? Pourquoi ? Est-ce un bon choix ?**
Non : `nc -zv localhost 5432` répond « Connection refused ». Le fichier Compose ne publie pas ce port, donc la base n'est joignable que depuis le réseau Compose. C'est un bon choix de sécurité, car la base n'est pas exposée. C'est l'équivalent d'un sous-réseau privé dans le cloud : la base n'est accessible que par les serveurs applicatifs, pas depuis Internet.

**Q4. À quoi servent le healthcheck de `db` et `service_healthy` ?**
Le healthcheck exécute `pg_isready` toutes les 5 secondes pour savoir si PostgreSQL accepte les connexions. `condition: service_healthy` fait attendre l'API jusqu'à ce que la base soit prête. Sans eux, l'API pourrait démarrer avant la base et échouer à se connecter.

## 5. Persistance des données (partie 2)

```bash
docker compose exec db psql -P pager=off -U app -d app -c "CREATE TABLE test (msg TEXT); INSERT INTO test VALUES ('bonjour TP3');"
docker compose exec db psql -P pager=off -U app -d app -c "SELECT * FROM test;"
docker compose down
docker compose ps -a
docker volume ls | grep tp3
docker compose up -d
docker compose exec db psql -P pager=off -U app -d app -c "SELECT * FROM test;"
docker volume inspect tp3_db-data --format '{{.Mountpoint}}'
sudo du -sh $(docker volume inspect tp3_db-data --format '{{.Mountpoint}}')
docker compose down -v
docker compose up -d
docker compose exec db psql -P pager=off -U app -d app -c "SELECT * FROM test;"
```

> **Observation :** après `docker compose down`, la ligne `bonjour TP3` est toujours présente. Après `docker compose down -v`, la requête échoue avec `relation "test" does not exist` : les volumes ont été supprimés avec leurs données.

**Q1. Que deviennent les conteneurs, le réseau, les volumes et la ligne ?**

| | `docker compose down` | `docker compose down -v` |
|---|---|---|
| Conteneurs | supprimés | supprimés |
| Réseau `tp3_default` | supprimé | supprimé |
| Volumes | conservés | supprimés |
| Ligne `bonjour TP3` | conservée | perdue |

**Q2. Où se trouvent physiquement les données de PostgreSQL ? Quel est l'équivalent cloud ?**
Elles sont dans `/var/lib/docker/volumes/tp3_db-data/_data` sur la machine hôte (environ 47 Mo mesurés avec `du`). L'équivalent cloud d'un volume attaché à un serveur est le stockage bloc (par exemple Amazon EBS).

**Q3. Pourquoi ne jamais lancer `down -v` en production sans sauvegarde ?**
Parce que la commande supprime définitivement les données de la base, sans retour possible. En production, ce serait la perte de toutes les données.

## 6. API branchée sur la base et le stockage (partie 3)

La version 2.0 de l'API garde le fichier dans le bucket MinIO et sa description (nom, clé, taille, date) dans PostgreSQL. Elle crée la table et le bucket au démarrage.

| Méthode et route | Rôle |
|---|---|
| `GET /` | Informations sur l'API (version 2.0) |
| `GET /sante` | Vérifie la base et le stockage |
| `POST /fichiers` | Reçoit un fichier, l'écrit dans le bucket, enregistre sa clé en base |
| `GET /fichiers` | Liste les fichiers déposés, depuis la base |
| `GET /fichiers/<id>` | Renvoie le contenu du fichier, lu dans le bucket |

```bash
docker compose up -d --build api
docker compose logs api | head -n 5
curl -s http://localhost:5000
curl -s http://localhost:5000/sante
echo "Relevé de notes fictif" > releve.txt
curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
curl -s -F "fichier=@/etc/hostname" http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers/1
curl -s -F "autre=@releve.txt" http://localhost:5000/fichiers
docker compose exec db psql -P pager=off -U app -d app -c "SELECT id, nom, cle, taille FROM fichiers;"
curl -s -F "fichier=@/mnt/c/Users/HP/Pictures/Planning_ALX_AICE-6.png" http://localhost:5000/fichiers
```

> **Observation :** les logs affichent `Base et stockage prêts`, et `/sante` répond `{"base":"ok","stockage":"ok"}`. Trois fichiers sont déposés (identifiants 1, 2 et 3). L'erreur volontaire renvoie `{"erreur":"champ 'fichier' manquant"}`. L'image déposée est affichée par `http://127.0.0.1:5000/fichiers/3`, et le bucket `fichiers` apparaît dans la console MinIO.

L'image déposée, relue depuis le bucket par l'API (`GET /fichiers/3`) :

![Image servie par l'API](assets/api-image.png)

Le bucket `fichiers` dans la console MinIO contient bien les trois objets :

![Bucket fichiers dans MinIO](assets/minio-bucket.png)

**Q1. Pourquoi ajouter un identifiant aléatoire (`uuid4`) devant le nom du fichier ?**
Il rend chaque clé unique dans le bucket. Sans lui, deux étudiants qui déposeraient chacun `photo.jpg` auraient la même clé : le second fichier écraserait le premier, et la base contiendrait deux lignes pointant vers un seul objet.

**Q2. Que trouve-t-on dans PostgreSQL et dans MinIO pour un même fichier ? Pourquoi ne pas stocker le fichier dans la base ?**
PostgreSQL contient les métadonnées (id, nom, clé, taille, date). MinIO contient le contenu du fichier, sous forme d'objet. On ne stocke pas le fichier dans la base car elle grossit vite, les sauvegardes deviennent lourdes, et le stockage objet est moins cher et conçu pour les gros fichiers.

**Q3. Que changer pour utiliser Amazon S3 au lieu de MinIO ?**
Dans le code : `endpoint_url` (à retirer ou à remplacer par l'adresse S3 de la région) et `region_name` (la vraie région). Dans le fichier Compose : `S3_ENDPOINT`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` et `S3_BUCKET` (nom unique) prennent les valeurs d'AWS, et le service `minio` disparaît. MinIO étant compatible avec l'API S3, le reste du code ne change pas.

**Q4. Pourquoi l'API attend-elle la base et le stockage au démarrage, même avec `depends_on` ?**
`depends_on` attend seulement que le conteneur MinIO soit démarré, pas qu'il accepte des requêtes, et le bucket n'existe pas encore. La fonction `initialiser()` réessaie donc 30 fois, toutes les 2 secondes, avant de créer la table et le bucket.

## 7. Gestion des secrets (partie 4)

Les mots de passe écrits dans `docker-compose.yml` finiraient sur GitHub. Ils sont déplacés dans un fichier `.env`, lu automatiquement par Compose et jamais versionné.

```bash
cat > .env <<'EOF'
POSTGRES_PASSWORD=...
MINIO_ROOT_PASSWORD=...
EOF
chmod 600 .env
echo ".env" >> .gitignore
sed -i 's/app_mdp/${POSTGRES_PASSWORD}/g; s/tp3-secret-123/${MINIO_ROOT_PASSWORD}/g' docker-compose.yml
grep -n 'PASSWORD\|SECRET\|DATABASE_URL' docker-compose.yml
docker compose config | grep -n 'PASSWORD\|SECRET'
docker compose up -d && curl -s http://localhost:5000/sante
docker compose down
docker volume ls | grep tp3
```

> **Attention :** le fichier `.env` reprend les mêmes valeurs qu'avant, car PostgreSQL ne lit `POSTGRES_PASSWORD` qu'à la toute première création du volume. Changer ensuite le mot de passe ne modifie pas celui de la base. Les valeurs réelles ne sont pas publiées dans ce dépôt.

Après `docker compose down`, les volumes `tp3_db-data` et `tp3_minio-data` sont conservés pour la séance 6.

**Q1. Que montre `docker compose config` à la place de `${POSTGRES_PASSWORD}` ? Le secret a-t-il disparu de la machine ?**
La commande affiche la vraie valeur du mot de passe. Le secret a disparu seulement du dépôt Git, pas de la machine : il reste dans `.env` et dans les variables d'environnement des conteneurs.

**Q2. Deux solutions plus sûres qu'un fichier `.env` dans le cloud ?**
Un gestionnaire de secrets managé (AWS Secrets Manager, Azure Key Vault, Google Secret Manager), et les rôles IAM ou identités managées, qui évitent de stocker un mot de passe.

## 8. Difficultés et remarques

- **Machine virtuelle VirtualBox figée au démarrage.** La VM `ubuntu-srv2` restait bloquée sur « Loading essential drivers ». Le journal de VirtualBox montrait `Snail execution mode is active` : VirtualBox tournait en mode dégradé parce que l'hyperviseur de Windows restait actif, même après la désactivation de l'intégrité de la mémoire et de `hypervisorlaunchtype`. Le démarrage prenait environ 20 minutes et la connexion SSH par redirection de port était refusée. J'ai donc utilisé Ubuntu 24.04 sous WSL2.
- **Lecteur de pages de `psql`.** Sans l'option `-P pager=off`, `psql` ouvre un lecteur de pages qui bloque le terminal sur `(END)` ; il faut appuyer sur `q`.
- **Chemins Windows et Linux.** La commande `curl.exe` avec un chemin `C:\...` ne fonctionne que dans PowerShell. Depuis Ubuntu, le disque Windows est accessible sous `/mnt/c/...`.
- **Avertissement Flask.** Le message `This is a development server` est normal : l'API tourne avec le serveur de développement de Flask, ce qui suffit pour ce TP mais pas pour la production.

## 9. Conclusion

Ce TP m'a permis de décrire une application complète en trois services dans un seul fichier Compose, de comprendre le réseau interne et la résolution des noms, et de démontrer la différence entre `down` et `down -v` pour la persistance. L'API v2.0 illustre la séparation entre métadonnées (PostgreSQL) et fichiers (stockage objet compatible S3), un schéma qui se transpose directement sur Amazon S3 et un service de base de données managé. Enfin, le fichier `.env` montre une première étape de gestion des secrets, à compléter par un gestionnaire de secrets dans le cloud.

## 10. Annexe — Sorties du terminal

Sorties réelles de mon terminal (valeurs de secrets masquées) :

    ### docker compose ps
    NAME          IMAGE                             COMMAND                  SERVICE   CREATED          STATUS                    PORTS
    tp3-api-1     tp3-api                           "python app.py"          api       18 seconds ago   Up 10 seconds             0.0.0.0:5000->5000/tcp, [::]:5000->5000/tcp
    tp3-db-1      postgres:17                       "docker-entrypoint.s…"   db        18 seconds ago   Up 17 seconds (healthy)   5432/tcp
    tp3-minio-1   cgr.dev/chainguard/minio:latest   "/usr/bin/minio serv…"   minio     18 seconds ago   Up 17 seconds             0.0.0.0:9001->9001/tcp, [::]:9001->9001/tcp
    
    ### reseau
    tp3-db-1 172.18.0.2/16
    tp3-api-1 172.18.0.4/16
    tp3-minio-1 172.18.0.3/16
    
    
    ### GET /
    {"binome":"Yvann-ZOBO","message":"API fil rouge","version":"2.0"}
    
    ### GET /sante
    {"base":"ok","stockage":"ok"}
    
    ### GET /fichiers
    [{"cle":"285db059445d458584a10c5bf807e5ea-releve.txt","depose_le":"2026-12-06T11:12:34.293349","id":1,"nom":"releve.txt","taille":24},{"cle":"f84e9a35092c400aa0d0adef3b179dee-hostname","depose_le":"2026-12-06T11:12:34.348455","id":2,"nom":"hostname","taille":8},{"cle":"e287803ac2634138b8c4c5b740e8c0a7-Planning_ALX_AICE-6.png","depose_le":"2026-12-06T11:19:09.958739","id":3,"nom":"Planning_ALX_AICE-6.png","taille":90553}]
    
    ### psql fichiers
     id |           nom           |                           cle                            | taille 
    ----+-------------------------+----------------------------------------------------------+--------
      1 | releve.txt              | 285db059445d458584a10c5bf807e5ea-releve.txt              |     24
      2 | hostname                | f84e9a35092c400aa0d0adef3b179dee-hostname                |      8
      3 | Planning_ALX_AICE-6.png | e287803ac2634138b8c4c5b740e8c0a7-Planning_ALX_AICE-6.png |  90553
    (3 rows)
    
    
    ### config (secrets resolus)
    20:      S3_SECRET_KEY: ***
    31:      POSTGRES_PASSWORD: ***
    55:      MINIO_ROOT_PASSWORD: ***
    
    ### volumes
    local     tp3_db-data
    local     tp3_minio-data
