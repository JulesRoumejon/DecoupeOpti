# Decoupe opti
## Cahier des charges

### I. Contexte et objectifs
#### 1. Contexte
Le but de ce projet est de permettre aux utilisateurs de pouvoir optimiser facilement l'agencement de formes
secondaires dans une forme principale.

L'emploi du logiciel n'est pas fixé à un seul domaine mais il sera concu de manière à faciliter la planification de la découpe de pièces dans une planche.  
Des projets pourront être créés afin de manipuler une ou plusieurs formes principales.  
Ces dernières pourront également être appelées "planches" et les formes secondaires, "pièces.  

Le logiciel sera premièrement très général et visera avec le temps une spécification plus poussée.  
Il sera développé principalement dans le language Java.

2. Résumé des objectifs

Les projets présents dans l'application pourront être nombreux.
Un projet pourra être exporté et importé à partir d'un fichier.
Le logiciel pemettra d'exporter un projet en image qui servira de plan de la découpe.
L'application pourra gérer plusieurs profils en local.

### II. Exigences fonctionelles
1. Projet

Un projet est un environnement pouvant contenir une ou plusieurs planches pouvant elles-mêmes contenir une ou plusieurs pièces.
Il possède un Nom, par défaut auto-incrémenté et est daté avec sa date de création et ses dernières modifications.

Il sera possible de consulter l'historique des dates de modification d'un projet.

2. Corbeille

Une corbeille sera présente et permettra de conserver et consulter les tentatives supprimées.
Il sera possible de restaurer un projet présent dans la corbeille.
Il sera également possible de supprimer définitivement un projet depuis celle-ci.
Un projet présent dans la corbeille sera supprimé 30 jours après y avoir été placé.
