# Régression Linéaire

But : Trouver une association de plusieurs variables `{X1,...,Xp}` pouvant expliquer Y, pas que il est rare qu’une seule variable explicative X puisse décrire complètement une variable d’intérêt Y. Imaginez-vous sur les variables qui influence le prix pour une maison: localisation, taille, e bien plus.

## Variables qualitatives (ou catégorielles) :
Les variables qualitatives décrivent une qualité ou une caractéristique. Elles représentent des catégories ou des groupes et ne sont pas utilisées pour des calculs numériques.

Exemples :
Sexe : homme, femme.
Couleur des yeux : bleu, vert, marron.
État civil : célibataire, marié, divorcé.
Types :
Nominales : Pas d'ordre entre les catégories (ex. : couleur des yeux).
Ordinales : Il y a un ordre entre les catégories (ex. : niveau d'éducation : primaire, secondaire, supérieur).
2. Variables quantitatives (ou numériques) :
Les variables quantitatives expriment une quantité ou une valeur numérique. Elles peuvent être utilisées dans des calculs mathématiques.

Exemples :
Âge : 18 ans, 30 ans.
Taille : 1,75 m.
Revenu mensuel : 2500 euros.
Types :
Discrètes : Prennent des valeurs entières (ex. : nombre d'enfants).
Continues : Peuvent prendre des valeurs décimales (ex. : taille, poids).
Différence clé :
Variables qualitatives : Catégories ou groupes (ex. : couleur, sexe).
Variables quantitatives : Valeurs numériques (ex. : âge, taille).

Le choix du test du khi-deux (χ²) ou d'autres tests, comme le var.test ou le t.test, dépend de la nature des variables que vous comparez.

Quand utiliser le chisq.test (test du khi-deux) ?
Le test du khi-deux est utilisé pour déterminer si deux variables catégorielles (qualitatives) sont indépendantes ou non. Dans l'exemple des groupes sanguins et du facteur Rh, ces variables sont des catégories (par exemple : groupe sanguin O, A, B, AB et facteur Rh+ ou Rh-).

Le but du chisq.test est de vérifier s'il existe une association entre ces deux variables.

Exemple de variables catégorielles :
Groupe sanguin (O, A, B, AB) → variable catégorielle.
Facteur Rh (Rh+ et Rh-) → variable catégorielle.
Quand utiliser le var.test (test F de Fisher) ?
Le var.test est utilisé pour comparer les variances de deux échantillons quantitatifs (variables numériques continues). Il sert à vérifier si les variances des deux échantillons sont égales.

Exemple de variables quantitatives :
Poids de deux populations.
Taille de deux populations.
Dans le cas du var.test, nous comparons la variabilité (variance) des données numériques de deux groupes pour voir si elles diffèrent.

Quand utiliser le t.test (test t de Student) ?
Le t.test est utilisé pour comparer les moyennes de deux échantillons quantitatifs (numériques). Il sert à déterminer si les moyennes des deux groupes sont statistiquement différentes.

Exemple de variables quantitatives :
Comparer les poids moyens de deux populations (comme des animaux de deux races différentes).
Différence entre t.test, var.test, et chisq.test :
t.test : Comparer les moyennes de deux échantillons quantitatifs.
var.test : Comparer les variances de deux échantillons quantitatifs.
chisq.test : Vérifier l'indépendance entre deux variables catégorielles.
Conclusion :
Dans l'exemple des groupes sanguins et du facteur Rh, les variables sont catégorielles, c'est pourquoi nous utilisons le chisq.test pour tester l'indépendance. Le var.test et le t.test sont utilisés pour des données quantitatives et pour comparer respectivement les variances et les moyennes.