# Recharge France — préparer sa recharge en voiture électrique

**Pour un particulier qui prépare un trajet inhabituel en France, Recharge France aide à repérer une borne déclarant une prise compatible avec sa voiture, près d’une destination ou le long d’un trajet. Les informations inconnues et leurs limites restent visibles.**

Projet pédagogique M2 MAE — IAE Clermont Auvergne. Le marché étudié est la recharge accessible au public ; l’utilisateur du service est un automobiliste particulier. Le prototype gratuit est publié depuis ce dépôt public.

## Ouvrir le projet

| Besoin | Lien |
|---|---|
| Chercher une borne, ajouter sa voiture, préparer un trajet | [Carte et service](https://sauverspl-tech.github.io/ProjetX-Recharge-Electrique/) |
| Lire le rendu de l’étude de marché | [Notre étude](https://sauverspl-tech.github.io/ProjetX-Recharge-Electrique/#etude) |
| Essayer les activités et donner un retour | [Cinq activités de test](https://sauverspl-tech.github.io/ProjetX-Recharge-Electrique/#tester) |
| Comparer les chiffres historiques par département | [Comparateur](https://sauverspl-tech.github.io/ProjetX-Recharge-Electrique/#donnees) |
| Comprendre les sources et les limites | [Sources et méthode](https://sauverspl-tech.github.io/ProjetX-Recharge-Electrique/#methode) |

## Le service destiné aux particuliers

L’écran d’entrée est la carte. Une recherche de ville ou de code postal permet de choisir une destination. Le conducteur peut afficher les bornes autour de cette ville dans un rayon réglable, ou choisir un départ pour explorer un trajet routier. Le bouton voiture donne accès à un catalogue de versions et à une saisie manuelle. Le profil est mémorisé uniquement dans le navigateur ; il peut être effacé.

Les fiches distinguent puissance moteur, batterie et limites de recharge. Les données communautaires doivent être vérifiées pour la version exacte. La présence d’une prise compatible ne garantit ni son fonctionnement, ni l’accès, ni sa disponibilité à l’arrivée. Prix, statuts dynamiques et contributions ont une couverture partielle.

La recherche utilise les centres des communes, pas des adresses exactes. Le couloir de trajet de 5 km est mesuré à vol d’oiseau ; le détour routier et l’autonomie entre chaque étape restent à vérifier. Les estimations de recharge sont pédagogiques. Aucune identification par plaque ni synchronisation du véhicule entre appareils n’est activée.

## Les rendus et leur rôle

| Étape | Fichiers et preuves |
|---|---|
| CM1 : marché, code d’activité, carte et sources | [Rendu CM1](cm1/README.md) · [Données et provenance](data/README.md) |
| CM2 : source, jointure, graphique, hypothèse et test | [Rendu CM2](cm2/README.md) · [Résultats](cm2/resultats.json) · [Graphique](cm2/graphique_offre_demande.svg) |
| Prototype et itérations, CM3 à CM6 ; utilisateur et valeur, CM4 | [Documentation du service](cm3/README.md) · [Historique des versions](https://github.com/sauverspl-tech/ProjetX-Recharge-Electrique/commits/main/) |
| Tests avec des conducteurs | [Protocole](cm3/protocole_tests.md) · [Grille à compléter avec de vrais essais](cm3/retours_tests.csv) |
| Audience | [Relevés historiques](cm3/suivi_audience.csv) · [Plan de mesure](cm3/plan_mesure.md) |

L’analyse territoriale décrit le marché ; elle ne constitue pas une preuve de demande pour notre application. La recommandation est de tester le service auprès de conducteurs avant de décider de sa suite. Au 3 décembre 2026, aucun test humain n’est documenté dans la grille ; les visites du site ne sont pas mesurées. Les contrôles techniques de l’assistant ne sont pas des tests utilisateurs.

## Données, méthode et réutilisation

IRVE : snapshot du 22 octobre 2026. Parc SDES : 1er janvier 2026, données révisables. La comparaison porte sur 96 départements métropolitains. Les sources, URL, dates et licences sont dans [data/sources.json](data/sources.json). La page « Notre étude » présente les résultats chiffrés, la recommandation, les limites et l’étude complémentaire à financer. Le parc résident ne mesure pas directement le besoin de recharge publique.

Le marché est rattaché à la NAF 2025 35.15G, exploitation d’installations de recharge ; les nouveaux codes APE entrent en vigueur en janvier 2027. Le repère 2026 35.14Z est plus large : il n’est pas utilisé seul pour sélectionner les installations.

Le code est préparé avec l’aide de Codex et contrôlé. Crédits : PAN et opérateurs, SDES, Etalab, OpenStreetMap, Leaflet, MarkerCluster, API Géo, OSRM et sources du catalogue véhicule, avec licences conservées dans l’export JSON du catalogue. Aucune donnée interne de Valeo n’est utilisée.

## Tester localement

Depuis la racine du dépôt : `python -m http.server 8767 --bind 127.0.0.1`, puis ouvrir `http://127.0.0.1:8767/cm3/`. GitHub affiche le code d’un fichier HTML ; utiliser l’URL du site publié pour visiter le service.

Le projet historique sur les bars reste séparé dans [ProjetX](https://github.com/sauverspl-tech/ProjetX).
