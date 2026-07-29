# Projet_Simulation_Probabiliste_Modele_SEIR
Modélisation probabiliste de la propagation d'une pandémie (Python). Évaluation de l'efficacité des stratégies de contrôle sanitaires et des fermetures de frontières.
# Modélisation Stochastique : Propagation Internationale de la Grippe

## Contexte du projet
Ce projet s'inscrit dans le cadre de mon Master 1 de Mathématiques Appliquées (Université Paris-Cité). L'objectif était d'implémenter et d'analyser le modèle épidémiologique probabiliste décrit dans l'article de référence *"Delaying the International Spread of Pandemic Influenza"* (Cooper, Pitman, Edmunds et Gay, 2006).

Le but de cette simulation est de dépasser les limites du modèle déterministe SEIR classique, en intégrant des variables stochastiques pour étudier l'impact réel des stratégies de contrôle (réduction des déplacements aériens vs restrictions sanitaires).

## Technologies et Approche
* **Langage :** Python
* **Librairies :** NumPy, Pandas, Matplotlib
* **Modélisation Mathématique :** 
  * Modèle SEIR probabiliste (Susceptibles, Exposés, Infectieux, Rétablis).
  * Prise en compte du délai d'incubation et du temps d'infection via des matrices tridimensionnelles.
  * Modélisation des flux de population inter-villes par des tirages aléatoires.

## Démarche et Implémentation
1. **Modèle de Base (SEIR Stochastique) :**
   * Implémentation d'une dynamique où les probabilités de transmission, d'incubation et de guérison dépendent du temps écoulé depuis l'infection.
   * Simulation des flux d'individus (sains et exposés) entre trois villes distinctes (Paris, Lyon, Nice) avec Paris comme foyer initial (le foyer initiale étant modifiable, ainsi que le nombre d'infectés de base).
2. **Simulation des Mesures de Contrôle :**
   * Mise en place de seuils de déclenchement d'alertes sanitaires (ici, activation de mesures dès lors que 1% de la population est exposée, ce paramètre étant modifiable).
   * **Mesure 1 :** Réduction des déplacements (de 80% à 99%).
   * **Mesure 2 :** Restrictions sanitaires (réduction de la transmission de 30% à 50% via le port du masque, distanciation, etc.).
3. **Analyse Statistique :**
   * Lancement de 100 simulations indépendantes pour moyenner les effets aléatoires et obtenir des indicateurs robustes (jours de pics, nombre maximal d'infectés, durée de l'épidémie).

## Résultats et Recommandations
L'analyse des graphiques générés et des indicateurs épidémiques (disponibles dans le rapport complet) a mis en évidence une conclusion claire :
* **La réduction des déplacements est inefficace :** Même avec une réduction drastique de 99% des déplacements inter-villes, le pic d'infection n'est quasiment pas impacté. La dynamique est seulement très légèrement retardée.
* **Les mesures sanitaires sont déterminantes :** Réduire le taux de transmission (même de seulement 30% ou 40%) via des comportements individuels permet de diviser massivement le nombre d'infectés finaux et d'étouffer l'épidémie dans les villes périphériques.

Ces résultats corroborent les conclusions de l'article étudié : freiner la transmission au niveau local est le seul levier mathématiquement efficace pour contenir une épidémie à grande échelle face à un virus à forte contagiosité.

## Compétences démontrées
* Traduction d'un article de recherche scientifique complexe en un code Python fonctionnel et optimisé.
* Maîtrise des modèles compartimentaux (SEIR) et de la modélisation probabiliste (Loi Binomiale).
* Capacité à générer, visualiser (DataViz) et interpréter des données pour guider des décisions stratégiques (Santé Publique).
