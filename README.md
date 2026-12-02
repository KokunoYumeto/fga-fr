# FGA en français : les *Fondements de la géométrie algébrique* de Grothendieck

**À lire en ligne :** FGA ([français](https://kokunoyumeto.github.io/ega-fga-sga/fr/fga/)). Sur le site, chaque énoncé et chaque paragraphe numéroté a sa propre adresse, les renvois sont des liens et le texte se cherche ; le site est construit à partir de ce dépôt.

Une transcription en LaTeX des *Fondements de la géométrie algébrique* (FGA) d'Alexandre Grothendieck : ses huit
exposés au Séminaire Bourbaki de 1957 à 1962 (n° 149, 182, 190, 195, 212, 221, 232 et 236), leurs errata et les
Commentaires de 1962, en édition corrigée. Les exposés traitent de la dualité des faisceaux cohérents, de géométrie
formelle, de descente, de représentabilité des foncteurs, des schémas de Hilbert et de Picard, et des schémas en
groupes.

## Réalisation

La transcription, les corrections, l'édition et la composition sont produites par IA, d'après les textes originaux.
L'édition du 30 août 2026 contenait 17 corrections aux exposés 212 et 221, signalées dans le texte ; le relevé de ces
corrections et de leur vérification se trouve dans [releases/2026-08-30-r1](releases/2026-08-30-r1).

Le 18 novembre 2026, GPT-6 Astra (mode Pro de ChatGPT) a commencé un contrôle de toute l'édition sur les numérisations
de NUMDAM, poursuivi le 19 novembre. Il a relu sur l'image, page par page, **tout le texte français : les huit exposés,
leurs errata et les Commentaires de 1962** (211 pages). Il a établi une couche nouvelle, le français tel qu'imprimé, et
contrôlé le français corrigé publié ici : chaque leçon contre l'imprimé, chaque correction justifiée ou remplacée par la
leçon imprimée, les coquilles de l'original corrigées. Le français corrigé compte **10 434 modifications** (lecture de
l'imprimé 9 713, coquille de l'original 267, structure 340, typographie 114), et 20 741 avec la couche tel qu'imprimé.
Comptées une à une le 30 novembre 2026, 6 218 de ces 10 434 ne font que redresser les lettres des formules (l'imprimé est
un tapuscrit, où toutes les lettres sont droites), 1 131 ne touchent que le soulignement et 415 que la forme d'une
lettre ; les 2 670 autres portent sur les mots, les formules, la ponctuation et la disposition.
La seconde lecture de ces modifications et les notes ne sont pas encore faites ; une suite du contrôle est prévue. La
relecture des traductions sur ce français a commencé (anglais, exposés 149 et 182).

Les relevés de ce contrôle sont dans [raw/check-2026-11-18](raw/check-2026-11-18) : le dernier point de sauvegarde
complet (`checkpoint-12/`, avec `CORRECTIONS.tsv`, `CHECK_RECORD.md`, `CHECK_EVENTS.tsv`, `progress.log` et la couche
tel qu'imprimé `sources/fr_printed/`), les prompts tels qu'envoyés et les relevés de compilation. Le point de sauvegarde
05 de la première étape reste dans la
[publication du 19 novembre 2026](https://github.com/KokunoYumeto/fga-fr/releases/tag/fga-fr-2026-11-19).

Claude (Claude Opus 5.5, effort high) a vérifié la compilation : le français compile avec LuaLaTeX en trois passes, sans
erreur et sans ligne ni formule qui déborde dans la marge (148 pages), après deux réglages de mise en page consignés dans
[REPAIR_LOG.tsv](raw/check-2026-11-18/build-repair-2026-11-19b/REPAIR_LOG.tsv) (une formule centrée de l'exposé 149
composée sur trois lignes alignées ; des énoncés soulignés que le préambule laisse s'espacer davantage). Aucune leçon n'a
été changée. Claude a comparé aux numérisations sept corrections du contrôle : exposé 149, p. 171 (« anticommutent à
u ») ; exposé 182, p. 205 (Aut(X_n)) ; exposé 195, p. 376 (parenthèse manquante) ; exposé 212, p. 107 (S′ laissé en
blanc) ; exposé 221, p. 272 (Z/K pour Z/X) ; exposé 232, p. 143 (Pic sans prime dans (1.3)) ; exposé 236, p. 223
(l'ordre G^τ, G^σ, G^ρ). Dans les sept cas, l'imprimé est bien tel que le relevé le dit.

## Deux présentations d'un même texte

L'imprimé est un tapuscrit : toutes les lettres y sont droites, l'emphase y est soulignée, et les lettres rondes portent un
trait ondulé tracé à la main. Le lecteur du 19 novembre 2026 gardait cet aspect. Depuis le 30 novembre 2026, le lecteur
compose le même texte comme on compose d'ordinaire les mathématiques : lettres en italique, soulignement rendu par
l'italique, lettres rondes ou grasses à la place des lettres soulignées d'un trait ondulé, titres en gras. Les noms de
foncteurs gardent leur trait ondulé : l'imprimé distingue ainsi le foncteur (trait ondulé) du schéma qui le représente (trait
droit) ; de même les foncteurs P et D de l'exposé 232, les pro-objets X de l'exposé 195 et le faisceau algébrique A de la page
309 (exposé 190), à côté du faisceau analytique. Un second PDF garde l'aspect du tapuscrit. Les deux viennent des mêmes sources (`fr/main.tex` et
`fr/main-tel-que-dactylographie.tex`) : le texte est le même, mot pour mot et signe pour signe. Présentation de lecture,
compilation et vérification : Claude Opus 5.5 (Anthropic), effort max.

## Lettres relues le 30 novembre 2026

Les exposés 221, 232 et 236 sont tapés avec une seconde fonte, ronde. L'édition y lisait certaines lettres de travers ; 116 places
sont corrigées, les pages concernées toutes vues sur le fac-similé de Numdam (liste : `records/LETTRES_2026-11-30.tsv`). Exposé 221 : H rond au lieu
de K (la page 260, (c), porte H à côté), P et Q ronds (l'espace projectif, le schéma Q de la page 266), et pages 269 à 271 deux
Idéaux distincts, I (l'Idéal de carré nul de S_0 dans S) et J (celui de Y_0), qu'une seule lettre confondait. Exposé 232 : E, F,
G, M et Q ronds ; l'ensemble S de morphismes des pages 154 et 155 au lieu de C ; I (p. 150 et 151) et J (p. 158). Exposé 236 :
G rond (le faisceau tangent, p. 240). Lecture : Claude Opus 5.5 (Anthropic), effort max.

## État

La transcription est complète. Le français a été relu en entier sur les numérisations ; la seconde lecture est à venir, et des erreurs
peuvent subsister. Merci de les signaler par une issue GitHub.

## Autres éditions de FGA

- Anglais : [fga-en](https://github.com/KokunoYumeto/fga-en), traduction complète.
- Espagnol : [ega-fga-es](https://github.com/KokunoYumeto/ega-fga-es), traduction complète.
- Portugais du Brésil : [ega-fga-sga-pt-br](https://github.com/KokunoYumeto/ega-fga-sga-pt-br), traduction
  complète, en édition corrigée et en édition diplomatique.
- Vietnamien : [ega-fga-sga-vi](https://github.com/KokunoYumeto/ega-fga-sga-vi), traduction complète, en édition
  corrigée et en édition diplomatique.
- Coréen : [fga-ko](https://github.com/KokunoYumeto/fga-ko), traduction complète.
- Chinois simplifié : [fga-zh-hans-cn](https://github.com/KokunoYumeto/fga-zh-hans-cn), traduction complète.

Toutes les éditions d'EGA, de FGA et de SGA de ce projet sont recensées dans
[ega-fga-sga](https://github.com/KokunoYumeto/ega-fga-sga).

## Contenu

- [Lecteur PDF, présentation de lecture](https://github.com/KokunoYumeto/fga-fr/releases/download/fga-fr-2026-12-02/fga-fr-2026-12-02.pdf) :
  les huit exposés, chacun suivi de ses errata, et les Commentaires de 1962.
- [Le même texte tel que dactylographié](https://github.com/KokunoYumeto/fga-fr/releases/download/fga-fr-2026-12-02/fga-fr-2026-12-02-tel-que-dactylographie.pdf) :
  l'aspect du tapuscrit (lettres droites, soulignements).
- Deuxième lecture du 2 décembre 2026 (les 211 pages relues contre l'imprimé, 348 corrections de l'imprimé en annexe) : [sources LaTeX](https://github.com/KokunoYumeto/fga-fr/releases/download/fga-fr-2026-12-02/fga-fr-sources-2026-12-02.zip) des deux éditions et [relevé](https://github.com/KokunoYumeto/fga-fr/releases/download/fga-fr-2026-12-02/fga-deuxieme-lecture-registres-2026-12-02.zip) ([notes de publication](https://github.com/KokunoYumeto/fga-fr/releases/tag/fga-fr-2026-12-02)). Les sources de `sources/current` sont celles du 30 novembre.
- [sources/current](sources/current/README.md) : les sources LaTeX, un fichier par exposé (`149.tex` à `236.tex`),
  par liste d'errata (`e149.tex` à `e236.tex`) et pour les Commentaires (`com.tex`). Compiler `fr/main.tex` avec
  LuaLaTeX depuis le dossier `fr`, en trois passes (ou `fr/main-tel-que-dactylographie.tex` pour l'aspect du tapuscrit) ;
  le préambule commun est `tex/base.tex`.
- [raw/check-2026-11-18](raw/check-2026-11-18) : les relevés du contrôle du 18 novembre 2026 et de la réparation de
  la compilation.
- [releases/2026-08-30-r1](releases/2026-08-30-r1) : les fichiers de la publication du 30 août 2026, avec le relevé
  des corrections. Le lecteur de cette édition reste disponible dans la
  [publication du 30 août 2026](https://github.com/KokunoYumeto/fga-fr/releases/tag/fga-fr-2026-08-30-r1).

## Sources

L'œuvre originale : Alexandre Grothendieck, *Fondements de la géométrie algébrique*, exposés 149, 182, 190, 195, 212,
221, 232 et 236 du Séminaire Bourbaki, leurs errata et les Commentaires de 1962. Les textes originaux sont accessibles
sur [NUMDAM](https://www.numdam.org/) et sur le site du
[Grothendieck Circle](https://webusers.imj-prg.fr/~leila.schneps/grothendieckcircle/FGA.pdf). La traduction anglaise de
Tim Hosgood ([thosgood/fga](https://github.com/thosgood/fga/tree/9976dd5f8e2ddcb388f0a07f3aa334f120d1019f), version
9976dd5) a servi de référence.

## Droits

Les droits sur l'œuvre originale appartiennent à son auteur ou à ses représentants ou ayants droit. Notre
transcription, nos corrections et notre composition ont été produites par IA. Elles n'ont pas d'auteur humain et,
selon notre compréhension, ne sont pas protégées par le droit d'auteur ; là où un droit nous appartiendrait malgré
tout, il est versé au domaine public sous [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.fr). Tout
ce travail reproduit l'œuvre originale : rien ici n'accorde de licence ni n'autorise une reproduction, une traduction
ou un autre usage de cette œuvre. Cette édition est publiée à des fins éducatives et non lucratives, et nous ne
revendiquons aucun droit que nous ne détenons pas. Si vous détenez des droits sur cette œuvre et vous opposez à sa
publication ici, veuillez ouvrir une issue GitHub et nous la retirerons. Mention complète :
[RIGHTS_NOTICE.md](RIGHTS_NOTICE.md).
