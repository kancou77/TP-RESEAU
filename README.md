# TP Réseau — Relais de messages TCP et UDP en C

Deux serveurs écrits en C pour étudier le passage d’un message entre plusieurs machines, en combinant des communications **TCP** et **UDP**.

**C · Sockets IPv4 · TCP · UDP · Programmation réseau**

Projet réalisé par **OUBIHI Wael** et **THIAM Adama**.

## Scénario du TP

```text
c1 ── TCP ──▶ s1 ── UDP ──▶ s2 ── UDP ──▶ s3
 ▲                                             │
 └────────────────── TCP ───────────────────────┘
```

Chaque relais ajoute une marque au message. Dans le scénario décrit, le texte `Bonjour` devient `Bonjour TCPs1 UDPs2 UDPs3` avant son retour au client. Le retour de `s3` vers `c1` utilise **TCP**, conformément au code de `s3.c`.

## Contenu disponible

| Fichier | Rôle |
| --- | --- |
| [s1.c](s1.c) | Accepter un client TCP sur le port 1234, ajouter `TCPs1`, puis transmettre le message en UDP à s2 sur le port 2223. |
| [s3.c](s3.c) | Recevoir le message en UDP sur le port 3456, ajouter `UDPs3`, puis attendre une connexion TCP sur le port 3456 pour renvoyer le résultat. |

**Le dépôt contient les serveurs `s1` et `s3`. Les programmes `s2` et `c1` ne sont pas inclus : le scénario complet nécessite ces deux composants externes.** Chaque serveur traite un échange puis termine.

## Compilation

Prérequis : **Git** et un compilateur C tel que **GCC**, dans un environnement disposant de l’API sockets POSIX.

```sh
git clone https://github.com/kancou77/TP-RESEAU.git
cd TP-RESEAU
gcc -Wall -Wextra s1.c -o s1
gcc -Wall -Wextra s3.c -o s3
```

Les exécutables obtenus se lancent sans argument :

```sh
# Dans deux terminaux distincts
./s1
./s3
```

## Configuration du scénario

- `s1` écoute en TCP sur toutes les interfaces IPv4 (`0.0.0.0:1234`).
- Dans `s1.c`, la constante `ADDR_UDP` désigne la machine exécutant `s2`. Son adresse doit correspondre à l’environnement du TP ; le port de destination est défini par `PORT_UDP` (2223).
- `s2`, fourni séparément, doit transmettre le message à la machine exécutant `s3`, en UDP sur le port 3456.
- `s3` reçoit d’abord le datagramme, puis ouvre son serveur TCP sur le port 3456. Le client de retour doit attendre le message **« Attente de connexion »** de `s3` avant de s’y connecter.

Pour reproduire la chaîne, lancer les récepteurs `s1`, `s2` et `s3` avant l’envoi initial depuis `c1`. Le client doit gérer les deux étapes TCP : envoi à `s1`, puis récupération auprès de `s3`.

## Notions mises en pratique

Création de sockets, adressage IPv4, conversion des ports avec `htons`, cycle serveur TCP (`bind`, `listen`, `accept`), échanges UDP (`sendto`, `recvfrom`), manipulation de tampons et gestion des erreurs système.
