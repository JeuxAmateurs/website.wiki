Spécifications des jeux
=======================

Les jeux appartiennent à la communauté. Chaque utilisateur est libre de créer une ou plusieurs fiche(s) concernant ses propres jeux.

Entité complète
---------------

- Nom (name)  
  string (100 ou moins ?)
- URI / Slug (slug)  
  string (taille légèrement supérieure à Nom)
- Courte description (description)
  string (255)
- Historique (bio ou autre ?)
  text (Markdown)
- Type (type)  
  ManyToOne avec une classe Type
- Catégorie (category)  
  ManyToOne/Many ? avec une classe Catégorie
- Plate-forme (platform)  
  ManyToMany avec une classe Platform
- Technologie (technology ?)  
  ManyToMany avec une classe Technology
- Version (version)  
  OneToMany avec une classe Version
- Date de sortie (releaseDate)
  Date (DateTime trop précis et inutile). Peut être nulle.
- Date de création de la fiche (createdAt)
  DateTime
- Date de mise à jour de la fiche (updateAt)
  DateTime


Type
----

- Nom (name)  
  Valeurs pré-existantes : 
    - Jeu libre (open-source)
    - Jeu amateur *(un mec, une petite équipe dans son garage)*
    - Jeu indépendant (si le projet a évolué vers de l'indé, on va pas le jeter quand même :O)

Catégorie
---------

- Nom (name)  
  Valeurs pré-existantes : 
    - Action
    - Aventure
    - ... À compléter ...

Platform
--------
À voir : versions des OS à part, ignorées ?

- Nom (name)
  string (20)
  Valeurs pré-existantes : 
    - Windows
    - Linux (détailler les distrib' ?)
    - OSX

Technology
----------
Point intéressant : Création d'une page wiki par technologie éditable par les utilisateurs du site (les membres).

- Nom (name)  
  string (50 ?)  
  Valeurs pré-existantes : aucune, seront crée avec les projets
- Description courte (description)  
  string (100 ?)
- Contenu de la page (contentDescription ?)  
  texte (Markdown)

Log
---
Un log est lié à un version d'un jeu et en précise une amélioration.

- Description (description) : type String (255)

Version
-------
Indique la version d'un jeu. Permet le versionnement du jeu, des médias et des news associées.

- Version (number)  
  String (15)
- Log (logs)  
  OneToMany avec Log

Questionnement
--------------

Que faire des jeux "importants" non présents sur le site ?  
Rétro-compatibilité importante ?