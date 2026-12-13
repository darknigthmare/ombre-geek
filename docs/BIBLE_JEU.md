# OMBRE//GEEK — Bible du jeu

Version documentaire 1.0 · 13 décembre 2026.

> Cette bible consolide le concept et les règles décrits par les sources citées. Une fonction documentée n’est pas une nouvelle validation en jeu. Les pistes ajoutées pour la production sont signalées comme propositions ou critères.

## 1. Concept

Un quiz de reconnaissance visuelle où la silhouette d’un personnage ou d’un objet suffit à déclencher la mémoire du joueur. L’enjeu est d’identifier vite et juste, puis de découvrir la fiche illustrée correspondante. Le jeu est construit pour les sessions solo et les parties locales entre deux à quatre personnes. [S1]

La source importée est une archive utilisateur associée à une conversation dédiée. Cette bible organise les idées présentes dans ce jeu, sans ajouter un scénario ou une mécanique de combat étrangers à sa promesse. [S2]

Le brief retrouvé du **22 août 2026** exprime précisément le **blind test visuel en ombres chinoises de silhouettes issues des jeux et des univers geek**. La demande du 25 août précise que le jeu doit être entièrement réalisé et jouable. Cette intention fonde le choix de reconnaissance, de révélation et de parties rapides ; elle ne suffit pas à certifier l’état de finition actuel.

## 2. Piliers de l’expérience

- **Silhouette expressive.** Le dessin doit être reconnaissable par ses formes, sans que la réponse soit livrée par un texte parasite.
- **Doute amusant.** Les réponses proposées créent une hésitation raisonnable entre formes comparables.
- **Révélation gratifiante.** La fin d’une manche explique et donne envie de compléter la collection.
- **Concurrence locale équitable.** Buzzer, répondre et compter les points doivent être clairs pour tous.
- **Accès immédiat.** Le jeu fonctionne hors ligne avec souris, clavier et tactile.

## 3. Boucle de jeu

Le joueur choisit un mode, une difficulté et éventuellement une catégorie. Une silhouette apparaît. Il reconnaît le sujet, utilise un indice si nécessaire, sélectionne sa réponse et découvre le résultat. Rapidité et séries influencent le score ; erreurs et vies dépendent du mode. Les découvertes alimentent collection, statistiques, niveau et expérience.

Le catalogue documenté comporte plus de cinquante silhouettes vectorielles originales et quatre difficultés. Les catégories filtrables servent à adapter le défi à la connaissance réelle des participants. [S1]

## 4. Modes

| Mode | But de conception |
|---|---|
| Arcade | Parcours de reconnaissance et score |
| Contre-la-montre | Priorité à la rapidité |
| Survie | Tenir avec des erreurs limitées |
| Duel local | Partager la reconnaissance et le buzzer |
| Défi quotidien | Comparer un défi commun défini pour la journée |
| Entraînement | Apprendre sans pression de performance |

La bible ne définit pas de classement en ligne absent des sources. Le défi quotidien doit rester identifiable et reproductible selon sa règle existante. Les records des modes doivent conserver leurs périmètres respectifs.

## 5. Contenu et fabrication des silhouettes

Chaque entrée possède une illustration, des métadonnées et une catégorie. Les images sont des SVG composés de formes vectorielles et d’une palette de six couleurs dans les données du projet. [S1]

Pour ajouter une entrée, définir les éléments visuels nécessaires à la reconnaissance, les confusions volontaires possibles, les réponses acceptées et l’illustration de révélation. Une silhouette trop générique ou un détail impossible à percevoir au format mobile doit être repris.

**Critère de qualité proposé :** la silhouette doit fonctionner dans le jeu à sa taille finale, sans devoir ouvrir le fichier source pour apercevoir l’indice distinctif.

## 6. Score, indices et difficulté

Le jeu utilise score, bonus de rapidité, combos, indices et vies. Leur combinaison doit encourager la confiance sans faire du hasard la meilleure stratégie. L’indice a une conséquence explicite et le résultat explique ce qui a changé.

La difficulté peut affiner les choix ou la pression selon les règles actuelles, mais elle ne doit pas rendre un sujet volontairement méconnaissable. La bible ne fixe aucun nouveau coefficient de score ; les valeurs restent dans le moteur.

## 7. Duel et commandes

En solo, les quatre réponses sont accessibles par souris, tactile ou touches 1 à 4 ; un raccourci donne accès à l’indice. En Duel local, les touches de buzzer distinguent les participants puis les réponses suivent un parcours commun. Sur tactile, la carte du joueur sert de buzzer. [S1]

Un buzzer accepté doit annoncer clairement qui répond. Les entrées simultanées, le maintien d’une touche, le retour de pause et le changement de manche doivent être traités sans double score. Après révélation, une commande explicite permet de continuer.

## 8. Collection et progression

Les fiches déblocables donnent une raison durable de découvrir de nouveaux sujets. Les records, statistiques, expérience et niveau sont conservés. Une collection montre les entrées acquises et les zones encore à explorer, sans afficher à l’avance les solutions d’une manche active.

**Proposition :** donner aux catégories une progression lisible fondée sur les découvertes réellement faites. Tout nouveau bonus de collection devra être séparé du score de reconnaissance pour ne pas rendre les débutants mécaniquement moins compétitifs en partie locale.

## 9. Présentation, son et accessibilité

Les effets sonores sont générés en temps réel. Ils marquent buzzer, réponse, erreur et révélation sans masquer la lisibilité. La silhouette reste l’élément principal ; fond, animation et interface doivent lui laisser un contraste stable.

Le responsive couvre ordinateur, tablette et mobile. Les réponses doivent conserver leur taille de lecture et les participants leur zone d’action. Les options de confort futures devront préserver les règles, et pas seulement simplifier la difficulté.

## 10. Sauvegarde et recette

La sauvegarde automatique conserve scores, collection, expérience, statistiques et options dans le navigateur. La réinitialisation complète se situe dans les statistiques et doit être traitée comme une action explicite.

| Priorité | Critère |
|---|---|
| P0 | Une réponse ou un buzzer ne donne qu’un résultat |
| P0 | Les six modes atteignent correctement leur fin |
| P1 | Collection et records survivent à la reprise |
| P1 | Les silhouettes restent discernables sur mobile |
| P2 | Les nouvelles entrées enrichissent les familles visuelles |

Le contrôle de cette bible est documentaire. La reconnaissance réelle par des joueurs et l’équité des entrées simultanées demandent des essais dédiés.

## Sources

- **[S1]** [README français](https://github.com/darknigthmare/ombre-geek/blob/main/README_FR.txt).
- **[S2]** [Provenance de la source](https://github.com/darknigthmare/ombre-geek/blob/main/SOURCE_PROVENANCE.md).
