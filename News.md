News
====
Est écrite par une équipe de développement à propos de son jeu ou par l'équipe rédactionnelle.

- Titre (title) : type String (255, moins ?)
- Contenu (content) : type Text
- Auteur (author) : ManyToOne/Many ? avec User
- Jeu (ownedGame) : ManyToOne avec Game
- Jeux (mentionedGames) : ManyToMany Collection de Game
- Date de création (createdAt) : type Date
- Date de mise à jour (updatedAt) : type Date