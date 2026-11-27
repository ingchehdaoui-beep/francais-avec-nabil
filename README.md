# الفرنسية مع نبيل : site de démonstration

Démo de site web pour le professeur Nabil, de la page Facebook [profnabil2022](https://www.facebook.com/profnabil2022) et de la chaîne YouTube [@lefrancaisavecnabil](https://www.youtube.com/@lefrancaisavecnabil).

## Contenu

- **Test de niveau :** 10 questions. Il donne un niveau, ouvre le parcours adapté et pré-remplit l'inscription.
- **4 parcours** construits avec 29 vidéos YouTube du professeur : lecture, être et avoir, présent, temps. Chaque vidéo a une couverture dessinée en SVG, et la progression est enregistrée dans le navigateur.
- **Formations :** 3 niveaux, donnés à titre d'exemple. Les noms, durées et prix restent à fixer par le professeur.
- **Inscription :** le formulaire génère un message WhatsApp déjà rédigé.
- **Assistant :** il répond aux questions prévues à l'avance et reconnaît des mots-clés en arabe, en darija (y compris en lettres latines) et en français.
- **FAQ :** elle reprend les réponses de l'assistant.

## Technique

Le site tient dans un seul fichier statique, `index.html`, sans dépendance. Seules les polices Cairo et Fraunces sont chargées depuis Google Fonts. Il est prêt à être déployé sur Netlify ou GitHub Pages.

## À modifier

- `PATHS` : parcours et vidéos (identifiant YouTube, titre, mot clé de la couverture, thème).
- `KB` : questions et réponses de l'assistant. Toutes doivent être validées par le professeur.
- `WA` : numéro WhatsApp.
