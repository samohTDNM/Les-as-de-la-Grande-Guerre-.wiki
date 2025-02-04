Ce document contient le modèle conceptuel ainsi que des commentaires associés.

## Modèle conceptuel 
![Modèle Conceptuel](https://raw.githubusercontent.com/samohTDNM/Les-as-de-la-Grande-Guerre-/main/modele_conceptuel_as.drawio.png)

## Commentaires
### Observations générales
Il est important de noter que ce modèle conceptuel ne représente pas exactement la réalité des informations sur Wikipedia.

Le problème est la mise en application de ce modèle à l'ensemble des individus de la liste. A première vue, une vingtaine (voire une cinquantaine au grand maximum) possède toutes les informations citées ici. Sans surprise, il s'agit des meilleures as de la guerre.  L'exemple le plus adapté serait sans doute le "Baron rouge", Manfred von Richthofen, dont la page indique la liste des victoires, la date, l'avion ennemi abattu etc. De plus, une bibliographie très détaillée permet de remplir les classes des unités, des "membership" etc. 
Quelques autres des autres as, tels que Billy Bishop ou Georges Guynemer permettent de réellement appliquer le modèle. 

En conclusion, en tout cas en se basant uniquement sur Wikipedia, ce modèle est donc surtout un **idéal théorique**. 



Maintenant que cette introduction a été faite, voici certaines précisions quant à la nature du modèle. 


### Birth et Death
Le choix a été fait de séparer la naissance et la mort en des classes séparées. La raison principale et d'ainsi ne pas surcharger la table "person" et potentiellement favoriser les analyses. Par exemple, pour la mort, la cause peut être plus facilement distinguée,  et on peut ainsi plus aisément séparer les hommes morts de causes naturelles ou par combat. De manière générale, tout peut de toute façon être réorganisé si nécessaire avec des vues SQL.
Aussi, bien que peu probable, une certaine mort peut impacter plusieurs personnes et même chose pour la naissance.   


### Aerial victory et aircraft
A noté que nécessitant minimum cinq victoires pour être un As, la relation de personne à aerial victory est de 1 à 5..n. 

Par contre, la situation ici est potentiellement assez particulière. Il s'agit de la double relation entre aerial victory et aircraft. En effet, dans le cadre d'une victoire, il existe évidemment l'appareil du vainqueur ainsi que celui du vaincu. Tous deux issus de la table "aircraft", nous avons donc deux flèches avec une relation néanmoins opposée: "used in" pour l'avion du vainqueur" et "shotdown in" pour celui du vaincu.

### Aerial victory et unit
La relation est ici très similaire à celle entre victory et aircraft. Il faut en effet indiquer le lien avec l'unité du vainqueur et celle du vaincu.

### Pas de classe "Geographical_place
Le choix a été délibérément fait de ne pas créer une table séparée pour les éléments géographiques. La raison en est simple : éviter une table excessivement longue.

Dans l'optique de mener le projet à terme, il faut noter qu'il existe plus de 1 000 as de la Grande Guerre. Chacun ayant un lieu de naissance et un lieu de décès, cela signifie qu'une table dédiée aux emplacements pourrait contenir jusqu'à 2 000 entrées. Gérer cette table pour en extraire les clés étrangères à associer serait alors particulièrement complexe.

À l'inverse, en intégrant ces lieux directement aux tables de naissance et de décès, les données restent plus claires, compréhensibles et facilement consultables.

### Membership et unit
Comme l'exercice le demandait, une notion de temporalité doit être indiquée. Celle-ci est représentée par la classe Membership, qui comprend une date de début et une date de fin. Son utilité prend tout son sens lorsqu'elle est reliée à une unité : elle permet de préciser quand un pilote a rejoint une unité et quand il l’a quittée.

La classe Unit est volontairement séparée afin de pouvoir être réutilisée facilement pour d’autres relations dans le modèle.

### Appellation
Une classe appellation a été construite pour y classer les différents surnoms des pilotes. Il s'agit pas la donnée la plus indispensable pour répondre à la problématique mais elle peut être très utile pour comprendre le sujet de ces alias. Une table distincte est d'ailleurs nécessaire car un pilote peut avoir plusieurs dénominations. 


### Award et Award_event
Bien que ne correspondant pas exactement aux réponses nécessaires à la problématique, la question des décorations a été précisée. La raison principale est qu'il s'agit d'informations indiquées sur Wikipedia et qu'une analyse pourrait potentiellement les rendre pertinentes.



