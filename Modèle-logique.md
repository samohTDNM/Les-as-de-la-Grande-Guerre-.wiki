### Retranscription du modèle conceptuel sous forme relationnelle: 

person (pk_person, name, occupation_before, nationality, victories)

appellation (pk_appellation, nickname, fk_person)

birth (pk_birth, place_birth, date_birth, nation_birth, fk_person)

death (pk_death, place_death, date_death, nation_death, cause_death, fk_person)

unit (pk_unit, unit_name, allegiance)

aerial victory (pk_victory, fk_person, fk_plane, opponent, fk_opponent_plane, place)

membership (pk_membership, beginDate, endDate, fk_unit, fk_person)

award (pk_award, name_award, origin_award)

award_event (pk_award_event, date_award_event, fk_person, fk_award)






