# Nuzlocke LoL

**Un champion, une vie.** Le compagnon Nuzlocke pour League of Legends : une petite appli Windows qui se branche toute seule sur ton client LoL, suit tes parties et applique les règles du Nuzlocke à ta place.

## Télécharger

👉 **[Télécharger la dernière version (NuzlockeLoL.exe)](https://github.com/dznadzadzad/nuzlocke-lol/releases/latest)**

1. Télécharge `NuzlockeLoL.exe` dans la dernière version (section *Assets*).
2. Double-clique dessus. Rien à installer : l'appli s'ouvre et se connecte à League of Legends toute seule.
3. Windows peut afficher « Windows a protégé votre ordinateur » (l'exe n'est pas signé) : clique sur **Informations complémentaires › Exécuter quand même**.
4. Pour voir l'overlay par-dessus le jeu, mets LoL en **Plein écran fenêtré / Sans bordure**.

L'appli te prévient toute seule quand une nouvelle version sort.

## Les 4 modes

| Mode | Départ | Règle |
|---|---|---|
| Partie normale | un starter | victoire = survie, défaite = KO définitif |
| Classée | un starter | pareil, et une capture tous les 100 LP |
| ARAM Mayhem | tout le roster (ou 40 / 80 au hasard) | chaque défaite élimine le champion joué |
| Arena | tout le roster | top 4 = survie, 5e à 8e = KO |

## Ce qu'il y a dedans

- **Captures** : une capture toutes les 3 victoires (100 LP en classée), 3 champions proposés, équipe de 6 et le reste au PC. Et 6,9 % de chances de capturer chaque champion que tu tues en jeu.
- **Défis des champions d'arène** : toutes les 10 victoires, un défi (build, score ou champion imposé). 8 badges = Maître de la Ligue.
- **Natures et chromatiques** : Radin, Fragile, Jaloux, Traître, Chasseur… et 1 % de captures chromatiques.
- **Builds imposés** selon la classe du champion, avec 15 % de builds hors méta (mais jouables).
- **Fatigue et délaissé** : on ne spam pas le même champion, et un champion oublié peut partir.
- **Pièces, marchand, objets, événements** : Totem de résurrection, Bouclier de Zhonya, Pacte maudit, champion sauvage…
- **Difficulté au choix** : Hardcore, Facile, Mort sur KDA, Double peine, objectif de fin de run.
- **Dernière chance** quand toute l'équipe tombe.
- **Profil de dresseur** : niveaux, succès, titres, cadres de portrait, Pokédex de toutes tes runs.
- **Stats** : courbes, records, générique de fin, cimetière, image récap à partager.
- **Discord** : récap avec commentateur, image, envoi automatique par webhook.
- **Overlay** discret par-dessus LoL (captures, KO, build imposé) et overlay OBS pour les streams.

## Tes données

Tout reste sur ton PC. Une sauvegarde automatique est faite dans `Documents\NuzlockeLoL` (une copie par jour, gardée 10 jours). L'appli ne lit que ton client LoL local, rien n'est envoyé ailleurs, sauf sur Discord si tu configures un webhook.

## Un souci ?

Envoie le fichier `%TEMP%\nuzlocke-lol.log` (colle ce chemin dans l'explorateur Windows) avec une capture d'écran.
