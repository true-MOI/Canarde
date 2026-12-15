# Canardé

*La cabane est occupée. Les pigeons sont prévenus.*

Canardé est un petit jeu pour Windows qui vit sur ton bureau. Des pigeons (ou des canards,
des mouettes, des corbeaux...) viennent se poser sur tes fenêtres et ta barre des tâches.
Une petite cabane de toilettes attend dans un coin de l'écran : un tireur en sort pour les
chasser, et il ne rentre qu'une fois le calme revenu.

Le jeu peut aussi servir de messagerie entre amis : tes lettres partent à tire-d'aile, et
c'est un pigeon voyageur qui vient les poser sur l'écran de ton ami.

## Télécharger et installer

1. Dans **Releases** (à droite sur cette page), télécharge le fichier `Canarde-X.Y.zip`
   de la dernière version.
2. Décompresse-le où tu veux, par exemple dans *Documents*.
3. Lance `Canarde.exe` dans le dossier `Canarde`.

Il n'y a rien à installer. Au premier lancement, Canardé s'inscrit au démarrage de Windows
(tu peux le désactiver dans les paramètres). Le jeu se règle depuis son icône dans la zone
de notification, en bas à droite : clic droit, puis **Paramètres**.

Windows SmartScreen peut avertir au premier lancement, parce que le jeu n'est pas signé :
clique sur **Informations complémentaires** puis **Exécuter quand même**.

## Mettre à jour

À partir de la version 1.10, plus besoin de retélécharger le jeu : dans les
**Paramètres**, le bouton **Rechercher une mise à jour** devient **Installer la version X**
quand une nouvelle version est publiée ici. Le jeu se télécharge, se remplace et se relance
tout seul. Il vérifie aussi de lui-même une fois par jour (option désactivable).

Si tu as une version plus ancienne que la 1.10, télécharge une dernière fois le zip et
remplace le dossier du jeu par le nouveau.

Tes réglages, tes amis et tes skins sont gardés à part, dans `%APPDATA%\Canarde` : une mise
à jour n'y touche jamais.

## Ce qu'on y trouve

- **Des oiseaux sur ton bureau** : pigeons, canards, mouettes, corbeaux, moineaux,
  perroquets, ou un peu de tout. Ils arrivent par vagues et se posent sur les fenêtres.
- **Des tireurs au choix** : l'ogre et son lance-pierres, la mamie et ses pantoufles,
  l'épouvantail et ses navets, l'archer, la basketteuse et ses ballons, l'acrobate
  élastique dont les poings partent au bout de ses bras, et la sorcière et sa baguette.
- **Deux styles de dessin** : lisse ou pixel art.
- **Le mode envahissant**, pour ceux qui aiment vivre dangereusement.
- **Des skins** : remplace le tireur par tes propres images, avec un éditeur pour animer
  ses bras et ses jambes.
- **Les pigeons voyageurs** : ajoute des amis avec un code d'invitation et écris-leur.
  Les lettres arrivent dans l'ordre où elles ont été écrites, même si tu les ouvres plus
  tard.
- **Le mode « seulement les pigeons voyageurs »**, pour garder la messagerie sans le jeu.

## Les pigeons voyageurs et ta vie privée

Les lettres passent par le service public [ntfy.sh](https://ntfy.sh). Elles sont chiffrées
sur ton ordinateur avant de partir, avec la clé de ton ami (transmise dans son code
d'invitation) : quelqu'un qui tomberait dessus sur ntfy.sh ne lirait qu'une suite de
caractères. C'est un chiffrement simple, fait pour des messages entre amis, pas un
coffre-fort : n'y mets pas de mots de passe ni de secrets, et ne partage ton code
d'invitation qu'avec tes amis.

Aucun compte n'est nécessaire, et tes amis ne voient que le pseudo que tu choisis.

## Désinstaller

1. Dans les paramètres, décoche le lancement au démarrage de Windows, puis quitte le jeu
   (clic droit sur l'icône, **Quitter**).
2. Supprime le dossier du jeu.
3. Si tu veux aussi effacer tes réglages et tes amis, supprime `%APPDATA%\Canarde`.

## Configuration requise

Windows 10 ou 11, 64 bits.
