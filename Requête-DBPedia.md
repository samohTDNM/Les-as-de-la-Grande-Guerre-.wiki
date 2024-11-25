# Liste des requêtes 


> PREFIX dbr: <http://dbpedia.org/resource/>
> PREFIX dbo: <http://dbpedia.org/ontology/>

> SELECT DISTINCT ?thing_1 ?birthDate
> WHERE { ?thing_1 dbo:militaryBranch dbr:Luftstreitkräfte .
>      OPTIONAL { 
>                 ?thing_1 dbo:birthYear ?birthDate .
>                 }
>        }