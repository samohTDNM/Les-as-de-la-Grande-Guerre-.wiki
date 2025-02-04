### Ce document contient le modèle conceptuel ainsi que des commentaires associés.

## Modèle conceptuel 
![Modèle Conceptuel](https://raw.githubusercontent.com/samohTDNM/Les-as-de-la-Grande-Guerre-/main/modele_conceptuel_as.drawio.png)

## Commentaires
### Observations
Il est important de noter que ce modèle conceptuel ne représente pas exactement la réalité des informations sur Wikipedia.

Le problème est la mise en application de ce modèle à l'ensemble des individus de la liste. A première vue, une vingtaine (voire une cinquantaine au grand maximum) possède toutes les informations citées ici. Sans surprise, il s'agit des meilleures as de la guerre.  L'exemple le plus adapté serait sans doute le "Baron rouge", Manfred von Richthofen, dont la page indique la liste des victoires, la date, l'avion ennemi abattu etc. De plus, une bibliographie très détaillée permet de remplir les classes des unités, des "membership" etc. 
Quelques autres des autres as, tels que Billy Bishop ou Georges Guynemer permettent de réellement appliquer le modèle. 

En conclusion, en tout cas en se basant uniquement sur Wikipedia, ce modèle est donc surtout un **idéal théorique**. 



Maintenant que cette introduction a été faite, voici certaines précisions quant à la nature du modèle. 

1.) La grande partie du travail s'articule autour des victoires aériennes. J'expliquerai plus en détail ses caractéristiques à travers le modèle logique.

### Birth et Death
Le choix a été fait de séparer la naissance et la mort en des classes séparées. La raison principale et d'ainsi ne pas surcharger la table "person" et potentiellement favoriser les analyses. Par exemple, pour la mort, la cause peut être plus facilement distinguée,  et ainsi plus aisément séparer ceux morts de causes naturelles ou par combat. De manière générale, tout peut de toute façon être réorganisé si nécessaire avec des vues SQL.   

### Aerial victory et unit
La relation entre "aerial victory" et unit est de o..n à 1. En effet une unité, listé pour des raisons de "membership" peut n'être associée à aucune victoire des as. A l'inverse, une victoire a lieu au sein d'une unité bien définie. 