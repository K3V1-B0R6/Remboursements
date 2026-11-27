# Remboursements

Tableau de bord de suivi de deux prêts familiaux : le prêt formation, puis le prêt immobilier.

- `index.html` : la page. Elle calcule tout (versements, échéancier, dates de fin) à partir des données et de la date du jour.
- `donnees.json` : le seul fichier à modifier. Il contient les paramètres (objectif mensuel, ASS, mensualités) et les écarts par rapport au prévisionnel (versements corrigés, remboursements ponctuels, pauses, date de début de contrat).

Tout versement ou remboursement prévu est considéré comme effectué une fois sa date passée, sauf correction dans `donnees.json`.

Publié avec GitHub Pages : chaque commit sur `main` met la page à jour.
