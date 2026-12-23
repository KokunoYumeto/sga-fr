# SGA en français

**À lire en ligne :** SGA 4 ([français](https://kokunoyumeto.github.io/ega-fga-sga/fr/sga4/)); SGA 4½ ([français](https://kokunoyumeto.github.io/ega-fga-sga/fr/sga4-half/)); SGA 5 ([français](https://kokunoyumeto.github.io/ega-fga-sga/fr/sga5/)); SGA 6 ([français](https://kokunoyumeto.github.io/ega-fga-sga/fr/sga6/)); SGA 7 ([français](https://kokunoyumeto.github.io/ega-fga-sga/fr/sga7/)). Sur le site, chaque énoncé et chaque paragraphe numéroté a sa propre adresse, les renvois sont des liens et le texte se cherche ; le site est construit à partir de ce dépôt.

Ce dépôt contient les textes français du Séminaire de géométrie algébrique du Bois Marie (SGA) d’Alexander Grothendieck et de ses collaborateurs, en LaTeX, vérifiés par IA page par page sur les scans de l’imprimé. Il contient les livres de lecture de SGA 4, SGA 4½, SGA 5, SGA 6 et SGA 7 I et II, chacun sous trois formes : texte diplomatique, texte corrigé avec apparat critique, texte de lecture, en PDF et en LaTeX.

## Quel livre lire

Chaque volume a trois formes, toutes tirées d'un même texte vérifié page par page sur le volume imprimé. **Commencez par le texte de lecture.**

- **Texte de lecture** (`*_texte_de_lecture.pdf`) : le texte corrigé, pour lire les mathématiques.
- **Diplomatique** (`*_diplomatique.pdf`) : le texte tel qu'il est imprimé, coquilles comprises, pour le comparer à la page imprimée.
- **Corrigé avec apparat** (`*_corrige_apparat.pdf`) : le texte corrigé, avec la liste de chaque changement, pour qui veut voir ce qui a été changé et pourquoi. Une entrée donne la leçon de l'imprimé, la leçon corrigée et la page, avec la raison ou la source de la correction ; dans SGA 5, SGA 6 et SGA 7, les leçons qui n'ont pas pu être tranchées sont listées à part.

## Livres de lecture

Le 1er décembre 2026, la numérotation de SGA 4½ a été corrigée sous les trois formes : les livres du 14 novembre avaient repris la numérotation d’Arcata dans tous les exposés, et les énoncés des six exposés du *Rapport* aux *Théorèmes de finitude* avaient perdu leur numéro de paragraphe (« Théorème (1) » pour 1.1). Ils portent les numéros de l’imprimé dans la publication [v2026-12-01-sga4half](https://github.com/KokunoYumeto/sga-fr/releases/tag/v2026-12-01-sga4half) ; le texte est inchangé. Dans la [révision du 22 décembre 2026](https://github.com/KokunoYumeto/sga-fr/releases/tag/v2026-12-22-sga4half), la note du compositeur n’est plus reproduite ; ce qu’il faut savoir de sa composition est dit à la page des crédits. Les fichiers de cette publication ont été remplacés le 23 décembre 2026 : les citations ont de nouveau la forme de l’imprimé, et six entrées de l’apparat sont retirées, parce que l’imprimé y a la bonne leçon ([liste](records/sga4_5/ENTREES_RETIREES_SGA4HALF_20261223.tsv)).

Publication du [14 novembre 2026](https://github.com/KokunoYumeto/sga-fr/releases/tag/v2026-11-14-livres-de-lecture) : construction des livres par GPT-6 Astra (OpenAI, mode Pro de ChatGPT), vérification des PDF et corrections de composition par Claude Opus 5.5 (effort high ; SGA 6 : effort max). Les notes de la publication disent l’état de chaque volume et les vérifications faites.

| Volume | Titre | Diplomatique | Corrigé avec apparat | Texte de lecture |
|---|---|---|---|---|
| SGA 4 | *Théorie des topos et cohomologie étale des schémas* (LNM 269, 270, 305) | [PDF](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-12-22-sga4/04_SGA4_FR_diplomatique.pdf) · [LaTeX](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-12-22-sga4/04_SGA4_FR_diplomatique.tex) | [PDF](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-12-22-sga4/04_SGA4_FR_corrige_apparat.pdf) · [LaTeX](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-12-22-sga4/04_SGA4_FR_corrige_apparat.tex) | [PDF](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-12-22-sga4/04_SGA4_FR_texte_de_lecture.pdf) · [LaTeX](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-12-22-sga4/04_SGA4_FR_texte_de_lecture.tex) |
| SGA 4½ | *Cohomologie étale* (Deligne, LNM 569, 1977) | [PDF](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-12-22-sga4half/05_SGA4HALF_FR_diplomatique.pdf) · [LaTeX](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-12-22-sga4half/05_SGA4HALF_FR_diplomatique.tex) | [PDF](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-12-22-sga4half/05_SGA4HALF_FR_corrige_apparat.pdf) · [LaTeX](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-12-22-sga4half/05_SGA4HALF_FR_corrige_apparat.tex) | [PDF](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-12-22-sga4half/05_SGA4HALF_FR_texte_de_lecture.pdf) · [LaTeX](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-12-22-sga4half/05_SGA4HALF_FR_texte_de_lecture.tex) |
| SGA 5 | *Cohomologie ℓ-adique et fonctions L* (LNM 589, 1977) | [PDF](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/06_SGA5_FR_diplomatique.pdf) · [LaTeX](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/06_SGA5_FR_diplomatique.tex) | [PDF](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/06_SGA5_FR_corrige_apparat.pdf) · [LaTeX](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/06_SGA5_FR_corrige_apparat.tex) | [PDF](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/06_SGA5_FR_texte_de_lecture.pdf) · [LaTeX](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/06_SGA5_FR_texte_de_lecture.tex) |
| SGA 6 | *Théorie des intersections et théorème de Riemann-Roch* (LNM 225, 1971) | [PDF](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/07_SGA6_FR_diplomatique.pdf) · [LaTeX](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/07_SGA6_FR_diplomatique.tex) | [PDF](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/07_SGA6_FR_corrige_apparat.pdf) · [LaTeX](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/07_SGA6_FR_corrige_apparat.tex) | [PDF](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/07_SGA6_FR_texte_de_lecture.pdf) · [LaTeX](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/07_SGA6_FR_texte_de_lecture.tex) |
| SGA 7 I et II | *Groupes de monodromie en géométrie algébrique* (LNM 288, 1972, et 340, 1973) | [PDF](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/08_SGA7_FR_diplomatique.pdf) · [LaTeX](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/08_SGA7_FR_diplomatique.tex) | [PDF](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/08_SGA7_FR_corrige_apparat.pdf) · [LaTeX](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/08_SGA7_FR_corrige_apparat.tex) | [PDF](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/08_SGA7_FR_texte_de_lecture.pdf) · [LaTeX](https://github.com/KokunoYumeto/sga-fr/releases/download/v2026-11-14-livres-de-lecture/08_SGA7_FR_texte_de_lecture.tex) |

SGA 4 : les livres du [23 décembre 2026](https://github.com/KokunoYumeto/sga-fr/releases/tag/v2026-12-22-sga4) remplacent ceux du 29 novembre et du 22 décembre. Chaque différence entre le texte imprimé et le texte corrigé a été comparée de nouveau avec la page : là où l’imprimé est juste, le texte corrigé le suit ; 48 coquilles et 71 renvois fautifs de l’imprimé sont relevés pour la première fois ; une seule [liste de corrections](records/sga4/corrections_20261223/), avec les formules entières, remplace l’apparat. Ni les notes éditoriales (N.D.E.) de l’édition de Fabrice Orgogozo, qui est la base de la transcription, ni les passages que cette édition ajoutait au texte n’y sont reproduits ; les observations nécessaires sont redites dans nos propres termes et marquées « (d’après une note de F. Orgogozo) ».

## Contenu

- [`raw/pro_returns/`](raw/pro_returns/) : chaque construction des livres de lecture telle qu’elle a été livrée, avec ses enregistrements (SGA 4½, SGA 5, SGA 6, SGA 7 ; pour SGA 4, dans [sga-en](https://github.com/KokunoYumeto/sga-en/tree/main/raw/pro_returns/SGA4_COMPLETION_20261129)) ; [`raw/pdf_check_20261114/`](raw/pdf_check_20261114/) : la vérification des PDF et les corrections de composition de la publication du 14 novembre 2026.
- [`volumes/lecture/`](volumes/lecture/README.md) : le LaTeX des textes de lecture de SGA 4½, SGA 5, SGA 6 et SGA 7 (14 novembre 2026), le texte le plus récent de ces volumes.
- [`volumes/sga4/`](volumes/sga4/) : la source LaTeX des trois livres de SGA 4 (23 décembre 2026), en un seul fichier.
- [`volumes/`](volumes/) : les textes de référence de SGA 5, SGA 6, SGA 7 I et SGA 7 II, chacun en deux couches (voir ci-dessous), et la composition LaTeX de SGA 4½ par Daniel Miller (`volumes/sga4_5/`). Pour SGA 1, SGA 2 et SGA 3, dont le texte français est publié ailleurs, `volumes/sga1/`, `volumes/sga2/` et `volumes/sga3/` renvoient à ces éditions.
- [`records/`](records/) : par volume, les journaux de corrections, les registres des coquilles de l’imprimé, les rejeux, les rapports des vérificateurs et leurs consignes.
- [`method/`](method/) : la méthode de la vérification (`METHODOLOGY.md`, en anglais), la consigne des vérificateurs, les questions réglées pour tout un volume (`GLOBAL_ISSUES_SGA.md`) et les scripts.

## Les textes de référence

Chaque volume a deux couches :

- `diplomatic` (texte diplomatique) : le texte tel qu’il est imprimé, coquilles de l’imprimé comprises ;
- `current` (texte corrigé) : le même texte, coquilles corrigées.

Les coquilles de l’imprimé sont relevées dans `records/<volume>/MISPRINTS_<volume>.json` ; chaque correction de transcription est journalisée dans `FIXLOG_<volume>.jsonl` (couche diplomatique) et rejouée dans `FIXLOG_<volume>_CURRENT.jsonl` (couche corrigée).

**SGA 5, SGA 7 I, SGA 7 II.** Transcriptions par IA (OpenAI Codex, juin–août 2026), chacune en une couche diplomatique et une couche corrigée. Elles ont été vérifiées page par page sur les scans par Claude Opus 5.5 (Anthropic, effort max), par lots de cinq pages imprimées : SGA 5 (Lecture Notes in Mathematics 589, 1977) sur le scan à plat à 300 dpi, 97 lots ; SGA 7 I (LNM 288, 1972) sur l’exemplaire de l’Internet Archive (environ 360 ppi), 106 lots ; SGA 7 II (LNM 340, 1973) sur le scan de l’IAS (300 dpi), 88 lots. Des copies DjVu indépendantes à 300 dpi servent de second témoin pour les traits fins. Les pages d’abord vérifiées par l’API (SGA 7 I p. 251–270 et 401–530 ; SGA 7 II p. 266–285 et 396–430) ont été revérifiées par des sous-agents. Les coquilles de SGA 7 ont fait l’objet d’un passage commun par GPT-6.1 Sol (OpenAI API, effort de raisonnement high). Pour SGA 5, la couche corrigée avait deux versions divergentes (c4, c5) : c5 est la base, et ce que seule c4 contient a été repris après comparaison (`records/sga5/ref_c4/`) ; les corrections antérieures de Codex ont été rapprochées (`RECONCILE_CODEX_5.json`). Les corrections sont produites par IA.

**SGA 4.** Un seul fichier porte les deux textes, l’imprimé et le corrigé : `volumes/sga4/SGA4_FR_maitre_annote.tex`. La transcription est l’édition LaTeX française de SGA 4, tomes 1–3 (Lecture Notes in Mathematics 269, 270, 305), diffusée par Fabrice Orgogozo (https://www.normalesup.org/~forgogozo/SGA4/ ; état `71766d9`), sans ses notes éditoriales ni les passages qu’elle ajoutait, avec des retouches d’OpenAI Codex (août–septembre 2026). Vérifications : le 11 novembre 2026, chaque page imprimée qui a du TeX (1 557 pages) a été comparée aux scans par deux modèles, Claude Opus 5.5 (effort high) et GPT-6.1 Sol (effort de raisonnement max) ; le 29 novembre, les lieux où ils divergeaient ont été tranchés sur les images par GPT-6.0 Astra (OpenAI), mode Pro de ChatGPT ; les 22 et 23 décembre, Claude Opus 5.6 (effort max) a comparé de nouveau chaque différence avec l’imprimé, remis au texte de l’imprimé ce qui n’était pas une correction et refait la liste. Les corrections sont produites par IA ; la liste, en tableau, est dans `records/sga4/corrections_20261223/`, les enregistrements des vérifications antérieures dans `records/sga4/`.

**SGA 4½.** Le texte est la composition LaTeX de Daniel Miller (`volumes/sga4_5/src/`), dont le dépôt d’origine n’existe plus ; une copie subsiste sur https://github.com/NomiL/sga4.5. La comparaison avec l’imprimé de 1977 (LNM 569) est terminée : les 314 pages de texte (III–IV, 1–312) ont été vérifiées sur le scan, et le texte corrigé est celui des livres de lecture, dont la version du [22 décembre 2026](https://github.com/KokunoYumeto/sga-fr/releases/tag/v2026-12-22-sga4half) porte la numérotation de l’imprimé et corrige seize coquilles de plus, chacune vérifiée sur l’imprimé ([liste avec les raisons](records/sga4_5/CORRECTIONS_SGA4HALF_20261222.tsv)). La composition de Daniel Miller reste ici comme source ; la note de compositeur et une note de bas de page ajoutée à la composition n’y sont plus (22 décembre 2026). Les enregistrements d’une première vérification par sondage sont dans `records/sga4_5/`.

**SGA 6.** Transcription par IA (OpenAI Codex, juin–août 2026 ; base : la division du 5 août), en deux couches, avec repères de pages ajoutés. Vérifiée de la même manière que SGA 5 et SGA 7 par Claude Opus 5.5 (effort max), sur l’exemplaire de l’Internet Archive (environ 360 ppi) de SGA 6 (Lecture Notes in Mathematics 225, 1971) : les 140 lots de cinq pages sont faits (13 novembre 2026), et les livres de lecture du 14 novembre en sont tirés. Les corrections de Codex du 23 août ont été confrontées au scan une à une, puis appliquées ou écartées (`records/sga6/RECONCILE_CODEX_6.json`).

Les chemins locaux des enregistrements ont été anonymisés (« user »).

## Auteurs et crédits

Alexander Grothendieck, avec M. Raynaud et D. S. Rim, Groupes de monodromie en géométrie algébrique I, Séminaire de géométrie algébrique du Bois-Marie 1967–1969 (SGA 7 I), Lecture Notes in Mathematics 288, Springer, 1972 : exposés I, II, VI–IX. Pierre Deligne et Nicholas Katz, Groupes de monodromie en géométrie algébrique II (SGA 7 II), Lecture Notes in Mathematics 340, Springer, 1973 : exposés X–XXII. Les attributions détaillées des exposés sont conservées. L’exposé VI de D. S. Rim a été publié en anglais et reste en anglais dans les deux éditions linguistiques.

M. Artin, A. Grothendieck et J.-L. Verdier, avec la collaboration de N. Bourbaki, P. Deligne et B. Saint-Donat, Théorie des topos et cohomologie étale des schémas, Séminaire de géométrie algébrique du Bois-Marie 1963–1964 (SGA 4), Lecture Notes in Mathematics 269, 270 (1972) et 305 (1973), Springer. A. Grothendieck, avec la collaboration de I. Bucur, C. Houzel, L. Illusie, J.-P. Jouanolou et J.-P. Serre, Cohomologie l-adique et fonctions L, Séminaire de géométrie algébrique du Bois-Marie 1965–1966 (SGA 5), édité par L. Illusie, Lecture Notes in Mathematics 589, Springer, 1977.

Les textes français de SGA 5 et SGA 7 sont transcrits par IA ; celui de SGA 4 est l’édition LaTeX de Fabrice Orgogozo (voir ci-dessous) ; les corrections sont produites par IA. La construction des livres de lecture est due à GPT-6 Astra (OpenAI, mode Pro de ChatGPT). Ces désignations n’attribuent à l’intelligence artificielle aucune contribution humaine.

Crédits humains hérités, tels que les livres de lecture les portent (en anglais dans l’original) :

> Sources and authorship
>
> The original SGA volumes retain their authors, seminar contributors and editors, named in the corresponding texts. The collection includes work of Alexander Grothendieck, Michèle Raynaud, Michel Raynaud, Pierre Deligne, Nicholas Katz, Michel Demazure, Michael Artin, Jean-Louis Verdier, Luc Illusie and their collaborators; this list does not replace the detailed credits in each volume.
>
> SGA 1 retains the French retypesetting associated with Bas Edixhoven’s volunteer project, the Société mathématique de France and Michel Raynaud’s notes, from arXiv math/0206203v2 (https://arxiv.org/abs/math/0206203v2).
>
> SGA 2 is AI-translated from the corrected French TeX of the re-edition edited by Yves Laszlo, Cohomologie locale des faisceaux cohérents et théorèmes de Lefschetz locaux et globaux (SGA 2), Documents Mathématiques 4, Société mathématique de France, 2005 (arXiv math/0511279v1 (https://arxiv.org/abs/math/0511279v1)), and follows its numbering and labels. Most of the initial French typesetting was done by volunteers of Bas Edixhoven’s project (L. Bayle, N. Borne, O. Brinon, J. Buresi, M. Chardin, F. Ducrot, P. Graftiaux, F. Han, P. Karwasz, L. Koelblen, D. Madore, S. Morel, D. Naie, B. Osserman, J. Riou and V. Sécherre); C. Sabbah adapted it to the SMF format.
>
> The SGA 2 and SGA 3 English sources acknowledge Jacob C. Reinhold’s English translation (https://github.com/jcreinhold/sga/tree/e7a259f3f8608ad3edf9bf6eead3fd504dd2d23e), snapshot e7a259f3f8608ad3edf9bf6eead3fd504dd2d23e, used for comparison and drafting. His stated CC BY 4.0 notice applies to that contribution and is preserved; it does not license the underlying French works or every contribution here. Inherited English wording remains attributed to its human source. SGA 3 follows the 1970 printing alone; what the Philippe Gille–Patrick Polo re-edition adds is not reproduced.
>
> SGA 4 is AI-translated from the French LaTeX edition of SGA 4, Tomes 1–3, distributed by Fabrice Orgogozo (normalesup.org/~forgogozo/SGA4 (https://www.normalesup.org/~forgogozo/SGA4/); source snapshot at git commit 71766d9), and uses its TeX configuration files. Its editorial notes (“N.D.E.”) are not reproduced (removed on 28 November 2026).
>
> SGA 4½ rests on Daniel Miller’s LaTeX typesetting (https://github.com/dkmiller/sga4.5), which is not attributed to AI. The typesetter’s note is not reproduced (22 December 2026).
>
> Additional English translation is AI-translated; subsequent corrections, editing, reconstruction and typesetting are AI-produced. The source-specific human credits and genuine third-party notices remain applicable; attribution does not establish permission or endorsement.

## Autres langues

- Anglais : https://github.com/KokunoYumeto/sga-en
- Espagnol : https://github.com/KokunoYumeto/sga-es
- Index des éditions EGA, FGA et SGA : https://github.com/KokunoYumeto/ega-fga-sga

## Droits

Les droits sur l’œuvre originale appartiennent à son auteur ou aux représentants ou héritiers de celui-ci. Dans la mesure où nous détenons des droits sur la transcription, la traduction, les corrections et la composition produites par l’intelligence artificielle, nous les dédions au domaine public sous CC0 1.0. Cette édition est publiée à des fins éducatives et non lucratives, et nous ne revendiquons aucun droit que nous ne détenons pas. Si vous détenez des droits sur cette œuvre et vous opposez à sa publication ici, veuillez ouvrir un ticket GitHub et nous la retirerons.

https://github.com/KokunoYumeto/sga-fr/issues

https://creativecommons.org/publicdomain/zero/1.0/
