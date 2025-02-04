### Retranscription du modèle conceptuel sous forme relationnelle: 

person (pk_person, name, occupation_before, nationality, victories)

appellation (pk_appellation, nickname, fk_person)

birth (pk_birth, place_birth, date_birth, nation_birth, fk_person)

death (pk_death, place_death, date_death, nation_death, cause_death, fk_person)

unit (pk_unit, unit_name, allegiance)

aircraft (pk_aircraft, name, type, number_produced, max_speed (km/h), engine_power (hp), crew_number, weight (kg), armament, manufacturer)

**aerial victory (pk_victory, fk_person, victory_date, location, fk_aircraft, fk_unit, enemy 1, enemy 2, fk_enemy_aircraft, fk_unit_enemy)**

membership (pk_membership, beginDate, endDate, fk_unit, fk_person)

award (pk_award, name_award, origin_award)

award_event (pk_award_event, date_award_event, fk_person, fk_award)



### Commentaires

La table centrale est sans équivoque celle de "aerial victory". Ceci est notamment dû au nombre élevé de clefs étrangère. En effet, c'est ici que la majorité des autres tables font sens. Il a été choisi de lister le nom des ennemis et non pas d'utiliser une clef étrangère. Ceci s'explique par le fait que beaucoup de "victimes" ne sont pas des as et ne se retrouvent donc pas dans la liste. Aussi, il a été choisi de citer les ennemis sont la forme de propriété. Le choix s'explique par le fait qu'il s'agit généralement de une ou deux personnes, presque jamais plus. Le cas échéant, la table pour être "nettoyée" par une vue. 



