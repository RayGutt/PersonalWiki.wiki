# Visual TOM

## Command line commands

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

## Installation de l'IHM sous LINUX

Copier le fichier INSTALLATIONS/SERVEUR/LINUX/VT-SES-LINUX/VT-SES-LINUX.62.Z qui se trouve sur CD dans le répertoire où l'on veut installer l'IHM VTOM.

```bash
$ uncompress VT-SES-LINUX.62.Z
$ tar xvf VT-SES-LINUX.62
# Suppression des répertoires inutiles
$ rm -fr admin/ bases/ doc/ install/ sgbd/ VT-SES-LINUX.62  www/
```

Dans le répertoire visual, modifier le script vtom ainsi:

```bash
#!/bin/ksh
TOM_VISUAL=/home/matthieu/vtom
cd $TOM_VISUAL
/usr/lib/jvm/java-8-openjdk-amd64/bin/java -Duser.language=fr -Duser.country=FR -Dfile.encoding=UTF-8 -Xms128m -Xmx512m -jar $TOM_VISUAL/VtomXvision.jar
```

