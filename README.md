# Soirée plateau

Jeu de plateau de soirée entre potes, de 3 à 8 joueurs, chacun sur son téléphone.

- Un joueur touche « Lancer la partie » et reçoit un code de 4 lettres.
- Les autres entrent le code (ou ouvrent le lien `?p=CODE`).
- Le plateau est commun et se met à jour en direct ; chaque joueur garde sa main secrète (5 cartes vertes, 3 violettes au départ).

Application web statique (HTML/JS), hébergée sur GitHub Pages. La connexion entre téléphones passe par WebRTC avec [PeerJS](https://peerjs.com) (serveur public gratuit de PeerJS pour la mise en relation).

Les cartes vertes et violettes sont des exemples en attendant les vraies.
