# Corrections en attente

Ce que la prochaine construction des textes français doit porter. Rien n'est construit ni publié pour ces seules
entrées. Pour chacune : ce que porte l'imprimé (lu sur le scan), ce que portent nos textes, ce qu'il faut porter et où.

## SGA 4, XII 6.5 : six coquilles de l'imprimé, déjà corrigées en anglais et en espagnol

- **L'imprimé.** SGA 4, tome 3 (Lecture Notes in Mathematics 305, 1973), exposé XII (M. Artin), proposition 6.5,
  p. 103 à 105 (XII-25 à XII-27), lu sur le scan à 300 dpi.
- **Nos textes.** Les textes français gardent les six lectures de l'imprimé : couches `volumes/sga4/current/12/12.tex` et
  `volumes/sga4/diplomatic/12/12.tex`, et le maître annoté des livres de lecture du 29 novembre 2026,
  `raw/pro_returns/SGA4_COMPLETION_20261129/FR/SGA4_FR_master_annote.tex`. Les livres anglais du 29 novembre (sga-en,
  variantes EN-V01357, EN-V01196, EN-V01197, EN-V01358, EN-V01870 et EN-V01871) et le SGA 4 espagnol, tome III (sga-es,
  version r27, `\sisi`), les corrigent toutes les six.
- **À porter** dans le maître français, comme les autres coquilles de l'imprimé qu'il corrige : la lecture imprimée et
  la lecture corrigée, avec l'apparat ; la forme diplomatique garde l'imprimé.

| Lieu | L'imprimé et notre texte | Lecture corrigée | Raison |
|---|---|---|---|
| (i) b), p. 103 | `désignant par $h^{\circ}:Y'\rightarrow X'$` | `désignant par $h':Y'\rightarrow X'$` | le morphisme est ensuite appelé $h'$ |
| (i) b'), p. 103 | `de l'ensemble des parties de $Y'$ à la fois ouvertes et fermées dans l'ensemble des parties de $X'$ à la fois ouvertes et fermées` | `de l'ensemble des parties de $X'$ à la fois ouvertes et fermées dans l'ensemble des parties de $Y'$ à la fois ouvertes et fermées` | $U\mapsto h'^{-1}(U)$ va des parties de $X'$ vers celles de $Y'$ |
| (i) b''), p. 104 | `\pi_{\circ}(h'):\pi_{\circ}(X')\longrightarrow \pi_{\circ}(Y')` | `\pi_{\circ}(h'):\pi_{\circ}(Y')\longrightarrow \pi_{\circ}(X')` | c'est l'application induite par $h':Y'\to X'$ ; sa surjectivité dit que, si $X'$ est non vide, $Y'$ l'est aussi, comme la suite du texte |
| (ii) a), p. 104 | `H^1(X,F)\longrightarrow H^1(Y,h^{\ast}(F))`, « est bijective pour $i=0$, $1$ » | `H^i(X,F)\longrightarrow H^i(Y,h^{\ast}(F))` | l'énoncé porte sur $i=0,1$ ; la même formule à la fin de (i), « est injective », est juste et reste |
| (ii) b), p. 104 | `H^1(X',G_{X'})\longrightarrow H^1(Y',G_{X'})` | `H^i(X',G_{X'})\longrightarrow H^i(Y',G_{Y'})` | de même ; sur $Y'$, le faisceau constant est $G_{Y'}=h'^{\ast}(G_{X'})$ |
| (iii) b), p. 105 | `H^{i}(X',(\ZZ/\ell^{\nu}\ZZ_{X'})\longrightarrow H^{i}(Y',\ZZ/\ell^{\nu}\ZZ)_{Y'})` | `H^{i}(X',(\ZZ/\ell^{\nu}\ZZ)_{X'})\longrightarrow H^{i}(Y',(\ZZ/\ell^{\nu}\ZZ)_{Y'})` | parenthèses |

- **Vérifié.** Les directions et les degrés ont été relevés par GPT-6 Astra (OpenAI), mode Pro de ChatGPT, en écrivant
  le tome I.A de la série Grothendieck (décembre 2026). Les six lectures ont été lues sur le scan le 16 décembre 2026 par
  Claude Opus 5.5 (Anthropic), effort max, avec les textes anglais et espagnol qui les corrigent déjà.

## SGA 4, XVI 2.2 : fait

Pour mémoire : l'hypothèse « et localement constant » que l'imprimé omet (tome 3, p. 214) est rétablie dans les livres de
lecture du 29 novembre 2026, en français et en anglais (élément OM-SOL-0863). Les couches `volumes/sga4/current` et
`diplomatic` gardent l'imprimé, comme le dit leur README. Rien n'est en attente ici.
