# Changelog

All notable changes to this project are documented here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions follow [SemVer](https://semver.org/).

## [Unreleased]

### Security

- Next.js updated to 16.5.3, with patched transitive packages. No critical or high npm advisory left.

## [0.3.0] - 2026-10-09

- feat: buttons say what the visitor gets, not the gesture ("Réserver" becomes "Choisir ma place", "Réserver ma place à 14 €", "Découvrir les coulisses sur @promefrei"), full before and after list in `docs/boutons.md`
- fix: contrast of map and Instagram chip borders raised above 3:1, visible keyboard focus ring on every control
- icônes : migration des icônes vers Reicon, mêmes pictogrammes (menu, fermeture, vélo, noctilien, voiture, Instagram), le taxi est remplacé par la voiture générique faute de taxi chez Reicon
- ci: remove the Vercel CLI workflow, production already deploys through the Vercel Git integration and the workflow failed on every push without a token

## [0.2.0] - 2026-10-07

First tagged release. Latest changes:

- docs: add colors to mermaid diagrams (#6)
- feat: site en travaux pour la prochaine edition (#5)
- chore: star-history retire (#4)
- docs: typography pass, no em dash or middle dot (#1)
- docs: add MIT license
- docs: add star history chart to readme
- docs: add architecture diagram and repo topics
- style(com): unification structurelle globale du carrousel de 6 slides avec Barney au centre des slides d'intro et conclusion
- style(com): alignement complet des textes, baselines fixes et réactivation des eyebrows
- style(com): agrandissement des cercles photos d'artistes à 390px et ajustements des espacements horizontaux/verticaux
- fix(com): correction des superpositions de texte et de photos d'artistes sur les slides
- style(com): passage au format cercle parfait et double contour or pour les photos d'artistes
- feat(com): ajout des logos d'artistes dans les assets et passage au format 6 slides
- feat(com): ajout des logos et photos DJ/Live sur les slides du reveal
- chore: nettoyage des dossiers générés du cache git
