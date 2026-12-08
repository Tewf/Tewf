# Bonjour, je suis Mohamed 👋

🇬🇧 [English version](README.md)

Étudiant en M1 **Intelligence Artificielle** à l'**Université Grenoble Alpes**
(UFR IM²AG et Ensimag), lauréat de la bourse d'excellence **EFELIA-MIAI** et
titulaire du statut national **étudiant-entrepreneur** (SNEE).

Tout ce qui suit, en plus long et avec les figures :
**[tewf.github.io](https://tewf.github.io)**

## Recherche

**[bilinear-tensor-optimization](https://github.com/Tewf/bilinear-tensor-optimization)** · [le parcourir ↗](https://tewf.github.io/bilinear-tensor-optimization/) · *LJK, Université Grenoble Alpes · sous la direction de Jean-Guillaume Dumas · mai à juillet 2024*

Le rang d'une application bilinéaire est le nombre de multiplications qu'elle demande ; le
sept-au-lieu-de-huit de Strassen en est le cas connu. Une recherche heuristique sur des
bases alternatives fait passer la multiplication de polynômes 5×5 sur GF(2) de **25
multiplications à 14**, et réduit quatre applications de référence de 37 % à 44 %. Elle ne
prouve pas que ces décompositions sont optimales.

**[tensor-rank-toolkit](https://github.com/Tewf/tensor-rank-toolkit)** · [le parcourir ↗](https://tewf.github.io/tensor-rank-toolkit/) · *la même question, poursuivie de façon indépendante en C++20 sur Givaro · v0.4.1*

Là où le stage cherchait heuristiquement, celui-ci décide. Il va d'une descente bon marché
jusqu'à un encodage SAT dont les réfutations se vérifient en DRAT. Sur la même application
5×5 sur GF(2) que le stage amenait à 14 produits, une recherche exhaustive fixe le rang à
exactement **13**, en réfutant 12 sur 146 millions de nœuds. Rien ici n'est jamais un
flottant, donc un rang annoncé est un fait sur l'application et non un artefact d'arrondi.

Les multiplications ne sont que la moitié du coût : les additions, elles, tiennent au
nombre de coefficients non nuls des opérateurs. Sur ceux d'un schéma ⟨3,3,3⟩ de rang 23
déjà publié, il passe de **221 non-nuls à 128**. Ce 128 est le **minimum que tout
changement de base peut atteindre**, non le meilleur résultat trouvé. `main` garde ce qui
a gagné ; `rejected-experiments` garde ce qui a perdu, avec ses preuves.

**[IA-Economie-Strategique](https://github.com/Tewf/IA-Economie-Strategique)** · [le parcourir ↗](https://tewf.github.io/IA-Economie-Strategique/) · [l'article ↗](https://tewf.github.io/IA-Economie-Strategique/article/paper.fr.html) · *GAEL, UGA et INRAE · sous la direction d'Alexis Garapin et Olivier Bonroy · janvier à avril 2025*

Les algorithmes de tarification entretiennent-ils la collusion tacite ou la rompent-ils ?
Le stage a proposé deux mécanismes sans en exécuter aucun, et je les ai depuis exécutés
tous les deux. L'agent d'imitation termine **huitième sur huit, derrière un tirage à pile
ou face**.

Cinq modèles de langage locaux ont ensuite joué 220 matchs : placés sur une ouverture de
défection mutuelle, **trois des quatre modèles lisibles n'en sortent jamais**, et un
message non contraignant n'en libère exactement qu'un. Sortir d'un régime imposé est une
propriété du modèle plutôt que du canal.

**[FrankWolfe.jl](https://github.com/ZIB-IOL/FrankWolfe.jl/pull/649)** · [les mesures ↗](https://github.com/Tewf/frankwolfe-active-set-lookup) · *contribution amont, fusionnée en septembre 2026*

Une comparaison remplace un parcours linéaire de l'ensemble actif : le sommet du
LMO est absent dès que `⟨g,v⟩ < ⟨g,s⟩`, donc `find_atom` n'a jamais à chercher.
Fusionnée comme PR #649, refermant une issue ouverte depuis 2021, avec les mesures
sur exécutions réelles dans leur propre dépôt.

## Projets et cursus

**[after-hours](https://github.com/Tewf/after-hours)** · [parcourir ↗](https://tewf.github.io/after-hours/)

Un CNN qui apprend Flappy Bird à partir des pixels bruts, où le plus grand gain vient de
l'observation et non d'un hyperparamètre. Prendre le canal bleu plutôt qu'un niveau de
gris de luminance fait passer l'agent de 0,4 à **12,65** tuyaux au même budget de 250k pas.
À côté, un solveur 3-SAT sur GF(2) et l'impôt français modélisé avec la fonction W de
Lambert.

**[University-Coursework](https://github.com/Tewf/University-Coursework)** · [parcourir ↗](https://tewf.github.io/University-Coursework/)

La Licence MIASHS et le M1 IA à l'UGA, de bout en bout. Un solveur du voyageur de commerce
en C++20 : son insertion par paire la plus éloignée termine en médiane 7,6 % au-dessus de
l'optimum sur 15 instances TSPLIB, et chaque tournée est dessinée. Des prix hédoniques sur
des données foncières ouvertes, où c'est la spécification log-linéaire qui fait tenir le
modèle, et cinq classifieurs évalués sur 24 000 parfums.

**[reader-ergonomics](https://github.com/Tewf/reader-ergonomics)** · [le parcourir ↗](https://tewf.github.io/reader-ergonomics/)

Ce que les sciences cognitives, la psycholinguistique et le génie logiciel ont mesuré sur
l'écriture qui coûte le moins possible au lecteur, rassemblé dans un standard où chaque
principe dit la force de ses preuves. Ses vérifications ne demandent que la bibliothèque
standard de Python : les constats exacts font échouer l'exécution, et les questions
qu'aucun programme ne peut trancher sont écrites dans un fichier pour qu'une personne
les règle. Une seule personne le maintient avec des agents d'IA, et il n'est pas relu
par des pairs.

---

| | |
|---|---|
| **Langages** | C++ · Python · Java · R · Julia · SQL · Prolog |
| **Bibliothèques** | PyTorch · scikit-learn · tidyverse · Quarto |
| **Langues parlées** | arabe · français · anglais |

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohamed%20Hamlil-blue?logo=linkedin)](https://linkedin.com/in/mohamedalitewfikhamlil)
[![Email](https://img.shields.io/badge/Email-UGA-blue?logo=gmail)](mailto:mohamed.hamlil@etu.univ-grenoble-alpes.fr)
