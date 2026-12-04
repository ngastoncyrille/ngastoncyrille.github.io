# Portfolio de NEBIE Gaston Cyrille

Ingénieur hydrologue · Gestion des risques et des catastrophes · Science des données appliquée à l'eau.

Site en ligne : https://ngastoncyrille.github.io

Le site est construit avec [Quarto](https://quarto.org) et [R](https://www.r-project.org), puis publié sur GitHub Pages par GitHub Actions à chaque `push` sur `main`.

## Pages

| Fichier | Page |
|---------|------|
| `index.qmd` | Accueil : présentation, chiffres clés, distinctions |
| `about.qmd` | Profil : parcours, expériences, compétences, carte des interventions (leaflet), certifications, langues |
| `projects/index.qmd` | Travaux : missions, outils et R&D, formations |
| `projects/ml-aquifere.qmd` | Fiche sur la cartographie du potentiel aquifère par apprentissage automatique |
| `publications.qmd` | Tutoriels RPubs, ouvrage en ligne, série HydroBurkina, encadrement, communications |
| `contact.qmd` | Coordonnées et formulaire (Formspree) |

`styles.scss` porte le thème clair (bleus eau, base Bootstrap *flatly*). `assets/` contient la photo et le CV téléchargeable.

## Prévisualiser et compiler

Prérequis : R avec `knitr`, `rmarkdown` et `leaflet`, Quarto 1.5 ou plus récent.

```bash
quarto preview      # aperçu local avec rechargement automatique
quarto render       # compile le site dans docs/
```

Le déploiement est décrit dans `.github/workflows/deploy.yml` : installation de R et de Quarto, rendu, publication sur GitHub Pages.

## Règles de contenu

- Toute information affichée doit pouvoir être justifiée (diplôme, attestation, publication, dépôt public).
- Un client n'est nommé que si une attestation signée existe. Les autres missions sont décrites sans nom.
- Aucune donnée non publiée ni aucun document interne d'une institution n'est mis en ligne.

## Contact

[LinkedIn](https://www.linkedin.com/in/gaston-cyrille-nebie-a2a977222) · [RPubs](https://rpubs.com/nebiegc) · [GitHub](https://github.com/ngastoncyrille)
