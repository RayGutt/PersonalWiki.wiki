# Visual TOM

## Command line commands:

```bash
# Gestion des moteurs
# estop/estart/epresent/eclear <env_name>

$ epresent TEST
Un moteur tourne sur cet environnement

$ estop TEST
Arret du moteur demande

$ epresent TEST
Aucun moteur ne tourne sur cet environnement

vtom@svdvtom01:~$ estart TEST
Moteur lance sur l'environnement TEST.

vtom@svdvtom01:~$ epresent TEST
Un moteur tourne sur cet environnement

$ eclear TEST # remise a 0 dans la base de l'ID d'un moteur - pas testé

```

