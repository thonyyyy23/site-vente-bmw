# Apex Bavaria – Site vitrine BMW M4

Projet 2 du cours HTML & CSS (L1 Informatique).

- **Étudiant :** NOM Prénom *(à remplacer)*
- **Sujet choisi :** concession fictive « Apex Bavaria », spécialisée dans la vente et les informations sur les BMW M, avec la **BMW M4** comme voiture phare.
- **Lien Vercel :** https://nom-du-projet.vercel.app *(à remplacer après le déploiement)*
- **Dépôt Git :** https://github.com/votre-compte/site-vitrine-nom-prenom *(à remplacer)*

## Pages

| Page | Fichier | Contenu |
|------|---------|---------|
| Accueil | `index.html` | Présentation, chiffres clés, appel à l’action |
| Modèles et prix | `pages/carte.html` | Tableau des BMW M avec prix, services |
| Focus M4 | `pages/m4.html` | Fiche technique et histoire de la M4 |
| Galerie | `pages/galerie.html` | 8 images (6 couleurs, calandre, jante) |
| Contact | `pages/contact.html` | Formulaire, coordonnées, horaires |

## Structure

```
site-vitrine-nom-prenom/
├── index.html
├── README.md
├── pages/        carte, m4, galerie, contact
├── css/          style.css (unique feuille de style)
├── images/       illustrations SVG
└── .gitignore
```

## Techniques utilisées

- HTML sémantique : `header`, `nav`, `main`, `section`, `article`, `figure`, `footer`
- Un seul fichier CSS, aucun style en ligne
- Variables CSS dans `:root` pour la palette (couleurs M : bleu clair, bleu foncé, rouge)
- Flexbox et Grid pour la mise en page
- Responsive : media queries à 900 px (tablette) et 600 px (mobile)
- Effets `:hover` avec `transition` sur les liens, boutons, cartes et images

## Remarques

Les prix, adresses et coordonnées sont **fictifs**. Les images sont des illustrations SVG dessinées pour le projet. Site sans lien avec BMW AG.

## Déploiement

Site statique déployé sur Vercel depuis le dépôt GitHub (aucune configuration).
