# Recharge France — service pour les particuliers

**Utilisateur : un particulier qui prépare un trajet inhabituel en voiture électrique et veut repérer une borne déclarant une prise compatible, près de sa destination ou sur son parcours.**

Le marché étudié est la recharge accessible au public. Le service final s’adresse aux automobilistes ; l’analyse territoriale du CM2 apporte un contexte de marché et ne constitue pas une preuve de demande pour notre application. La valeur envisagée est de simplifier la préparation d’une recharge, en gardant visibles les informations inconnues et les limites des sources. Elle reste à confronter à des conducteurs.

## Consulter le rendu et essayer

- [Service publié, ouverture sur la carte](https://sauverspl-tech.github.io/ProjetX-Recharge-Electrique/)
- [Notre étude : marché, sources, résultats, recommandation et limites](https://sauverspl-tech.github.io/ProjetX-Recharge-Electrique/#etude)
- [Cinq activités de test](https://sauverspl-tech.github.io/ProjetX-Recharge-Electrique/#tester)
- [Chiffres historiques par département](https://sauverspl-tech.github.io/ProjetX-Recharge-Electrique/#donnees)

## Parcours actuel

1. Rechercher une ville ou un code postal français et sélectionner la destination.
2. Ajouter ou gérer sa voiture : modèle, version et fiche technique ; profil mémorisé sur ce navigateur.
3. Chercher autour de la destination dans un rayon réglable, ou choisir un départ pour explorer un trajet routier.
4. Ouvrir une station : prises, puissance, accès, prix ou statut lorsqu’ils sont disponibles, puis itinéraire Waze, Plans Apple ou Google Maps.

Les caractéristiques du moteur et les limites de recharge sont distinctes. Les données communautaires restent à vérifier. Le trajet relie les centres des communes ; son couloir de 5 km est mesuré à vol d’oiseau. Aucune disponibilité à l’arrivée ni autonomie entre étapes n’est garantie. Le catalogue et les flux ne sont pas exhaustifs. Les données inconnues ne sont pas remplacées par zéro.

## État des preuves au 3 décembre 2026

Le site est publié. Les parcours carte, destination, trajet, fiche de station, sauvegarde et suppression de voiture ont été contrôlés techniquement. Une largeur mobile a été simulée dans Chrome ; cela ne remplace pas un essai sur téléphone réel.

Aucun essai humain n’est documenté dans [retours_tests.csv](retours_tests.csv) : les contrôles de l’assistant ne sont pas une validation par des conducteurs. La [grille de test](https://sauverspl-tech.github.io/ProjetX-Recharge-Electrique/#tester) propose cinq missions à observer sans aide. Les relevés d’audience du dépôt restent historiques ; les visites du site ne sont pas mesurées. Ne pas inventer d’audience cumulée ni de taux de réussite.

Les séances CM3, CM5 et CM6 sont des séances de pratique ; la proposition de valeur et les essais utilisateurs relèvent des notions du CM4 dans le programme actuel. Les notes ci-dessous conservent l’historique de préparation et les règles techniques. Les premiers fichiers ont été préparés en octobre ; ils ne signifient pas que chaque étape a été validée par l’enseignant.

Pour tester localement, servir la racine du dépôt puis ouvrir `/cm3/`. Sur GitHub, le HTML affiche son code : utiliser les liens du site publié ci-dessus.


## Carte départementale des sites de recharge

La sélection d’un département affiche son contour et les sites de recharge recensés en accès libre. Les points sont regroupés par identifiant de station ; les stations aux mêmes coordonnées à cinq décimales sont réunies sur un seul repère. Le nombre inscrit et l’infobulle indiquent le total des points de recharge. Un clic (ou toucher) affiche l’adresse et les opérateurs. Aucun regroupement par rayon n’est appliqué aux sites voisins.

Puy-de-Dôme : **333 sites cartographiés, 1 520 points de recharge**. Exemple vérifié : LFR4102EVCP05 à Lempdes, **10 points sur un seul repère**. Gironde : 990 sites et 5 852 points. Les 109 territoires conservent le périmètre et les règles de rattachement du CM2. Quatre points de la base rattachée n’ont pas de coordonnées : ils restent dans les totaux sans être inventés sur la carte.

La carte ne certifie pas l’emprise physique d’un parking : deux stations proches avec des coordonnées différentes peuvent rester deux repères. Les nombres indiquent des points recensés, pas des places disponibles en temps réel. La géographie simplifiée et la couverture inégale restent des limites.

Reproduire : `python3 scripts/preparer_carte.py`, puis `python3 scripts/preparer_pages.py`. La génération contrôle que chaque total départemental est identique au CM2. Les fonds OpenStreetMap et Leaflet nécessitent une connexion ; une erreur cartographique ne bloque pas le comparateur.


## Disponibilités déclarées en temps réel

La carte interroge directement le [flux national IRVE dynamique du PAN](https://proxy.transport.data.gouv.fr/resource/consolidation-nationale-irve-dynamique), sans clé API ni serveur intermédiaire, toutes les 60 secondes tant que l’onglet est visible et le suivi activé. Le flux est en bêta, non validé et non dédoublonné par le producteur. La source est décrite dans le [jeu de données national](https://www.data.gouv.fr/datasets/beta-bases-nationales-des-points-de-recharge-pour-vehicules-electriques-en-france-irve).

La liaison se fait par identifiant de point `id_pdc_itinerance` exactement égal à l’identifiant conservé dans le snapshot statique. Chaque repère conserve le total recensé ; le compteur affiche « disponibles confirmés / total ». Le filtre garde les sites ayant au moins un point disponible confirmé. Les fiches distinguent disponibles, occupés, hors service, réservés et inconnus, avec horodatages.

Règles : ne retenir que les horodatages avec fuseau explicite de moins de 15 minutes (tolérance de deux minutes pour une horloge en avance) ; retenir la version la plus récente d’un identifiant ; un doublon contradictoire à même date devient inconnu. `hors_service` prime toujours sur `libre`. Une panne du flux, un arrêt du suivi ou un cache trop ancien remettent les statuts à inconnu. Les états n’ont aucune incidence sur les ratios historiques du CM2.

La couverture est partielle : l’absence de statut ne signifie ni occupation ni panne. Le seuil de 15 minutes est un choix prudent du prototype, pas une garantie de fraîcheur d’un opérateur. Un état trop ancien peut encore être exact, mais n’est pas annoncé comme actuel. Le flux complet représente environ 9 Mo non compressés par consultation ; les téléchargements périodiques sont suspendus quand l’onglet est masqué. Aucun historique dynamique n’est publié dans le dépôt.

Tests : `node tests/temps_reel.test.cjs`. Le jeu de tests utilise uniquement des exemples synthétiques pour les règles ; l’écran de production affiche exclusivement le flux officiel.
