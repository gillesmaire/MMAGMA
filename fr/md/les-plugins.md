# Les plugins

Les plugins sont écrits en Python et permettent d'effectuer des tâches appelées 
à l'intérieur d'un fichier MMA.

Un document intitué Writing Plugins est disponible sur le site de MMA.

Les plugis sont reconnaissables dans un fichier MMA par la présence du caractère
@ en premier caractère du nom du plugin.

Ces plugins peuvent appeler des fonction MMA mais également d'autres programmes.

Chaque plugin doit contenir un répertoire donc le nom est celui du plugin.

Le nom du plugin sera de la forme @nom ou @Nom 

Le répertoire contenant le plugin et dont le nom est le nom du plugin doit contenir
un fichier python dont le nom est plugin.py.

Cela donne 
