# GIF Animer - Pascal Delfosse - Site hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 3200_H_Gif_Animer »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/3200_H_Gif_Animer/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · code : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | sous-dossiers (non versionnés) : 32 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


## Ouverture
Double-cliquez sur `index.html` a la racine pour entrer dans le site.
Toutes les pages s'ouvrent dans n'importe quel navigateur recent (Chrome, Firefox, Edge), sans connexion internet requise.

## Arborescence
```
index.html                       Accueil racine (hub)
image/
  01/ ... 32/                    32 bobines de 100 GIF
    index.html                   Page 1/2 (50 GIF)
    page-2.html                  Page 2/2 (50 GIF)
    *.gif                        Les 100 GIF du dossier
musique/
  index.html                     Lecteur musique (ouvert en popup)
  Musique (1).mp3 ... (7).mp3    7 pistes audio
README.md                        Ce fichier
_menu_targets.json               Mapping des URL du menu principal (memorisation cross-build)
```

## Fonctionnalites
- **Trois menus centres** sur chaque page : menu principal (11 entrees vers le site Pascal Delfosse), menu social (5 reseaux), barre d'outils (Musique, Police, Accueil, Theme).
- **Lightbox** : cliquez sur une vignette pour l'afficher en grand. Fleches gauche/droite pour naviguer, Echap pour fermer.
- **Lecteur musique** : le bouton "Musique" ouvre une fenetre popup (480x380) qui reste ouverte pendant la navigation. La musique continue.
- **Police** : 5 polices au cycle (Special Elite, Courier, Georgia, Trebuchet, Verdana). Selection memorisee via localStorage.
- **Theme clair / sombre** : bascule a la volee, memorisee via localStorage. Les vignettes conservent un fond clair en mode sombre pour que les GIF restent toujours lisibles.
- **Pagination** : 50 GIF max par page, navigation Precedent / numero / Suivant.

## Ressources externes
Les feuilles de style et le favicon sont charges depuis filedn.eu (site Pascal Delfosse). Si la connexion est coupee, ces ressources echouent silencieusement (`onerror="this.remove()"`) ; le site continue de fonctionner grace au CSS et JS integralement inlines dans chaque page HTML. Le script `menu.js` distant n'est pas inclus car il ecrasait la barre d'outils via `header.innerHTML`. Le menu principal est reproduit en HTML inline a la place.

## Table de mapping du menu principal (verifiee HTTP 200 le 2026-06-03)
| Label menu | URL retenue | Statut HTTP verifie | Source du mapping |
|---|---|---|---|
| Accueil | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html | 200 | racine |
| Menu Rapide | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/proget/index.html | 200 | proget (alias Menu Rapide vu dans menu.js) |
| Aleatoire | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/sitealeatoire/index.html | 200 | match index_links.js |
| Mes Bannieres | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Bannieres_De_Pascal/index.html | 200 | match index_links.js |
| Musique Pascal | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/La_Musique_Libre/index.html | 200 | match index_links.js |
| Menu Sociaux | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/menusociaux/index.html | 200 | match index_links.js |
| Mon Arts | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Toiles_De_Pascal/index.html | 200 | match index_links.js |
| Video en ligne | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Video_En_Ligne/index.html | 200 | match index_links.js |
| Clips Video | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/clipenligne/index.html | 200 | match index_links.js |
| Folie De Pascal | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Index_De_Folie_De_Pascal/index.html | 200 | match index_links.js |
| Illution Optique | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/300_illusions_Optiques/index.html | 200 | match index_links.js |

Les 11 entrees ont ete testees avec une requete HTTP HEAD a la generation. Les URL correspondent au catalogue declare dans `index_links.js` (la seule source de verite du site Pascal Delfosse). Le fichier `_menu_targets.json` conserve ce mapping pour comparaison aux builds futurs.

## Recapitulatif chiffre
- Bobines (sous-dossiers d'images) : **32**
- GIF animes indexes : **3200**
- Pistes audio : **8**
- Pages HTML produites : **66** (1 racine + 64 pages images + 1 lecteur musique)
