# Liste des requêtes 


Il n'existe pas une liste complète des as de la Première Guerre mondiale. En réalité, les listes sont faites par pays, il faut donc les joindres.



            PREFIX dbr: <http://dbpedia.org/resource/>
            PREFIX dbp: <http://dbpedia.org/property/>
            PREFIX dbo: <http://dbpedia.org/ontology/>
            PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
            PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

            SELECT ?o1 (MIN(?birthYear) AS ?birthYear) (str(?label) AS ?name)
            WHERE {
                {
                    dbr:List_of_World_War_I_flying_aces_from_Germany ?p ?o1.
                }
                UNION
                {
                    dbr:List_of_World_War_I_flying_aces_from_the_Russian_Empire ?p ?o1.
                }
                UNION
                {
                    dbr:List_of_World_War_I_aces_from_Australia ?p ?o1.
                }
                UNION
                {
                    dbr:List_of_World_War_I_flying_aces_from_the_British_Empire ?p ?o1.
                }
                UNION
                {
                    dbr:List_of_World_War_I_flying_aces_from_France ?p ?o1.
                }
                UNION
                {
                    dbr:List_of_World_War_I_flying_aces_from_Austria-Hungary ?p ?o1.
                }
                UNION
                {
                    dbr:List_of_World_War_I_aces_from_Canada ?p ?o1.
                }

                ?o1 a dbo:Person;
                    dbp:birthDate | dbo:birthDate ?birthDate;
                    rdfs:label ?label.
                BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
                FILTER (LANG(?label) = 'en')
            }
            GROUP BY ?o1 ?label
            ORDER BY ?birthYear


Cette query nous permet de compter le nombre total d'individu que nous avons regrouper dans la table "total_aces":

        SELECT COUNT(*) AS total_individuals
        FROM total_aces ;

La liste est alors trop longue (1020 individus). Il convient de créer des tables par nation belligérante.  Voici un simple exemple de comment utiliser la même requête DBpedia pour une seule nation (Allemagne):

            PREFIX dbr: <http://dbpedia.org/resource/>
            PREFIX dbp: <http://dbpedia.org/property/>
            PREFIX dbo: <http://dbpedia.org/ontology/>
            PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
            PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

            SELECT ?o1 (MIN(?birthYear) AS ?birthYear) (str(?label) AS ?name)
            WHERE {
              
                    dbr:List_of_World_War_I_flying_aces_from_Germany ?p ?o1.

                ?o1 a dbo:Person;
                    dbp:birthDate | dbo:birthDate ?birthDate;
                    rdfs:label ?label.
                BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
                FILTER (LANG(?label) = 'en')
            }
            GROUP BY ?o1 ?label
            ORDER BY ?birthYear


En plus, voici une simple requête SQL qui peut être utilisée pour déterminer le nombre de naissances par années: 

            SELECT birthYear, COUNT(*) AS eff
            FROM German_aces
            GROUP BY birthYear
            ORDER BY COUNT(*);

Ainsi qu'une autre autre qui permet de vérifier qu'il n'y ait pas de doublon: 


        SELECT name, COUNT(*) AS occurrences
        FROM German_aces
        GROUP BY name
        HAVING COUNT(*) > 1;

Comme le résultat est nul, il n'y a pas de doublon 


Il existe également un nombre d'individus pour lesquels la date de naissance n'est pas notée, avec ce code appliqué à la base total, le nombre peut être déterminé: 

        SELECT name
        FROM total_aces
        WHERE birthYear IS NULL OR birthYear = '';

Nous arrivons alors à seulement 26 individus (26 lignes, pas besoin d'utiliser COUNT).


