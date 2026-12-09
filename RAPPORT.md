# Rapport · Projet TP dirigé LocaPro

**Étudiant :** <hicham>

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 10 locations confirmées pour 10 unités et 50 clients concurrents; table large: 18 attributs et 82,1 % de cases vides; recherche à 3 critères: 9,424 ms en table large contre 13,888 ms en EAV. Expérience EAV (médiane, 1 à 4 critères): 3,784; 171,549; 178,503; 195,498 ms. | Le modèle large gaspille des colonnes et l'EAV ajoute des jointures. Le verrouillage des lignes de stock garantit que deux transactions ne peuvent pas réserver la même unité. | MongoDB accepte des attributs différents par document et évite de rigidifier le catalogue en colonnes fixes. |
| 2 | MongoDB | La location naïve a confirmé 48 réservations pour 10 unités; la version atomique en a confirmé 10. La mesure dédiée donne p95 3,842 ms à 1 client et 9,018 ms à 16 clients. L'expérience étendue voit le p95 doubler à partir de 16 clients (2,502 ms à 1; 8,548 ms à 16; 14,422 ms à 32). | Le p95 augmente avec la concurrence, signe d'une latence sous charge; les mesures ne relèvent ni CPU, ni I/O, ni pool de connexions et ne permettent donc pas d'identifier précisément la ressource qui sature. Les paniers restent des données éphémères. | Redis apporte un cache en mémoire et l'expiration automatique des données temporaires. |
| 3 | Redis | À 16 clients, le p95 est de 9,182 ms depuis MongoDB et 3,325 ms depuis Redis; le débit passe de 3 120 à 9 205 lectures/s. Expérience de tarif périmé: TTL 2, 5, 10 et 30 s donnent 2,0; 5,1; 10,1 et 30,1 s. Un an d'historique est estimé à 413 Go en mémoire. | Je retiendrais un TTL de 5 s pour les tarifs: il limite la péremption observée à environ 5,1 s, contre 10,1 ou 30,1 s avec des TTL plus longs, tout en évitant les expirations aussi fréquentes qu'à 2 s. Le test mesure la fraîcheur, pas le taux de cache hit par TTL; ce compromis reste à confirmer sous charge. L'historique (413 Go/an) dépasse la mémoire d'une seule machine. | Cassandra persiste et répartit les événements sur plusieurs nœuds. |
| 4 | Cassandra | 100 000 événements écrits à 1 214/s; requête `LIMIT 20`: médiane 7,498 ms; `ALLOW FILTERING`: 396,32 ms. Expérience: table dédiée par équipement, 100 000 lignes ajoutées en 72,29 s; lecture de l'équipement 7: 87,354 ms avec filtrage contre 8,427 ms sur la table dédiée (10,4×). Avec RF=3, ONE/QUORUM/ALL répondent à 3/3 nœuds (5,67/6,395/11,481 ms); à 2/3, ONE et QUORUM répondent (6,479/6,677 ms), ALL échoue. | Cassandra optimise les requêtes prévues, mais une question hors clé force le balayage; la table dédiée accélère la lecture au prix d'une copie et d'une double écriture. | Neo4j permet de parcourir directement les relations client-équipement pour les recommandations. |
| 5 | Neo4j | À deux sauts: Cypher 9,065 ms contre SQL 197,884 ms; à trois sauts: 42,685 ms contre 5 276,684 ms. Expérience popularité: pour 27 clients, Cypher/SQL = 13,411/145,583 ms (10,86×); pour 1 client, 6,910/148,120 ms (21,44×). Les deux requêtes comptent les clients distincts et départagent par identifiant. | Cypher est plus rapide dans les deux cas; son temps augmente quand l'équipement de départ est plus populaire, tandis que le coût SQL reste élevé. L'avantage relatif du graphe est donc plus marqué pour l'équipement peu loué dans cette mesure. | Une recherche vectorielle retrouve des fiches proches par le sens, même sans lien ou mot commun. |
| 6 | pgvector | `ef_search=320` donne un rappel@10 de 0,846 (meilleur réglage mesuré, sous le seuil 0,95). MRR mots-clés/intention/référence: mots 1,00/0,62/1,00; sens 0,54/0,77/0,00; fusion 1,00/0,88/0,88. Les mots gagnent sur les mots-clés (`perceuse sans fil`, MRR 1,00); la fusion gagne sur l'intention (`ponceuse pour la terrasse`, 0,88); les mots gagnent sur la référence exacte (`JX-671`, MRR 1,00), le sens seul ne la trouvant pas. | La recherche sémantique améliore les requêtes d'intention, mais l'index approché peut manquer des voisins et le sens seul ne reconnaît pas une référence exacte. | Il faut combiner recherche textuelle et vectorielle, tout en gardant chaque donnée dans la base adaptée; l'assemblage doit gérer leur cohérence. |
| 7 | Assemblage | Location directe: 54,89 ms; panne du graphe: 7 clients sur 20 voient une erreur et 7 incohérences restent. Version fiable: 0 erreur; 7 événements en attente, 33 incohérences avant rattrapage et 0 après; rattrapage de référence: 414,2 ms. Expérience panne de 3/7/15 locations: 3/7/15 événements en attente, rattrapés en 165,5/355,5/824,8 ms. La location fiable coûte 74,959 ms, soit 20,069 ms de plus sur les médianes consignées. | Aucune transaction ne couvre les quatre bases; l'outbox réduit l'indisponibilité visible mais laisse une incohérence temporaire pendant le rattrapage. | L'architecture finale conserve PostgreSQL comme source de vérité, utilise des bases spécialisées et propage les changements de façon idempotente et éventuellement cohérente. |

**Conditions de mesure** : hôte Fedora Linux (kernel 6.19.14-108.fc42.x86_64), Python 3.13.13 dans `.venv`, 15 GiB de RAM et 8 GiB de swap. La commande `docker` utilise Podman en mode rootless avec cgroups v2; le fichier Compose ne fixe pas de limite mémoire globale par conteneur. Au relevé actuel, `docker stats` indique une limite de 16,42 Go par conteneur; les paramètres des services sont Redis `maxmemory=1GB`, Neo4j heap `1GB` et Cassandra heap `768MB`. Les mesures ont utilisé les jeux à graine fixe (20 000 équipements), 50 clients simultanés pour PostgreSQL, 1/2/4/8/16/32 pour MongoDB, 16 pour MongoDB/Redis, 64 écrivains Cassandra et des locations séquentielles à l'étape 7. La limite globale et l'usage des autres applications n'ont pas été enregistrés au moment de chaque mesure; la limite rapportée par `docker stats` est donc le relevé actuel, pas une capture historique.

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?
- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?

Pour N = 3, la condition de recouvrement est R + W > 3. Les couples entiers possibles sont (1,3), (2,2), (2,3), (3,1), (3,2) et (3,3); `ONE`, `QUORUM` et `ALL` correspondent respectivement à 1, 2 et 3 réponses.

Avec un facteur de réplication 3, `QUORUM` demande 2 réponses: il peut réussir avec un nœud indisponible, tandis que `ALL` demande les 3 réplicas. Le nouveau test RF=3 confirme ce comportement: à 2/3 nœuds, ONE et QUORUM répondent, mais ALL échoue. La première mesure avait été faite avec RF=2; elle a été remplacée par ce test.

## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?
- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?
- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?
- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?

PostgreSQL passe en premier car il détient le parc et la réservation de référence. L'événement d'outbox est écrit dans la même transaction pour qu'une réservation validée ne puisse pas perdre sa notification, et qu'un refus ne laisse pas d'événement à propager.

Lors d'une panne du graphe, le dernier test direct a fait voir une erreur à 7 clients sur 20 et a laissé 7 incohérences. Avec `louer_fiable`, aucun client n'a vu d'erreur; 7 événements attendaient le rattrapage dans le scénario de référence, avec 33 incohérences avant et 0 après. L'expérience donne 3, 7 et 15 événements en attente pour des pannes de même longueur, puis 0 incohérence après `propager()`. L'outbox ne garantit pas de délai maximal: le retard dépend de la fréquence de reprise de `propager()`, de la disponibilité des bases et du débit de traitement; sans relance, un événement peut rester en attente indéfiniment.

Les effets sont rejouables parce qu'ils sont idempotents: Redis invalide les clés et recalcule les scores depuis PostgreSQL, Cassandra réécrit la même clé primaire, et Neo4j utilise `MERGE`. Sans idempotence, une reprise pourrait compter deux fois une location ou créer des relations en double. L'outbox garantit une propagation eventuale si les appels finissent par réussir, mais pas une cohérence immédiate; les recommandations peuvent être temporairement en retard.

Une transaction distribuée sur les quatre bases couplerait la disponibilité de la réservation à celle de chaque service secondaire et compliquerait la reprise. L'outbox garde la validation métier locale à PostgreSQL et accepte une cohérence à terme.

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | PostgreSQL | Source de vérité | Transactions ACID | La réservation et ses lignes sont atomiques; la boîte d'envoi partage la même transaction. |
| Catalogue des équipements | MongoDB | Document primaire; copie de lecture dans le cache | Cohérence éventuelle des copies | Les attributs hétérogènes sont lus dans un document; 82,1 % des cases de la table large PostgreSQL étaient vides. |
| Panier | Redis | Copie éphémère du panier client | Expiration après inactivité | Donnée temporaire en mémoire, supprimée automatiquement après 30 minutes sans activité. |
| Cache des fiches et classement | Redis | Copies/invalidation depuis MongoDB et recalcul depuis PostgreSQL | Cohérence éventuelle | À 16 clients, p95 de 3,325 ms depuis Redis contre 9,182 ms depuis MongoDB; le score peut être recalculé depuis PostgreSQL. |
| Historique de navigation | Cassandra | Table par client et table dédiée par équipement | Cohérence réglable; réplication | 100 000 écritures à 1 214/s; une table dédiée a réduit la lecture mesurée de 87,354 à 8,427 ms, au prix d'une double écriture. |
| Recommandations | Neo4j | Copie des relations de location | Cohérence éventuelle via outbox | À deux sauts, Cypher: 9,065 ms contre 197,884 ms en SQL; l'outbox rattrape les relations après panne. |
| Recherche par mots et par sens | PostgreSQL full-text et pgvector | Index textuel et vecteurs dérivés du catalogue | Cohérence éventuelle après réindexation | La fusion a donné un MRR de 0,88 sur l'intention et la référence; le sens seul avait un MRR de 0 sur les références exactes. |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**

Les connexions s'empileraient en attente de verrou jusqu'à saturer le pool de connexions PostgreSQL et provoquer des timeouts.

Le traitement séquentiel des événements créerait un retard croissant, laissant le classement Redis et les recommandations Neo4j durablement périmés.


