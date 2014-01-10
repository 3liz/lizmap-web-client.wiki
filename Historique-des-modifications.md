Version 2.9.0 
==============

Interface
----------

* Traduction - Ajout de l'Espagnol pour le client Web.
* Thèmes - Simplification des fichiers de configuration des thèmes.

Nouvelles fonctionnalités
-------------------------

* Accueil - Ajout d'un bouton pour afficher les métadonnées de chaque projet
* Accueil - Possibilité de masquer un projet via une case à cocher du plugin
* Localiser par couche - Autocomplétion et possibilité d'avoir des listes hiérarchiques (par ex département/communes)
* Carte - Option pour choisir l'emprise initiale de la carte
* Carte - Fonds : Ajout des cartes Bing , OpenCycleMap et du Géoportail IGN (Scans, Plan, Orthophotos)
* Carte - Fonds : Possibilité d'ajouter des couches d'autres projets Lizmap
* Carte - Ajout d'un permalien pour partager l'emprise actuelle et les couches actives de la carte.
* Carte - Utilisation de la couleur de fond du projet QGIS comme couleur de fond de la carte Web
* Impression - Possibilité de choisir l'échelle d'impression
* Impression - Tous les composeurs d'impression publiés sont utilisables dans la carte Web.
* Filtrage des données par utilisateur - les objets des couches vectorielles peuvent être filtrée via le(s) groupe(s)
* Timemanager - animation dynamique de données vectorielles sur la carte web (comme un lecteur vidéo)

Améliorations
-------------------------

* Service - Meilleure inter-opérabilité (insensibilité à la casse des paramètres WMS/WFS et des valeurs)
* Service - Lizmap peut être utilisé comme proxy WMS/WFS pour protéger les accès depuis un client WMS via la gestion de droit
* Accueil - L'ordre des répertoires Lizmap se fait par l'identifiant de chaque répertoire.
* Carte - Optimisation : possibilité d'utiliser le multi-domaine pour télécharger les tuiles dans la carte.
* Carte - Géolocalisation : 2 bouton permettent de se positionner avec le GPS une fois ou régulièrement.
* Carte - Amélioration de la gestion des projections
* Admin - Logs : ajout d'un bouton pour exporter les logs au format CSV
* Ajout d'outils pour pouvoir utiliser Lizmap dans une application PhoneGap (AJAX)
* Popups - Utilisation du titre des couches + meilleure comportement sur différents navigateurs.
* Edition - ajout du support du type "Valeurs relationnelles" pour les champs de formulaire.
* Edition - Gestion des vues PostGIS + gestion des filtres WHERE

Bugs
------------

* Le zoom par rectangle désactivait les popups d'information - #25
* meilleures redirection suite au login, aux erreurs (projet non trouvé, etc.) - #21
* Formulaire d'inscription - meilleure gestion des erreurs
* Edition - prise en compte des emprises avec des valeurs négatives
* Légende - correction d'une erreur sur le lien de métadonnées (le (i) )


Toutes les modifications du code sont consultables ici : 
https://github.com/3liz/lizCarte-web-client/compare/2.8.1...2.9.0