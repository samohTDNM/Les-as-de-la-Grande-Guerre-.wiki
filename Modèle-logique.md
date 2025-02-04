### Retranscription du modèle conceptuel sous forme relationnelle: 

person (pk_person, name, occupation_before, nationality, victories)

appellation (pk_appellation, nickname, fk_person)

birth (pk_birth, place_birth, date_birth, nation_birth, fk_person)

death (pk_death, place_death, date_death, nation_death, cause_death, fk_person)

unit (pk_unit, unit_name, allegiance)

aircraft (pk_aircraft, name, type, number_produced, max_speed (km/h), engine_power (hp), crew_number, weight (kg), armament, manufacturer)

aerial victory (pk_victory, fk_person, victory_date, location, fk_aircraft, fk_unit, enemy 1, enemy 2, fk_enemy_aircraft, fk_unit_enemy)

membership (pk_membership, beginDate, endDate, fk_unit, fk_person)

award (pk_award, name_award, origin_award)

award_event (pk_award_event, date_award_event, fk_person, fk_award)






