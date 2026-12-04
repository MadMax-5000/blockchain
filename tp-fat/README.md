# TP — Framework FAT et double conformité RGPD / AI Act

Rapport unique regroupant les quatre travaux pratiques demandés. Le cas fil rouge est un
**scoring de solvabilité** (octroi de crédit), système d'IA **à haut risque** au sens de
l'annexe III, 5 b) de l'AI Act et décision automatisée au sens de l'article 22 du RGPD.

| Livrable | Contenu | Pages |
|---|---|---|
| TP 1 | Fiche d'analyse FAT : biais, métriques d'équité, responsabilités, recours, transparence, 6 mesures correctives | 3–6 |
| TP 2 | Cartographie RGPD / AI Act : rôles, classification, AIPD, FRIA, transparence, fiche de conformité intégrée, priorités | 7–9 |
| TP 3 | Note de gouvernance « RSA-2048 » : faits vs rumeurs, impacts, communication, plan de migration post-quantique, obligations | 10–13 |
| TP 4 | Check-list opérationnelle FAT + double conformité, avec cases à cocher et colonne « preuve / commentaire » | 14–15 |

## Fichiers

- `rapport.pdf` — livrable à rendre (16 pages, cover et sommaire inclus).
- `rapport.tex` — source LaTeX (XeLaTeX, police Inter du dossier `smartcity/docs/latex/fonts`).

## Compiler

Depuis ce dossier :

```bash
xelatex rapport.tex
xelatex rapport.tex
```

## Choix de conception

- Un seul cas fil rouge pour les quatre TP, afin d'éviter quatre analyses déconnectées.
- Un seul document plutôt que quatre fichiers : la professeure demande des fiches, un tableau,
  une note et une check-list ; le rapport les sépare en sections numérotées.
- Les références légales sont citées par article (RGPD, AI Act, DORA, NIS2) pour permettre la
  vérification.
- Le calendrier de l'AI Act suit l'article 113 ; il est signalé comme susceptible d'évoluer.

## Limites

- Cas fictif : les chiffres de performance et les seuils d'équité sont des propositions de
  méthode, pas des mesures réelles.
- Les dates de migration post-quantique sont des cibles de travail alignées sur NIST IR 8547,
  à recalibrer avec l'inventaire cryptographique réel.
