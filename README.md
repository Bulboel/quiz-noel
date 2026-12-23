# Quiz de Noël

Quiz en direct pour la famille : 571 questions en 17 thèmes, dont Harry Potter, Famille et Amis, chrono réglable, piège à tricheurs, photos des joueurs, classement et vue télé.

**Jouer :** https://bulboel.github.io/quiz-noel/

- **Animateur :** ouvrir le site, toucher « Je suis l'animateur », puis « Inviter la famille ».
- **Joueurs :** scanner le QR code ou ouvrir le lien, entrer un prénom. Aucun compte.
- **Télé :** « Copier le lien télé » depuis la salle d'attente.

## Fichiers

- `index.html` : tout le jeu, questions comprises
- `firebase-config.js` : connexion en temps réel. La base Firebase est partagée avec [Hacko](https://github.com/Bulboel/Hacko), dans des salles séparées `rooms/QUIZ-XXXXX`. Les règles d'accès sont dans le dépôt Hacko (`database.rules.json`).

Les questions personnelles et les réglages restent sur l'appareil de l'animateur.
