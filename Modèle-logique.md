### Retranscription du modèle conceptuel sous forme relationnelle: 

person (pk_person, name, occupation_before, nationality, victories, fk_birth, fk_death)

appellation (pk_appellation, nickname, fk_person)

birth (pk_birth, place_birth, date_birth, nation_birth)

death (pk_death, place_death, date_death, nation_death, cause_death)

unit (pk_unit, unit_name, allegiance)

aircraft (pk_aircraft, name, type, number_produced, max_speed (km/h), engine_power (hp), crew_number, weight (kg), armament, manufacturer)

**aerial victory (pk_victory, fk_person, victory_date, location, fk_aircraft, fk_unit, enemy 1, enemy 2, fk_enemy_aircraft, fk_unit_enemy)**

membership (pk_membership, beginDate, endDate, fk_unit, fk_person)

award (pk_award, name_award, origin_award)

award_event (pk_award_event, date_award_event, fk_person, fk_award)



### Commentaires

**1. Table "Aerial victory"**

La table centrale du modèle est "Aerial Victory", en raison du nombre élevé de clés étrangères qui y sont référencées. C'est cette table qui structure et relie les autres entités, lui conférant un rôle clé dans l'organisation des données.

Il a été décidé d’enregistrer directement les noms des pilotes ennemis, plutôt que d'utiliser une clé étrangère. Cette approche se justifie par le fait que la plupart des pilotes abattus n'étaient pas des As et n’apparaissent donc pas dans la liste des pilotes enregistrés.

De plus, les ennemis sont stockés sous forme de propriétés individuelles plutôt qu'en relation, car une victoire implique généralement un ou deux adversaires, rarement plus. Dans les cas exceptionnels où le nombre d'ennemis dépasserait cette limite, une vue pourrait être utilisée pour organiser et optimiser les données sans altérer la structure initiale.

En outre, cette surtout cette table (en plus de celle de person) qui permettrait de répondre à la problématique. 


**2. Table "death"**

La mort des individus a été séparée en tant que classe distincte. L'idée est que cela peut faciliter la divisation entre ceux mort pendant la guerre au combat et les autres.


**3. Table "aircraft"**

Il s'agit de la table la plus fournie en propriété. La personne ainsi que l'avion utilisé et ennemi sont le résultat d'une clef étrangère.
Comme le pilote ennemi n'est pas forcément un as, il ne s'agit pas d'une foreign key "person". Le cas échéant, une vue peut être créée pour établit les as victimes d'autres as. 

