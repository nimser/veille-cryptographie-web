# Courbes elliptiques : découvertes et migrations

Veille technologique pour développeurs sur la cryptographie à courbes elliptiques et la migration post-quantique, décembre 2026.

Site en ligne : https://nimser.github.io/veille-cryptographie-web/

Le site est écrit en HTML et en CSS, sans JavaScript. Il reste lisible si on désactive le CSS.

## Organisation des fichiers

| Fichier | Contenu |
| --- | --- |
| `index.html` | Accueil : titre, filtres et liste des notes |
| `notes/<note>/index.html` | Une page par note |
| `sources/<source>/index.html` | La liste filtrée sur une source |
| `sources/<source>/<note>/index.html` | Une note, avec le filtre de sa source actif |
| `base.css` | Couleurs, typographie, liens, définitions et schémas |
| `style.css` | Mise en page, menu et transitions entre pages |

Chaque page est un dossier qui contient un `index.html`. Le lien `notes/bn254/` ouvre donc `notes/bn254/index.html`.

## Ce qu’on peut observer

- **Filtres en liens.** Chaque filtre est une page. Le filtre choisi reste dans l’URL et `aria-current` marque le filtre actif.
- **Transitions entre pages.** `@view-transition` et `view-transition-name`, dans `style.css`, font glisser le menu et les titres d’une page à l’autre.
- **Définitions en popover.** Un bouton `popovertarget` ouvre un `<div popover>` sans JavaScript.
- **Schémas interactifs.** Des boutons radio changent l’affichage grâce au sélecteur `:has()`. Dans les arbres des notes Bitcoin et Let’s Encrypt, les radios sélectionnent un cas de vérification. Les verdicts restent lisibles les uns à la suite des autres sans CSS.
- **Navigation au clavier.** L’attribut `focusgroup` fait des filtres, de la liste des notes et des liens de bas de page un seul arrêt de la touche Tab chacun, parcouru ensuite avec les flèches. Il fonctionne dans Chrome 155 ou plus récent, et les navigateurs qui ne le connaissent pas l’ignorent. Une légende repliable, en `<details>`, rappelle les touches à la fin du menu.
- **Accessibilité.** Le lien d’évitement est le premier arrêt de la touche Tab. Le menu contient deux `<nav>`, chacune nommée par `aria-label` ou `aria-labelledby` pour les lecteurs d’écran. Les titres sont hiérarchisés et les animations s’arrêtent si on demande moins de mouvement.

Des commentaires dans le HTML et le CSS expliquent les passages moins courants.

## Ouvrir le site sur sa machine

Les liens pointent vers des dossiers. Ouvrir `index.html` en double-cliquant affiche alors la liste des fichiers au lieu des pages. Utilisez plutôt un petit serveur local, par exemple l’extension Live Server de VS Code, ou dans un terminal à la racine du dépôt :

```sh
python3 -m http.server 8000
```

puis ouvrez http://localhost:8000/.
