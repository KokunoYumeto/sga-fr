# SGA 4 : la liste des corrections du 23 décembre 2026

Deux tableaux (UTF-8, une ligne par entrée, colonnes séparées par des tabulations) accompagnent les livres de la publication
[v2026-12-22-sga4](https://github.com/KokunoYumeto/sga-fr/releases/tag/v2026-12-22-sga4).

- [`CORRECTIONS.tsv`](CORRECTIONS.tsv) : les 2 613 entrées de la liste placée à la fin de `04_SGA4_FR_corrige_apparat.pdf`. Pour chacune : son numéro, les
  autres numéros sous lesquels le même changement avait été relevé, l'exposé, le tome et la page, la leçon de l'imprimé, la leçon corrigée, la mention
  de l'édition Orgogozo quand la correction en vient, et la raison en français, en anglais et en espagnol. Les éditions anglaise et
  espagnole donnent à la même correction le même numéro.
- [`RELEVES_ANTERIEURS.tsv`](RELEVES_ANTERIEURS.tsv) : les 4 127 relevés numérotés des livres du 22 décembre et ce qu'ils sont devenus. 2 429 sont dans
  la liste ; 340 y sont réunis à une autre entrée ; 1 358 n'y ont plus d'entrée, parce que les deux textes y portent maintenant la même leçon.

Les corrections viennent de quatre examens, que le début du numéro distingue : `FRV` (différences entre les deux textes, dont celles de l'édition LaTeX de
Fabrice Orgogozo), `OM-SOL` et `OM-OPUS` (erreurs signalées par un seul des deux modèles lors de la comparaison avec les images du 11 novembre 2026),
`DP` et `N` (lieux tranchés sur les images le 29 novembre 2026).

La colonne `source` du second tableau garde la clé du relevé d'origine : `ORG` pour les paires de leçons de l'édition Orgogozo, `MP` pour le relevé des
coquilles du 11 novembre 2026 ([`MISPRINTS_4.json`](../MISPRINTS_4.json)), `REV` pour les lieux relus en décembre, `pages/…` pour l'image de la page.

Fabrice Orgogozo a établi l'édition LaTeX sur laquelle ce texte repose (https://www.normalesup.org/~forgogozo/SGA4/, état `71766d9`) ; les corrections
de cette édition que nous avons gardées portent son nom dans la colonne `edition_Orgogozo`. Les autres corrections et toutes les raisons sont produites
par IA : le détail, avec les modèles et leur effort, est à la page des crédits de chaque livre. Les tableaux ont été faits par Claude Opus 5.6 (Anthropic),
effort max, le 23 décembre 2026.
