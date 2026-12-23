# SGA 1 : les corrections du 23 décembre 2026

Deux tableaux (UTF-8, une ligne par entrée, colonnes séparées par des tabulations) accompagnent les éditions anglaise
([v2026-12-23-sga1](https://github.com/KokunoYumeto/sga-en/releases/tag/v2026-12-23-sga1)) et espagnole
([v2026-12-23-r33](https://github.com/KokunoYumeto/sga-es/releases/tag/v2026-12-23-r33)) de SGA 1. Nous ne publions pas de texte français de SGA 1 : il est sur
arXiv ([math/0206203](https://arxiv.org/abs/math/0206203)).

- [`CORRECTIONS.tsv`](CORRECTIONS.tsv) : les 460 entrées de la liste placée à la fin des deux livres corrigés, avec les mêmes numéros : l'exposé, l'énoncé, la page de l'édition
  de 1971 (Lecture Notes in Mathematics 224), la leçon de l'imprimé, la leçon corrigée, une croix quand la correction est déjà dans l'édition LaTeX de 2003, et la raison
  en anglais et en espagnol. « As in 12 » veut dire que la raison donnée au numéro 12 vaut aussi.
- [`EDITION_2003.tsv`](EDITION_2003.tsv) : 121 lieux où l'édition LaTeX de 2003 et l'imprimé de 1971 diffèrent sans que l'imprimé soit fautif. Dans 63, l'édition de 2003 donne pour
  leçon de l'imprimé une leçon qui n'y est pas ; dans 30, des mots de l'imprimé y sont perdus ou changés ; dans 28, elle a changé un texte qui peut rester. Dans l'introduction,
  par exemple, l'imprimé dit des exposés I à IV qu'« ils n'utilisent guère *que* le langage des schémas » (p. VI).

Toutes les leçons de l'imprimé ont été lues sur les images de l'édition de 1971. Les formules sont en LaTeX courant.

## D'où viennent les corrections

L'édition LaTeX de 2003, œuvre des volontaires d'un projet dirigé par Bas Edixhoven, achevée par la Société mathématique de France (*Documents mathématiques* 3), en avait 108.
Environ 290 autres erreurs ont d'abord été trouvées par OpenAI Codex (août et septembre 2026). La condition qui manque au lemme XIII 2.11 a été trouvée par GPT-6 Astra (OpenAI),
mode Pro de ChatGPT (décembre 2026). Les autres viennent de la comparaison avec l'imprimé et de la relecture des deux traductions en regard du français (Claude Opus 5.6, Anthropic,
effort max et, pour la relecture, effort xhigh ; 22 et 23 décembre 2026). La comparaison de toutes les leçons avec les images de 1971, les raisons et les tableaux sont de Claude Opus 5.6, effort max.
