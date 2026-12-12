# Nimbus · Portfolio Data

Page commune aux projets académiques Nimbus et Nimbus Lake de Maëlla Makoulo (ESEO).

## Ouvrir la page

Ouvrir `index.html` dans un navigateur. Les styles, le JavaScript et les
résultats sont intégrés dans le fichier.

## Publier sur GitHub Pages

1. Décompresser l’archive et ajouter son contenu à la racine du dépôt du site.
2. Dans le dépôt GitHub, ouvrir **Settings → Pages**.
3. Choisir **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`.
4. Enregistrer et ouvrir l’adresse indiquée dans **Settings → Pages** une fois le déploiement terminé.

[Documentation GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Sources des résultats

- **Nimbus Lake**. Le jeu Gold est généré par `ecrire_bronze(..., n_jours=7)`
  puis `executer_pipeline`, avec les réglages par défaut. Les comparaisons
  Iceberg proviennent de `python -m nimbus_lake.demo`. Les mesures
  DuckDB viennent de `docs/mesures.md` dans Nimbus Lake.
- **Nimbus**. Les statistiques météo et les scores viennent de
  `uv run --locked --group bigdata nimbus-bd`. La séquence animée reprend
  `python -m nimbus.demo_streaming`.
