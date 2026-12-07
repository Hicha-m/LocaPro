# Rapport · Projet TP dirigé LocaPro

**Étudiant :** <login>

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | {'locations confirmées (10 unités, 50 clients)': 10,
 "table large : colonnes d'attributs": 18,
 'table large : cases vides (%)': 82.1,
 'recherche à 3 critères, table large (ms)': 10.12,
 'recherche à 3 critères, EAV (ms)': 14.57,
 'jointures en EAV pour 3 critères': 3} | Notre table est sparse ce qui rend la recherche plus lente ou complexe, car la base de données doit parcourir de nombreuses valeurs NULL ou effectuer des jointures lourdes en EAV. | Pour s'affranchir du schéma rigide relationelle et stocker des documents semi-structurés natifs sans NULL |
| 2 | MongoDB | {'location naïve : locations confirmées pour 10 unités': 50,
 'location atomique : locations confirmées pour 10 unités': 10,
 "lecture d'une fiche, 1 client, p95 (ms)": 2.76,
 "lecture d'une fiche, 16 clients, p95 (ms)": 7.822,
 "lecture d'une fiche, 16 clients, débit (par s)": 3685} | Augmentation de la latence (p95) sous forte concurrence et requêtes redondantes | Pour des données lues en boucle on met en place un système de cache pour éviter de solliciter la base de données pour rien.|
| 3 | Redis | {'fiche depuis MongoDB, 16 clients, p95 (ms)': 9.541,
 'fiche depuis le cache, 16 clients, p95 (ms)': 4.433,
 'fiche depuis MongoDB, 16 clients, débit (par s)': 3103,
 'fiche depuis le cache, 16 clients, débit (par s)': 7444,
 "durée d'affichage d'un tarif périmé (s), cache de 10 s": 10.0,
 'octets par événement dans Redis': 38,
 "un an d'historique en mémoire (Go)": 413} | il est rapide, mais en contre partie il consomme de la ram. elle est volatile en cas de panne et la consommation est conséquente. | Besoin d'un stockage persistant sur disque, peu coûteux |
| 4 | Cassandra | {"débit d'écriture (événements par seconde)": 1191,
 "20 dernières pages d'un client (ms)": 5.996,
 'requête hors clé avec ALLOW FILTERING (ms)': 91.672,
 'lecture ONE, 3 nœuds en service': 'répond (6.799 ms)',
 'lecture QUORUM, 3 nœuds en service': 'répond (12.569 ms)',
 'lecture ALL, 3 nœuds en service': 'répond (9.871 ms)',
 'lecture ONE, 2 nœuds en service': 'répond (6.977 ms)',
 'lecture QUORUM, 2 nœuds en service': 'ÉCHEC (NoHostAvailable)',
 'lecture ALL, 2 nœuds en service': 'ÉCHEC (NoHostAvailable)'} | pour une requete hors clé cela passe de 6.0 ms à 91.672ms. sans jointure. | Besoin de parcourir des relations complexes multi-sauts sans dupliquer les tables |
| 5 | Neo4j | {'« ponceuse pour la terrasse » : équipements pour la terrasse parmi 50 trouvés par le nom': 21,
 'équipements pour la terrasse introuvables par le nom': 337,
 '2 sauts, Cypher (ms)': 13.301,
 '2 sauts, SQL (ms)': 230.861,
 '3 sauts, Cypher (ms)': 88.842,
 '3 sauts, SQL (ms)': 6153.682} | Incapable de relier des équipements sans historique commun ni mots-clés identiques | Besoin de recherche par similarité sémantique |
| 6 | pgvector | | Aveugle aux références exactes et index approximatif | En ayant plusieurs base de données spécialisées, on peut déléguer les efforts et réduire la latence sur la base principale. |
| 7 | Assemblage | | | |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) :

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?
- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?

Il faut vérifier la condition R + W > N tel que R+W>3 on a pour (R,W) l'ensemble

{
(1,3), 
(2,2),
(2,3),
(3,1),
(3,2),
(3,3)
}

1 : One, 2: QUORUM, 3: ALL


QUORUM exige N/2 + 1 disponible soit 3/2 + 1 = 2, si un noeud tombe en panne Cassandra accepte la requete. je ne sais pas pourquoi cela a échoué dans mon test..
ALL exige la réponse de tous les réplicas, si un noeud tombe en panne Cassandra refuse la requete.

## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?
- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?
- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?
- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?


## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | | | | |
| Catalogue des équipements | | | | |
| Panier | | | | |
| Cache des fiches, équipements les plus loués | | | | |
| Historique de navigation | | | | |
| Recommandations | | | | |
| Recherche (mots et sens) | | | | |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**
