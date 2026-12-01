# Nina Carducci – Optimisation du site

Site vitrine de **Nina Carducci, photographe à Bordeaux**, débogué et optimisé dans le cadre du projet 4 de la formation Développeur Web d'OpenClassrooms.

🔗 **Site en ligne :** https://autumn-git.github.io/Projet4-Optimisation/

## Mission

- Déboguer la galerie (navigation de la modale et filtres par catégorie).
- Optimiser les performances et le SEO.
- Mettre en place le référencement local avec Schema.org.
- Ajouter les balises meta pour les réseaux sociaux (Open Graph et Twitter Card).
- Rendre le site accessible.
- Rédiger un rapport d'intervention avec un cahier de recette.

## Résultats Lighthouse (mode Ordinateur)

| Catégorie | Avant | Après |
| --- | --- | --- |
| Performances | 68 | 97 |
| Accessibilité | 68 | 100 |
| Bonnes pratiques | 100 | 100 |
| SEO | 73 | 100 |

## Principales modifications

**Débogage**
- Flèches de la modale : affichage de l'image suivante et précédente, avec retour au début et à la fin de la catégorie.
- Filtres : le bouton de la catégorie active est mis en valeur.

**Performances**
- Images converties en WebP et redimensionnées à leur taille d'affichage : de 29,4 Mo à 1,9 Mo, avec une qualité adaptée à un portfolio de photographe.
- Versions minifiées de Bootstrap, de `maugallery.js` et de `style.css`.
- Attribut `defer` sur tous les scripts.
- Suppression des fichiers inutilisés.

**SEO**
- Balise `<title>`, meta description et balise canonical.
- Un seul `<h1>` et une hiérarchie de titres logique.
- Balises sémantiques : `header`, `nav`, `main`, `section`, `figure`, `blockquote`.
- Attributs `alt` descriptifs.

**Référencement local et réseaux sociaux**
- Données structurées Schema.org (`LocalBusiness`) au format JSON-LD.
- Balises Open Graph, Twitter Card et image d'aperçu de 1200 × 630 px.

**Accessibilité**
- Langue de la page, labels du formulaire reliés aux champs, contrastes corrigés.
- Navigation complète au clavier : filtres, ouverture des images et flèches de la modale.

## Technologies

- HTML5, CSS3, JavaScript
- [jQuery 3.4.1](https://jquery.com/) : utilisé par le plugin de la galerie (`maugallery.js`)
- [Bootstrap 5.1.3](https://getbootstrap.com/docs/5.1/) : grille, carrousel, modale et filtres

## Structure du projet

```
index.html
assets/
├── bootstrap/          # Bootstrap minifié (CSS et JS) et ses fichiers .map
├── images/             # Images du site en WebP
├── maugallery.js       # Plugin de la galerie (source)
├── maugallery.min.js   # Version minifiée, chargée par le site
├── scripts.js          # Lancement de la galerie
├── style.css           # Styles du site (source)
└── style.min.css       # Version minifiée, chargée par le site
```

⚠️ Les fichiers `.min` sont ceux chargés par le site. Après chaque modification de `maugallery.js` ou de `style.css`, il faut régénérer la version minifiée correspondante.

## Lancer le projet en local

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/Autumn-Git/Projet4-Optimisation.git
   ```
2. Ouvrir le dossier dans VS Code.
3. Lancer `index.html` avec l'extension Live Server.

## Outils utilisés

Lighthouse, WAVE, validateurs W3C (HTML et CSS), test des résultats enrichis de Google, OpenGraph.xyz, Squoosh, Chrome DevTools.

## Auteur

Duchant Mayline – Projet réalisé dans le cadre de la formation Développeur Web d'OpenClassrooms.