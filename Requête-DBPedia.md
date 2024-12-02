# Liste des requêtes 


Il n'existe pas une liste complète des as de la Première Guerre mondiale. En réalité, les listes sont faites par pays, il faut donc les joindres.
De manière générale, les listes DBPedia sont très fragmentaires. 




   PREFIX dbr: <http://dbpedia.org/resource/>
   PREFIX dbp: <http://dbpedia.org/property/>
   PREFIX dbo: <http://dbpedia.org/ontology/>
   PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
   PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

   SELECT ?o1 (MIN(?birthYear) AS ?birthYear) ?target (str(?label) as ?name)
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
           dbp:occupation | dbo:occupation ?target.
       ?target rdfs:label ?label.
       BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)
       FILTER (LANG(?label) = 'en')
   }
   GROUP BY ?o1 ?target ?label
   ORDER BY ?birthYear