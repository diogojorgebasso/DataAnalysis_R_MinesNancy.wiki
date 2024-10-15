
# Analyse de Données - Mines de Nancy

## Historique de l'Analyse de Données
- **1940 à 1970**: Une question biologique, associée à une hypothèse expérimentale réfutable, une expérience planifiée avec 30 individus observés sur moins de 10 variables, un modèle linéaire supposé vrai, un test, une décision, une réponse.
- **Années 1970**: Les premiers outils informatiques se généralisent. L’analyse de données en France explore des données plus volumineuses sans prétendre utiliser de modèle spécifique.
- **Années 1980**: Début de l’apprentissage (machine learning). La Statistique s’attaque à des modèles non paramétriques ou fonctionnels.
- **Années 1990**: Les données ne sont plus planifiées, mais acquises et stockées dans des entrepôts. Les outils de fouille de données combinent gestion des données, techniques exploratoires et modélisation statistique.
- **Années 2000**: Explosion du nombre de variables, surtout avec les biotechnologies omiques (p >> n). L’accent est mis sur la qualité des prévisions plutôt que sur la compréhension des modèles, qui deviennent des "boîtes noires".
- **Depuis 2010**: Les bases de données deviennent massives avec des flux continus. Le cloud et les clusters sont utilisés pour les calculs, mais les limites de la puissance brute nécessitent des décisions adaptatives ou séquentielles.

## Synthèse des Données et Détection d'Anomalies
Aujourd'hui, avec l'explosion des données, tout peut bientôt être indexé et enregistré. La plupart de ces informations resteront inconnues des humains. Synthétiser les données, repérer les tendances et détecter les anomalies sont des techniques essentielles pour exploiter les volumes croissants de données.

## Applications Pratiques de l'Analyse de Données
- **Finance**: Gestion de risques et prévision.
- **Sports**: IBM Advanced Scout a aidé des entraîneurs de NBA à améliorer les performances.
- **Astronomie**: Le JPL (NASA) a découvert 22 quasars avec l'aide d'analyse de données.
- **Assurances**: Gestion des bases de données relatives aux catastrophes naturelles.
- **Capteurs**: Sur les ponts, barrages et autres infrastructures pour prévenir les défaillances.

## Big Data et Cloud Computing
### Quelques définitions:
- **Big Data**: Volumes énormes de données structurées et non structurées, difficilement gérables avec des solutions classiques. Ces données proviennent de sources diverses et sont souvent générées en temps réel.
- **Cloud Computing**: Fourniture de services à distance, comme le stockage et les logiciels, répartis dans des centres de données et non stockés localement.
- **Data Mining**: Ensemble de techniques visant à extraire des connaissances à partir de grandes quantités de données, souvent de manière automatique ou semi-automatique.
- **Open Data**: Données ouvertes accessibles à tous sans restriction juridique, technique ou financière.

## Volume de Données et Exemples
- **Facebook** génère environ **4 pétaoctets** de données par jour.
- Le radiotélescope **Square Kilometre Array** produit jusqu’à **7000 téraoctets** de données par seconde.
  
## Les 4 V's de Data Science

1. **Volume**: Les quantités massives de données générées quotidiennement. Des entreprises comme **Google** et **Facebook** en sont des exemples majeurs.
   
2. **Vélocité (Vitesse)**: Les données sont générées et traitées à une vitesse croissante, souvent en temps réel. Par exemple, des capteurs sur des éoliennes permettent d'ajuster leur orientation en temps réel en fonction des conditions météorologiques.
   
3. **Variété**: Les types de données ont évolué et incluent désormais du texte, des images, des vidéos, et des signaux de capteurs, en plus des données structurées traditionnelles.

4. **Véracité**: Il s’agit de la qualité et de la fiabilité des données. Un exemple est un faux tweet de 2013 qui a fait chuter de 25% la valeur d’une société en deux minutes.

## Les Risques du Big Data
Le croisement d'un grand nombre de données soulève des questions de respect de la vie privée et de sécurité des données. Il est essentiel de mettre en place des garanties pour protéger la vie privée et assurer la sécurité des informations.

## Usages et Défis du Big Data
La multiplication des données produites par les entreprises, particuliers, scientifiques, et acteurs publics offre de nombreuses possibilités et soulève des défis dans divers domaines :
- **Sciences et santé**: Optimisation des infrastructures de santé, gestion des épidémies (ex. choléra après le séisme en Haïti).
- **Marketing et services client**: Analyse des comportements des consommateurs à partir des transactions de cartes de crédit ou enquêtes de consommation.
- **Transport**: Modélisation des déplacements pour adapter les infrastructures.

Le Big Data a un potentiel économique important en termes de création de richesse, d’emploi et d’amélioration des services publics.

## Utilisation de R pour l'Analyse de Données

### Introduction à R
- **R** est un environnement et un langage de programmation conçu pour le traitement des données statistiques et graphiques. Il est largement utilisé dans le domaine de la science des données, notamment en analyse de données.
- **Compatibilité**: Disponible pour Windows, Mac et Unix.
- **Fonctionnalités principales**: Modèles linéaires et non linéaires, tests statistiques, analyse de séries chronologiques, classification, visualisation de données.
  
### Quelques Commandes de Base:
- **Création de vecteurs**: 
  ```r
  vecteur <- c(1, 2, 3, 4)
  ```
- **Affichage**:
  ```r
  print(vecteur)
  ```
- **Importation de données**: 
  ```r
  read.csv("fichier.csv")
  ```
- **Tests statistiques**: Par exemple, le **test de Student** pour tester une hypothèse sur la moyenne d'une distribution:
  ```r
  t.test(vecteur, mu = 15)
  ```

### Scripts et Packages
- **Scripts**: Il est recommandé d’écrire du code R dans des fichiers scripts pour faciliter la réutilisation et le partage.
- **Packages**: R dispose de plus de **18 000 packages** disponibles sur le CRAN (Comprehensive R Archive Network), qui étendent ses fonctionnalités. Par exemple, des packages pour l'analyse en composantes principales, les séries temporelles ou le machine learning.

### Graphiques et Visualisation:
- R permet de générer des visualisations professionnelles. Par exemple, un graphique de dispersion:
  ```r
  plot(x, y)
  ```
- De nombreux packages comme **ggplot2** offrent des outils puissants pour personnaliser les graphiques.

### Avantages de R:
- **Gratuit** et open-source, R est largement utilisé par les chercheurs, les statisticiens et les data scientists pour son efficacité dans la gestion des données.
- **Communauté active**: Une vaste communauté qui développe en permanence des extensions et des outils pour la science des données.

---

**Références**:
- Analyse de données avec R (François Husson et al.)
- Statistiques avec R (Pierre-André Cornillon et al.)
