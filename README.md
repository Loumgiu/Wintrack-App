<img src="logo.png" width="112" alt="Logo de Wintrack">

# Wintrack

Contrôle Windows à distance avec les gestes de ta main, avec une simple webcam.

![La fenêtre de Wintrack : l'écart entre le pouce et l'index, deux réglages et la liste des gestes](apercu.png)

## Installer

1. Télécharge [`Wintrack-Installeur.exe`](https://github.com/Loumgiu/Wintrack-App/releases/latest/download/Wintrack-Installeur.exe) (1,2 Go : la dictée vocale est dedans).
2. Double-clique dessus. Il s'installe pour toi seul, sans droits administrateur.
3. Au premier lancement, Wintrack te montre comment régler ta main. Compte une minute.

Il faut Windows 11 et une webcam. L'installeur n'est pas signé : Windows peut afficher un avertissement. Clique alors sur
« Informations complémentaires », puis « Exécuter quand même ».

## Mettre à jour

Quand une version sort, Wintrack te prévient et un bouton bleu « Mettre à jour » apparaît dans sa fenêtre. Un clic
suffit : il télécharge, vérifie, installe et se rouvre. Tes réglages sont gardés. Les versions 1.0 et 1.1 n'ont pas ce
bouton : installe une fois la dernière à la main.

Le fichier `Wintrack-Setup-….exe` des versions sert à ces mises à jour : il est plus léger, sans la dictée.

## Gestes

| Geste | Effet |
|---|---|
| Bouger la main ouverte | Viser |
| Pincer (pouce et index) | Cliquer. Deux fois : double clic |
| Pincer et bouger | Déplacer, ou sélectionner |
| Joindre pouce et majeur, puis relâcher | Clic droit |
| Garder pouce et majeur joints | Menu rapide : copier, coller, entrée, pause… |
| Lever deux doigts, monter ou descendre | Défiler |
| Lever trois doigts, monter ou descendre | Zoomer |
| Bouger le poing fermé | Replacer la main sans rien déplacer |
| Signe du téléphone 🤙 (pouce et petit doigt tendus) | Dicter dans le champ de texte actif, en français ou en anglais |

`F7` recentre, `F8` met en pause, `F9` quitte.

## Vie privée

Tout est calculé sur ton PC. Aucune image et aucun son ne sont enregistrés ni envoyés. Wintrack ne va sur Internet que pour
regarder ici si une nouvelle version existe ; tu peux couper cette recherche dans Réglages > Mises à jour.

## Limites

- La dictée prend environ 1,7 Go sur le disque, et 2 Go de mémoire pendant qu'elle sert.
- Windows interdit de cliquer dans un programme lancé en administrateur.
- Le suivi du regard est expérimental, et éteint au départ.

Ce dépôt contient les installeurs, pas le code. Composants d'autres auteurs : [LICENCES-TIERCES.md](LICENCES-TIERCES.md).
