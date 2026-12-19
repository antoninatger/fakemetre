# Nouveautés FakeMètre

## Mise à jour, 19 décembre 2026 (une affirmation sur les cancers des agriculteurs)

### ⚖️ « Les agriculteurs ont en moyenne plus de cancers que le reste de la population, à cause des pesticides. »

Nouvelle affirmation nuancée au niveau Fact-Checker, en français et en anglais. Elle penche vers le faux : d'après la cohorte AGRICAN (plus de 180 000 participants, *Cancer Epidemiology*, 2017), le total des cancers n'est pas plus élevé chez les agriculteurs, parce qu'ils fument moins. Mais certains cancers le sont (myélome multiple, lymphomes, prostate, mélanome chez les femmes), et l'Inserm juge le lien avec les pesticides fortement présumé pour plusieurs d'entre eux (expertise collective de 2021).

Quatre sources : la cohorte AGRICAN et l'Inserm (fiables), une publication militante qui invente un « deux fois plus », et une tribune de l'industrie qui tire de la moyenne une conclusion rassurante. Les deux sources peu fiables se trompent dans des sens opposés.

Le niveau compte désormais 73 affirmations : 22 vraies, 25 fausses, 26 nuancées (14 qui penchent vers le vrai, 12 vers le faux).

---

## Mise à jour, 12 novembre 2026 (Fact-Checker : « toujours Faux » ne paie plus)

### ⚖️ Dix affirmations nuancées penchent maintenant vers le vrai

Au niveau Fact-Checker, la meilleure réponse à une affirmation nuancée est « Pas de consensus clair » (60 points), mais le jeu accepte aussi une réponse de repli (50 points). Ce repli était « Faux » pour 21 affirmations nuancées sur 25 : avec les 25 affirmations franchement fausses, répondre toujours « Faux » rapportait des points 46 fois sur 72.

Dix affirmations nuancées sont reformulées pour pencher du côté vrai, en français et en anglais. Les sources ne changent pas, seuls l'énoncé et l'explication sont réécrits :

- Il existe un « continent de plastique » dans l'océan Pacifique.
- Les personnes qui mangent beaucoup de bio ont moins de cancers que les autres.
- Les antidépresseurs sont plus efficaces qu'un placebo.
- Les pesticides jouent un rôle majeur dans le déclin des abeilles.
- La sensibilité au gluten sans maladie cœliaque existe vraiment : ce n'est pas qu'une mode.
- Des études montrent que les gens heureux vivent plus longtemps. (énoncé inchangé, désormais compté plutôt vrai)
- Le jeûne intermittent fait maigrir aussi bien qu'un régime classique.
- Au Moyen Âge, l'espérance de vie était d'environ 30 ans.
- Le modèle standard de la cosmologie explique correctement l'essentiel de ce qu'on observe de l'Univers.
- Le climat se réchauffe à cause des humains, et il existe des points de bascule au-delà desquels certains changements deviendraient irréversibles.

Résultat : 22 affirmations vraies, 25 fausses, 25 nuancées (14 qui penchent vers le vrai, 11 vers le faux). « Vrai » et « Faux » rapportent chacun des points 36 fois sur 72.

---

## Mise à jour, 11 novembre 2026 (le mode histoire s'étend)

### 📖 Enquêteur Junior : « La Cellule Vérif »

Un second récit, pour le niveau Enquêteur Junior. Le joueur fait son stage d'observation au *Courrier du Fleuve*, un quotidien régional, à la rubrique de vérification. Chaque jour, une affirmation arrive de chez les lecteurs (courriel, appel au standard, lettre, vidéo en tendance, magazine, remarque en conférence de rédaction). Il enquête, puis **tamponne VRAI ou FAUX**.

- Jauge « crédibilité de la rubrique » : +10 par bon tampon, −15 pour une fausse info validée, −10 pour une vraie info démentie.
- Trois fins : sa signature dans le journal (80 % et plus), stage validé (45 à 79 %), rubrique suspendue.
- Personnages : Nadia, cheffe de la rubrique, et Hugo, journaliste web. Journal et personnages sont fictifs.

### 🇬🇧 Les deux récits existent en anglais

« The Schoolyard Gazette » (Apprentice Detective) et « The Fact-Check Desk » (Junior Investigator). En anglais, le récit parle au joueur à la deuxième personne : pas de choix « elle / il ».

> `histoire.js` est réorganisé : les textes de chaque récit sont regroupés dans un objet (`GAZETTE_FR`, `GAZETTE_EN`, `VERIF_FR`, `VERIF_EN`), le moteur est commun. Ajouter un récit revient à écrire un cinquième objet et à l'inscrire dans `RECITS`. Le niveau Fact-Checker n'a pas de récit.

Au passage : le bouton « Plein écran » restait en français dans la version anglaise ; sur téléphone, « Enquête 2 / 5 » ne se coupe plus en deux lignes.

---

## Mise à jour, 11 novembre 2026 (fin du « deux sources fiables sur quatre »)

Jusqu'ici, 24 affirmations sur 24 en Apprenti et 43 sur 44 en Enquêteur avaient exactement deux sources fiables et deux non fiables : un élève pouvait déduire les dernières sources sans les lire. **Vingt affirmations changent de composition**, en français et en anglais, par le remplacement d'une source :

- **Trois sources fiables** (une source faible remplacée par une source solide) : papillons (Muséum), méduse (Aquarium de La Rochelle), chèvres (éleveuse, témoin direct d'un fait observable), Vénus (Observatoire de Paris), « robot » (Théâtre national de Prague), Alaska (atlas), cascade sous-marine (manuel d'océanographie), fuseaux horaires (encyclopédie), lac Vostok (Institut polaire), Chimborazo (institut de géographie).
- **Une seule source fiable** (une source solide remplacée par une source trompeuse) : mémoire des poissons (dessin animé), dauphins (poissonnier), chewing-gum (grand-mère), 10 % du cerveau (publicité), tournesols (sachet de graines), chauves-souris (carte de quiz), Vikings (boutique de déguisements), Terre plate (manuel de 1890), alcool (carte postale du saint-bernard), « descend du singe » (illustration « La marche du progrès »).

Répartition après coup : Apprenti 17 × 2/4, 4 × 1/4, 3 × 3/4 ; Enquêteur 30 × 2/4, 7 × 1/4, 7 × 3/4. Le score maximal suit tout seul (`maxPtsQuestion()` compte la composition réelle). Les nouvelles sources respectent la règle du 10 novembre : leur nom et leur description disent ce qu'elles sont, jamais ce qu'elles valent.

Au passage, une source de la version anglaise restée en français (« Dicton populaire de montagne ») est traduite.

---

## Mise à jour, 11 novembre 2026 (fin de partie, mémoire, son et voix)

### 🗂️ Une fin de partie qui apprend

- **Récapitulatif** des affirmations jouées : on touche une affirmation pour relire son vote, la réponse et l'explication.
- **« Rejouer mes erreurs »** relance une partie avec les seules affirmations ratées.
- **Profil d'enquêteur** : la famille de sources qui a le plus piégé le joueur (proverbes, réseaux sociaux, experts, publicités…), avec un conseil qui la concerne, son point fort, et sa meilleure série.
- Les boutons « Rejouer » et « Menu » sont juste sous le score (sur téléphone, ils étaient tout en bas, sous le formulaire). Les « bons réflexes » généraux sont repliés.

### 🧠 On ne retombe plus sur les mêmes affirmations

Le jeu retient, par niveau, les affirmations déjà jouées sur l'appareil. Le tirage sert d'abord celles qu'on n'a jamais vues, puis les plus anciennes. Chaque carte de niveau affiche la progression (« 12 / 44 affirmations explorées »). Clé `fakemetre_vues_v1` du stockage local.

### 📱 En-tête compact pendant la partie

Le titre se replie sur une ligne dès qu'une partie commence : sur téléphone, l'affirmation est en haut de l'écran.

### 🔊 Sons, série et lecture à voix haute

- Sons brefs (synthétisés, aucun fichier) à l'ouverture d'une source, au verdict et en fin de partie. Le bouton 🔊 de la barre de score les coupe, et le choix est retenu.
- **Série** : à partir de deux bons verdicts d'affilée, « 🔥 Série de 3 » s'affiche dans la barre de score. Elle ne rapporte pas de points.
- **« Écouter »** sous l'affirmation et dans chaque source : le navigateur lit le texte à voix haute, en français ou en anglais. Rien n'est lu sans qu'on le demande.

> Fichiers : `index.html` (tirage, fin de partie), `ambiance.js` (sons et voix, nouveau), styles en fin de `fakemetre.css`.

---

## Mise à jour, 11 novembre 2026 (sept défauts corrigés)

- **Bilan du niveau Apprenti** : il annonçait « tu t'es méfié(e) de sources pourtant fiables » à chaque partie, en listant les sources fiables même quand le joueur leur avait fait confiance (`null <= 3` est vrai en JavaScript). Corrigé dans `generateBilan()`.
- **Clavier** : les cartes de niveau et de mode se choisissent maintenant à la touche Tab puis Entrée ; avant, on ne pouvait pas lancer une partie sans souris.
- **Téléphone** : les boutons « Plein écran » et langue ne flottent plus par-dessus le jeu (ils masquaient « VRAI », les boutons de confiance et le vote) ; ils restent en haut de page.
- **Version anglaise** : les sources fermées affichaient « clique pour faire apparaître » en français.
- **Mode 10 questions** : « Mode complet, toutes les énigmes » devient « Enquête longue, 10 questions tirées au sort » (le niveau en compte 24 à 72).
- **Guide de première visite** : il ne s'ouvre plus par-dessus une partie si le joueur a déjà choisi un niveau dans la demi-seconde.
- **Mode histoire** : le champ du prénom a enfin son style (il s'affichait en petit champ blanc).

---

## Mise à jour, 1er octobre 2026 (une enquête en étapes, et des personnes à vérifier)

### 🪜 Tous niveaux : l'enquête se déroule étape par étape

1. L'affirmation s'affiche seule, avec un bouton « J'ai lu l'affirmation ».
2. Le curseur apparaît : « Évalue cette affirmation avec le curseur ».
3. Le bouton « Révéler les sources » fait apparaître les sources.
4. Après chaque source (confiance oui/non ou note sur 7, comme avant), le petit curseur est **directement là**, à sa position du moment, avec la question « Veux-tu modifier ton curseur ? » et un seul bouton « Continuer ». Fini le « Oui / Non » avant d'ajuster : on le bouge si on veut.
5. Le vote n'apparaît qu'une fois **toutes** les sources ouvertes.

En mode histoire, la scène fait déjà lire l'affirmation : le jeu commence directement au curseur.

### 🔍 Fact-Checker Confirmé : les personnes n'ont plus qu'un nom

Toute source qui est une personne (chercheur, médecin, influenceur, coach, blogueur, youtubeur…) n'affiche plus que **un prénom et un nom**, son support (« Plateau télé », « Publication Instagram »…) et sa citation, sans sa profession. La loupe « Enquêter sur cette personne » ouvre un faux moteur de recherche, **Fouineur**, avec 3 résultats : page d'université ou d'hôpital, profil professionnel, article de presse, fiche de publications scientifiques, chaîne vidéo, page de vente… C'est en les lisant que l'élève découvre si la personne est compétente **dans le domaine dont elle parle**. Environ une personne sur trois a un **homonyme** parmi les résultats, pour apprendre à vérifier qu'on parle de la bonne personne. Le vrai profil est révélé au verdict.

- 65 personnes, 195 fausses pages, en français **et** en anglais. Personnes, institutions, médias et sites sont **fictifs**.
- Les trois personnes réelles (Andrew Wakefield, William Happer, Nicole Avena) gardent leur vrai nom : leur loupe ouvre une vraie recherche sur Internet, rien n'est inventé à leur sujet.
- Cinq citations ont été retouchées parce qu'elles dévoilaient le métier (« mes patients », « aux urgences »…).

> Fichiers : `personnes_pro.js` (les personnes et leurs pages), `enquete.js` (le moteur de recherche), styles en fin de `fakemetre.css`. Sauvegarde des fichiers d'avant dans `_sauvegarde-2026-10-01/`.

---

## Mise à jour, 26 septembre 2026 (mode histoire)

### 📖 Apprenti Détective : le mode histoire « La Gazette du préau »

Une nouvelle façon de jouer au niveau Apprenti. Le joueur devient reporter du journal du collège pendant une semaine : chaque jour, du lundi au vendredi, une rumeur arrive à la rédaction (groupe WhatsApp de la classe, mot passé en cours, vidéo dans le bus, magazine…). Il enquête avec les sources, comme d'habitude, puis répond à la rédactrice en chef : **on publie ou pas ?**

- **Personnage** : prénom et « il » ou « elle » (pour les accords du récit) ; avatar facultatif (coiffure, couleur des cheveux, de peau, du tee-shirt, lunettes). Gardé en mémoire pour la partie suivante.
- **Questions tirées au sort** parmi les affirmations Apprenti, amenées par des scènes variées ; après le verdict, une conséquence dans la Gazette (une vraie info en une, un rectificatif, un scoop raté).
- **Jauge « confiance des lecteurs »** : +10 par bonne réponse, −15 pour une fausse info publiée, −10 pour une vraie info écartée. Publier une fake news coûte plus cher que rater un scoop.
- **Trois fins** : carte de presse officielle (80 % et plus), reporter stagiaire (45 à 79 %), édition reportée (moins de 45 %). Le score, le bilan et les conseils restent affichés en dessous.

> En français seulement pour l'instant (la carte n'apparaît pas dans la version anglaise). Fichiers : `histoire.js` et `histoire.css`, chargés par `index.html`.

---

## Mise à jour, 24 septembre 2026 (la Lune qui s'éloigne, les empreintes des jumeaux)

### 🌙 Apprenti Détective : « La Lune s'éloigne de la Terre de quelques centimètres chaque année » → **VRAI**

Environ 3,8 cm par an, mesurés depuis 1969 par laser sur les miroirs déposés par les missions Apollo (NASA, JPL ; en France, la station laser de l'Observatoire de la Côte d'Azur). Elle paraît fausse, et c'est le but : le niveau Junior manquait d'affirmations vraies (8 sur 23). Sources : la **NASA** et un **astronome** qui fait les mesures (fiables) ; **« mon intuition »** (« je la vois toujours pareille ») et un **post viral** qui part du fait vrai mais l'exagère (« dans 10 ans on ne la verra plus ») (non fiables) : une info vraie peut être déformée.

### 🧬 Enquêteur Junior : « Les vrais jumeaux ont des empreintes digitales identiques » → **FAUX**

Même ADN, mais les empreintes se dessinent vers le 3e-4e mois de grossesse et dépendent de la position du fœtus et de la pression autour des doigts. Placée à côté des ongles et cheveux après la mort (déjà présente à ce niveau, non dupliquée) : un mythe réfuté par un fait de remplacement propre. Sources : la **police scientifique** et une **généticienne** (fiables) ; une **série policière** et **« mon cousin »** et son « c'est logique » (non fiables).

> **Total : +1 question Junior (vraie), +1 question Enquêteur (fausse)**, en français **et** en anglais, ajoutées en fin de tableau pour garder l'alignement FR/EN. Corpus : **24 Junior (9 VRAI), 44 Enquêteur**, 72 Fact-Checker.

---

## Mise à jour, 11 septembre 2026 (le clavier QWERTY « conçu pour ralentir »)

### ⌨️ Une affirmation de plus au niveau Fact-Checker

« Le clavier QWERTY, et l'AZERTY français qui en dérive, ont été conçus pour ralentir volontairement la frappe » → **FAUX**. « Conçu pour ralentir » prête aux inventeurs une intention qu'aucun document d'époque ne formule. Ce qui est établi est une contrainte mécanique : sur les machines de 1870, les tiges de deux lettres frappées coup sur coup pouvaient s'accrocher, et la disposition éloigne certaines paires fréquentes — le but étant de frapper **sans s'interrompre**, l'inverse de ralentir. Et cette explication-là est elle-même discutée : Yasuoka et Yasuoka (*Zinbun*, université de Kyoto, 2011) font remonter la disposition aux télégraphistes qui transcrivaient le morse. L'AZERTY, lui, apparaît vers 1900 sans inventeur identifié ni document d'origine.

**Pourquoi le niveau Pro et pas Enquêteur Junior.** C'est bien un mythe tenace, mais les mythes du niveau Enquêteur se réfutent par un fait de remplacement propre (le bulletin scolaire d'Einstein, les casques vikings sans cornes). Ici il n'y en a pas : la réfutation tient à une distinction — **l'intention prêtée n'est pas l'effet mécanique** — et la vraie cause reste débattue entre historiens. Le joueur doit accepter une réponse incomplète (« on ne sait pas exactement, mais pas ça »), ce qui est le geste du niveau Pro, et c'est la même nuance que l'item sur 1933 (« légal » n'est pas « démocratique »).

Les quatre sources, en **3 fiables sur 4** — hors du motif 2/4 :
- un **historien des techniques** (fiable) qui sépare la contrainte de l'intention, et note qu'une machine vendue pour aller plus vite que la plume n'avait aucun intérêt commercial à freiner ;
- l'**article de *Zinbun*** (fiable), qui annonce ses archives et sa période — et qui **contredit en partie la source précédente** sur la cause réelle : deux sources fiables peuvent ne pas être d'accord entre elles tout en écartant la même légende ;
- une **notice d'encyclopédie en ligne** (fiable) qui donne l'explication classique du blocage des tiges, mais sans date ni références et comme si la question était réglée : fiable ne veut pas dire infaillible, et une source peut suffire à écarter une légende sans donner la réponse définitive ;
- un **commentaire de forum** (non fiable) qui s'appuie sur une **étude réelle** — celle de la marine américaine, 1944 — menée sous la direction d'August Dvorak lui-même, promoteur du clavier concurrent. Le test de l'administration fédérale de 1956 n'avait trouvé aucun avantage, et la réévaluation de 1990 dans une revue d'économie a montré que les gains annoncés ne tenaient pas. C'est la source la plus piégeuse de l'item : citer une étude réelle ne suffit pas, il faut savoir qui l'a faite — et « le Dvorak est plus rapide » ne prouve pas « le QWERTY a été fait pour freiner ».

> **Total : +1 question Pro**, en français **et** en anglais. Corpus : 23 Junior, 43 Enquêteur, **72 Fact-Checker**.
>
> ⚠️ **Effet sur la recette D3** : l'item est FAUX, donc le niveau Pro passe de **26 VRAI sur 71 (36,6 %) à 26 sur 72 (36,1 %)**. Pour atteindre les 38 % visés il faudrait désormais **28 VRAI**, soit **deux** affirmations vraies à écrire au lieu d'une.

---

## Mise à jour, 8 septembre 2026 (« ramdam » vient de « ramadan »)

### 📖 Une affirmation VRAIE de plus au niveau Fact-Checker

« Le mot ramdam, qui signifie faire du bruit, vient de ramadan » → **VRAI**. Attesté en 1890 dans l'argot des soldats de l'Armée d'Afrique, emprunté à l'arabe maghrébin *ramdān* : les veillées qui suivaient la rupture du jeûne étaient bruyantes, et les soldats ont retenu le bruit. Le Trésor de la langue française (CNRTL) et le Larousse donnent la même origine ; en 2010, le concours Francomot a proposé « ramdam » pour remplacer « buzz ».

Ce qui trompe ici : les fausses étymologies pullulent, et celle-ci a l'air trop belle. Les quatre sources travaillent ce réflexe :
- le **Trésor de la langue française** (fiable), avec date, langue d'emprunt et mécanisme du sens ;
- une **historienne de la langue** (fiable), qui replace le mot dans la série *toubib, bled, kif* ;
- un **commentaire sous un article** (non fiable) qui refuse l'origine arabe par hostilité — « tout ça pour nous faire croire à l'influence de l'arabe sur le français ! » — en l'habillant d'une onomatopée (« comme badaboum ») : le motif se lit dans la dernière phrase, et l'argument tombe dès qu'on ouvre un dictionnaire. C'est la réaction que l'affirmation déclenche pour de vrai, et le feedback dit ce qu'elle est : une conclusion refusée parce qu'elle déplaît, pas une objection ;
- une **publication virale** (non fiable) qui a raison sur le verdict mais invente l'histoire (Napoléon en Égypte, 1798, ses mémoires) : avoir raison par accident ne rend pas une source fiable.

Le rendu des sources « livre » accepte désormais le type **dictionnaire** (`bookType:'dictionnaire'` / `'dictionary'`), avec son étiquette et sa tranche.

> **Total : +1 question Pro**, en français **et** en anglais. Le niveau Pro passe à **26 VRAI sur 71 (36,6 %)** ; il reste **une** affirmation vraie à écrire pour atteindre les 38 % visés par la tâche D3.

---

## Mise à jour, 6 septembre 2026 (onze affirmations vraies en Pro, et le ménage du corpus)

### 🎯 Onze affirmations VRAIES ajoutées au niveau Fact-Checker (décision D22)

Le niveau Pro souffrait d'un défaut de conception : le corpus penchait tellement vers FAUX (15 VRAI sur 59) qu'un joueur qui répondait « faux » à tout ce qui a l'air compliqué gagnait sans réfléchir. Onze affirmations **vraies, vérifiables et contre-intuitives** entrent au niveau Pro : elles déclenchent le réflexe « ça sent l'exagération » avant que la vérification ne le démente.

Paracétamol au mécanisme inexpliqué · transplantation fécale approuvée par la FDA · couche d'ozone qui se referme vers 2066 · forêt française doublée depuis le XIXᵉ siècle · pluies acides réglées par le traité de 1979 · Cléopâtre plus proche de nous que des pyramides · mammouths encore vivants sous l'Ancien Empire · rotation des mots de passe déconseillée par la CNIL et l'ANSSI · plus d'abonnements mobiles que d'humains · alcool divisé par 2,5 en France depuis 1961 · mortalité des moins de 5 ans plus que divisée par deux depuis 1990.

Toutes les sources de référence ont été ouvertes et lues ; les sources fiables portent une URL réelle quand elle existe.

### 🎲 Le motif « 2 fiables sur 4 » n'est plus devinable

124 questions sur 126 avaient exactement deux sources fiables et deux non fiables : un joueur qui en identifiait deux savait par déduction ce qu'étaient les deux autres. **Vingt et une questions Pro sont désormais hors de ce motif** : huit en 3 fiables sur 4, six en 1 sur 4, sept en 2 sur 3. Le barème s'y adapte seul, `maxPtsQuestion()` comptant la composition réelle de chaque question.

Neuf questions existantes ont été retouchées pour cela. Le principe d'écriture : **une source fiable qui ne prouve pas l'affirmation** (une notice officielle muette sur la question posée, une étude qui refuse la causalité, une enquête qui mesure la diffusion d'une croyance et non sa validité) et **une source douteuse qui a l'air sérieuse** (un raisonnement valide sur une prémisse fausse, un article juste mais non daté). McKinsey passe en source non fiable sur la question de l'IA et de l'emploi : le cabinet vend le conseil en transformation qu'il prédit, et ce conflit d'intérêts servait déjà à écarter le directeur IA de la même question.

### 🗣️ Le ton du niveau Pro (décision V7)

Les feedbacks de source s'ouvraient sur une interjection héritée du niveau Junior (« Piégé(e) ! », « Dommage ! », « Bravo ! »). Le niveau Pro s'adresse aussi à des lycéens et à des adultes en conférence : **445 interjections retirées par langue**. La leçon est conservée ; le récapitulatif affiché au verdict marque déjà chaque source d'un ✓ ou d'un ✗. Junior et Enquêteur gardent leur registre.

### 🔧 Exactitude — neuf corrections

- **Pluton** repasse en FAUX. Avec le rayon mesuré par New Horizons en 2015 (1 188 km), la surface de Pluton vaut 4π×R², soit environ 17,7 millions de km² : plus que les 17,1 millions de la Russie. L'affirmation était vraie tant qu'on estimait ce rayon à 1 150 km. L'encyclopédie en ligne de la question devient une source **non fiable** : elle donne encore l'ancien chiffre, sans le dater.
- **The Lancet → eLife** : l'étude Protsiv 2020 sur la baisse de la température corporelle est parue dans eLife.
- **Cochrane / Ernst → NHMRC** : la synthèse sur l'homéopathie est celle du conseil australien de la santé et de la recherche médicale (2015) — 57 revues systématiques, 61 affections.
- **Vaccins et autisme** : le titre de la source et sa citation donnaient deux chiffres différents. Les deux disent désormais 138 études et 23 millions d'enfants ; premier auteur Di Pietrantonj ; le lien renvoie à la Cochrane Library.
- **FAO** : les 14,5 % viennent du rapport de 2013, pas de « Livestock's Long Shadow » (2006), qui avançait 18 %.
- **Munich Re** : l'assureur parle d'un triplement des événements dommageables depuis 1980, pas d'une multiplication par cinq.
- **Jeux vidéo** : le verdict VRAI contredisait une explication qui concluait à une simplification. La question passe en FAUX nuancé, miroir exact de celle sur le bio.
- **Bilingues** : l'explication annonçait une nuance que le champ `nuance` ne portait pas. Un joueur qui répondait « pas de consensus clair » perdait des points ; il en gagne.
- **Carottes** : deux questions Junior posaient la même affirmation avec le même verdict. Elles sont fusionnées ; celle qui reste garde l'origine du mythe — la propagande britannique de 1940 destinée à cacher le radar — et l'archive de l'Imperial War Museum.

Un bug ancien corrigé au passage : côté anglais, une source fiable portait la clé `db` au lieu de `dg`. Un joueur qui s'en méfiait ne lisait aucun retour.

### 📌 Ce qui reste à faire

**Le niveau Pro est à 25 VRAI sur 70, soit 35,7 %.** La recette de la tâche D3 visait 38 %, ce qui demanderait 27 VRAI : les onze retenues n'y suffisent pas arithmétiquement. **Deux affirmations vraies restent à écrire** — rédigées, sourcées et vérifiées sur le modèle des douze candidates de la décision D19 — et à faire arbitrer par Antonin.

> **Total : +11 questions Pro, −1 question Junior**, en français **et** en anglais. Corpus : 23 Junior, 43 Enquêteur, 70 Fact-Checker.

---

## Mise à jour, 27 juin 2026 (question « toucher un animal sauvage »)

### 🦌 1 nouvelle question Enquêteur, où le format ne dit RIEN de la fiabilité

Question inédite au **niveau Enquêteur** : « Si on touche un bébé animal sauvage, sa mère l'abandonnera à cause de l'odeur » → **FAUX** (mythe très répandu ; les oiseaux ont un odorat faible, les mammifères reconnaissent leur petit autrement). À retenir quand même : on ne touche pas les animaux sauvages, mais pour d'autres raisons (stress, maladies, et le petit laissé seul n'est presque jamais abandonné).

Particularité : les **4 sources brouillent volontairement le réflexe « réseau social = faux, expert = vrai »**.
- Un **compte X de vulgarisation** (réseau social) est… **fiable** : il explique le mécanisme.
- Un **animateur nature** (figure d'autorité) répète le **mythe**.
- Un **vétérinaire de la faune** donne le vrai mécanisme et un chiffre concret (fiable).
- Un **beau guide nature** (format rassurant) dramatise et se trompe.

Le joueur ne peut trancher qu'en lisant le **contenu** : mécanisme + nuance + chiffres = fiable ; « jamais / aussitôt / définitivement » + peur + aucune source = mythe.

> **Total ajouté : +1 question** Enquêteur, en français **et** en anglais.

---

## Mise à jour, 14 juin 2026 (lot « Sources d'apparence fiable »)

### 🧐 3 nouvelles questions Fact-Checker, où toutes les sources ont l'air sérieuses

Trois questions inédites au **niveau Fact-Checker**, conçues sur un principe différent : ici, **aucune source « réseau social »**. Les quatre sources de chaque question ont toutes l'apparence du sérieux (étude, expert, livre, conférence, revue), avec des textes longs à lire. Le joueur doit apprendre à départager le vrai du faux malgré l'habillage crédible : repérer un **conflit d'intérêts** (étude financée par l'industrie, consultant qui vend sa solution), une **promesse qui dépasse les preuves**, ou un raisonnement qui glisse de la corrélation au destin.

- **Aliments ultra-transformés** (VRAI) : ils augmentent bien le risque d'obésité, de maladies cardiovasculaires et de mortalité (essai randomisé du NIH + cohortes), face à une revue financée par l'industrie et un nutritionniste télé qui réduit tout aux calories.
- **Le QI prédicteur de réussite** (VRAI, nuancé) : il prédit réellement une part de la réussite scolaire et professionnelle, sans la déterminer. Cas particulier : les **4 sources sont toutes scientifiques mais contradictoires** ; deux sont fiables (elles débattent de l'ampleur de l'effet), deux sont aux extrêmes (tout-génétique / le QI ne prédit rien).
- **Lire les micro-expressions** (FAUX) : détecter les mensonges sur un visage ne marche guère mieux que le hasard (~54 %), malgré un « expert en langage corporel » et une conférence inspirante.

> **Total ajouté : +3 questions** Fact-Checker, en français **et** en anglais. Le jeu passe de 111 à **114 questions par langue**.

---

## Mise à jour — 14 juin 2026 (lots « Découvertes » & « Animaux »)

### 🌍 17 nouvelles questions Enquêteur — géographie, histoire, espace

Le **niveau Enquêteur** s'enrichit de 17 questions « incroyable mais vrai » (sauf la première, un mythe à corriger), pensées pour entraîner le réflexe : **ne pas rejeter un fait surprenant, mais le vérifier**.

- **Idée reçue corrigée** : « les humains descendent des singes actuels » → faux (ancêtre commun).
- **Vrais faits étonnants** : la Russie plus vaste que Pluton · la projection de Mercator qui rapetisse l'Afrique · le Chimborazo plus loin du centre de la Terre que l'Everest · Cléopâtre plus proche de l'iPhone que des pyramides · sur Vénus, le jour dure plus que l'année · l'origine tchèque du mot « robot » · Oxford plus ancien que l'Empire aztèque · le lac Vostok sous la glace · la faible lumière émise par le corps · les 12 fuseaux horaires de la France · la tyrolienne Espagne→Portugal · l'Alaska à la fois le plus à l'ouest et à l'est · les îles Diomède (~21 h d'écart) · la plus grande cascade, sous-marine · l'Amazonie fertilisée par le Sahara · plus d'étoiles que de grains de sable.

### 🦋 5 nouvelles questions Apprenti — animaux & nature

Cinq questions toutes simples et **vraies** pour les plus jeunes : les **crottes cubiques du wombat**, les **papillons qui goûtent avec leurs pattes**, les **pupilles rectangulaires des chèvres**, le **Canada champion des lacs**, et la **méduse qui peut redevenir « bébé »**.

> **Total ajouté ces deux jours : +43 questions** (21 Fact-Checker + 17 Enquêteur + 5 Apprenti), en français **et** en anglais. Le jeu passe de 68 à **111 questions par langue**.

---

## Mise à jour — 13 juin 2026 (lot « Raisonnement »)

### 🧮 9 nouvelles questions Fact-Checker — pièges de logique et de statistiques

Un gros lot de questions inédites rejoint le **niveau Fact-Checker**, autour des erreurs de raisonnement les plus subtiles (confusion entre statistique et causalité, entre modèle et réalité) :

1. **« Un trait héréditaire à 80 % est dû à 80 % aux gènes chez chaque personne »** → l'héritabilité décrit une *population*, pas un individu.
2. **« Espérance de vie de 30 ans = la plupart mouraient vers 30 ans »** *(nuancée)* → la mortalité infantile écrase la moyenne.
3. **« À force d'antibiotiques, c'est notre corps qui devient résistant »** → ce sont les bactéries, pas l'organisme.
4. **« Aller mieux sous placebo prouve que la pensée guérit »** *(nuancée)* → régression vers la moyenne et évolution naturelle de la maladie.
5. **« L'évolution perfectionne progressivement les espèces »** → la sélection n'a ni but ni sommet.
6. **« Une espèce fabrique la mutation dont elle a besoin »** → les mutations sont aléatoires (expérience de Luria-Delbrück).
7. **« En quantique, la conscience crée la réalité »** *(nuancée)* → un simple détecteur suffit à « mesurer ».
8. **« La vie contredit la thermodynamique (entropie) »** → la Terre est un système ouvert alimenté par le Soleil.
9. **« Un trou noir aspire tout autour de lui »** → à distance, même gravité qu'une masse équivalente.

**Nouveauté pédagogique sur les sources :** ce lot introduit, **de temps en temps seulement** (pour ne pas en faire une règle devinable), des sources au **format « peu fiable » (réseau social, vidéo) qui sont en réalité fiables** car tenues par un vulgarisateur compétent qui cite ses preuves — et inversement des formats prestigieux (livre, manuel, documentaire) qui se trompent. Objectif : apprendre à juger **qui parle et avec quelles preuves**, pas l'emballage.

### 🌌 5 questions « controverses » — quand la science n'a PAS (encore) tranché

Toujours au **niveau Fact-Checker**, cinq questions **nuancées** sur de vrais débats scientifiques ouverts en 2026. Le piège : croire que « la science a forcément une réponse définitive ».

1. **La conscience** — neurosciences : énigme toujours ouverte (expérience adverse *Nature* 2025, sans vainqueur).
2. **La cosmologie** — tension de Hubble et indices de DESI : le modèle est peut-être incomplet.
3. **L'origine de la vie** — plusieurs scénarios sérieux encore en compétition.
4. **Les points de bascule du climat** — ⚠️ l'origine **humaine** du réchauffement fait consensus ; seuls les **seuils exacts** sont incertains (la question apprend à ne pas confondre les deux).
5. **L'IA consciente** — débat ouvert, faute même de test partagé de la conscience.

### 🤯 7 questions « incroyable mais vrai » — ne pas rejeter un fait surprenant

Sept faits **réellement établis** mais difficiles à croire, pour entraîner le réflexe inverse : ne pas écarter une info juste parce qu'elle paraît folle (ni la déformer) :

- Ta tête vieillit un peu plus vite que tes pieds (relativité, GPS) · Réacteurs nucléaires naturels d'Oklo · Les orages produisent de l'antimatière · ~8 % de notre ADN est d'origine virale · Sur Mercure, le Soleil peut « reculer » · Des microbes survivent 100 millions d'années · Une cuillère d'étoile à neutrons ≈ 1 milliard de tonnes.

> **Bilan niveau Fact-Checker : +21 questions** (9 raisonnement + 5 controverses + 7 faits vrais).

---

## Mise à jour — 13 juin 2026

### 🧠 Deux nouvelles questions sur les idées reçues

Deux questions inédites font leur entrée, sur des mythes très répandus :

- **Niveau Enquêteur** — *« Quand on communique, les mots ne comptent que pour 7 % du message : 38 % vient de la voix et 55 % du corps. »* C'est la fameuse règle « 7-38-55 » de Mehrabian, l'un des mythes les plus tenaces des formations en communication. Le joueur découvre que ces chiffres, bien réels à l'origine, ne valent que pour un cas très précis (un message contradictoire portant sur une émotion) — et que les généraliser est abusif… ce que l'auteur lui-même a rappelé !

- **Niveau Fact-Checker** — *« L'être humain peut refouler un souvenir traumatisant, qui resurgit intact des années plus tard. »* Une **question nuancée** au cœur d'une vraie controverse scientifique (les « memory wars »). Elle apprend à distinguer un débat d'experts légitime d'une fausse certitude vendue par certains thérapeutes — et à se méfier des « souvenirs retrouvés » sous suggestion.

Comme toujours, chaque question propose **4 sources à évaluer** : certaines fiables (avec liens vers les études d'origine), d'autres trompeuses.

---

## Mise à jour — 23 mai 2026

### 🔍 Sources masquées jusqu'au premier clic

**Avant :** Les boutons de sources affichaient directement le nom et la description de chaque source (ex : "Revue Nature", "Post Instagram viral"), ce qui donnait des indices dès le départ.

**Maintenant :** Les sources s'affichent simplement comme **Source 1**, **Source 2**, **Source 3**, **Source 4** — sans aucun indice sur leur nature ou leur fiabilité. Le joueur doit cliquer pour découvrir de quoi il s'agit.

**Une fois cliquée**, la source révèle son titre, sa description et son emoji directement sur le bouton de la page principale. Le joueur sait ainsi quelles sources il a déjà consultées, sans que les non-consultées ne dévoilent leurs informations à l'avance.

**Impact pédagogique :** Le joueur est incité à consulter toutes les sources plutôt que de présélectionner celles qui semblent fiables d'après leur nom, ce qui renforce l'exercice d'esprit critique.

---

## Mise à jour — Mai 2026

### 📸 Illustrations dans les sources
Les sources peuvent désormais afficher une image pour rendre l'évaluation plus réaliste et immersive.

- Les **posts Instagram, TikTok et contenus viraux** s'affichent comme de vrais posts sur les réseaux sociaux : photo, nom du compte, nombre de likes, date de publication.
- Les **emballages de produits** s'affichent directement en photo, comme si vous les teniez en main.
- Les sources sans image continuent de fonctionner exactement comme avant.

**Sources déjà illustrées (version française) :**
- Post Instagram viral — autruche dans le sable
- Mème Instagram viral — mémoire des poissons
- Quiz Instagram — couleur des flamants roses
- Vidéo Instagram — tournesols et soleil
- Post viral "Le saviez-vous ?" — Edison et l'ampoule
- Influenceur nutrition — produits chimiques toxiques
- Militant vegan — émissions de l'élevage
- Emballage d'un jus de carotte bio

---

### ✏️ Mode Créateur : ajoutez vos propres illustrations
Lorsque vous créez vos propres séries de questions, vous pouvez maintenant **ajouter une image à chaque source** pour la rendre plus visuelle.

**Comment ça marche :**
1. Dans le Mode Créateur, ajoutez ou modifiez une source.
2. Dans la section **"📸 Illustration (faux post Instagram)"**, cliquez sur **"Ajouter une image"**.
3. Choisissez une image depuis votre appareil (JPEG, PNG ou WebP, max 2 Mo).
4. L'image s'affiche immédiatement en aperçu avec le cadre Instagram.
5. Personnalisez le **nom du compte**, le **lieu**, le **nombre de likes** et la **date** pour rendre le post plus crédible.

> L'image est sauvegardée avec votre série de questions et incluse dans les exports — pas besoin d'héberger un fichier séparément.

---

### 🗂️ Autres améliorations

- **Fermer une source sans l'évaluer** : cliquez en dehors du panneau source pour le fermer à tout moment, sans être obligé de donner une note.
- **Corrections typographiques** dans les textes de feedback (guillemets, apostrophes).

---

## Historique des versions précédentes

### Avril – Mai 2026
- Ajout de 15 nouvelles questions (5 par niveau)
- Fusion des versions française et anglaise en un seul fichier avec changement de langue instantané
- Mode Créateur : import/export JSON et CSV, historique des parties, rapport de validation
- Sécurité : échappement HTML sur tous les rendus dynamiques
- Correction du re-clic sur une source pour modifier sa note

### Mars – Avril 2026
- Lancement public de FakeMètre
- 3 niveaux de jeu : Apprenti, Enquêteur, Fact-Checker
- Mode Créateur : créez et partagez vos propres questions
- Mode Communauté : jouez les questions créées par d'autres
- Version bilingue français / anglais
