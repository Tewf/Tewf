# Hi, I'm Mohamed 👋

🇫🇷 [Version française](README.fr.md)

I'm an M1 student in **Artificial Intelligence** at **Université Grenoble Alpes**
(UFR IM²AG and Ensimag), holder of the **EFELIA-MIAI** excellence scholarship and
of the French **student-entrepreneur** status (SNEE).

Everything below, at more length and with the figures:
**[tewf.github.io](https://tewf.github.io)**

## Research

**[bilinear-tensor-optimization](https://github.com/Tewf/bilinear-tensor-optimization)** · [browse it ↗](https://tewf.github.io/bilinear-tensor-optimization/) · *LJK, Université Grenoble Alpes · supervised by Jean-Guillaume Dumas · May to July 2024*

The rank of a bilinear map is the number of multiplications it needs; Strassen's
seven-instead-of-eight is the known case. A heuristic search over alternative bases takes
5×5 polynomial multiplication over GF(2) from **25 multiplications to 14**, and four
benchmark maps down by 37% to 44%. It does not prove those decompositions optimal.

**[tensor-rank-toolkit](https://github.com/Tewf/tensor-rank-toolkit)** · [browse it ↗](https://tewf.github.io/tensor-rank-toolkit/) · *the same question, continued independently in C++20 on Givaro · v0.4.1*

Where the internship searched heuristically, this decides. It runs from a cheap descent up
to a SAT encoding whose refutations are checkable as DRAT. On the same 5×5 map over GF(2)
that the internship took to 14 products, an exhaustive search settles the rank at exactly
**13**, refuting 12 over 146 million nodes. Nothing here is ever a float, so a reported
rank is a fact about the map and not an artefact of rounding.

Multiplications are half the cost; the additions are set by how many nonzero entries the
operators carry. On the operators of a published rank-23 ⟨3,3,3⟩ scheme it takes **221
nonzeros to 128**. That 128 is the **least any change of basis can leave**, not merely the
best found. `main` holds what won; `rejected-experiments` holds what lost, with evidence.

**[IA-Economie-Strategique](https://github.com/Tewf/IA-Economie-Strategique)** · [browse it ↗](https://tewf.github.io/IA-Economie-Strategique/) · [the article ↗](https://tewf.github.io/IA-Economie-Strategique/article/paper.html) · *GAEL, UGA and INRAE · supervised by Alexis Garapin and Olivier Bonroy · January to April 2025*

Do pricing algorithms sustain tacit collusion or break it? The internship proposed two
mechanisms without running either, and I have since run both. The imitation agent finishes
**eighth of eight, behind a coin flip**.

Five local language models then played 220 matches: handed a mutually defecting opening,
**three of the four readable ones never leave it**, and a non-binding message frees exactly
one. Escaping an imposed regime is a property of the model rather than of the channel.

**[FrankWolfe.jl](https://github.com/ZIB-IOL/FrankWolfe.jl/pull/649)** · [the measurements ↗](https://github.com/Tewf/frankwolfe-active-set-lookup) · *upstream contribution, merged September 2026*

One comparison replaces a linear scan of the active set: the LMO's vertex is absent
whenever `⟨g,v⟩ < ⟨g,s⟩`, so `find_atom` never needs to look. Merged as PR #649,
closing an issue open since 2021, with the measurements on real runs in their own
repository.

## Projects and studies

**[after-hours](https://github.com/Tewf/after-hours)** · [browse it ↗](https://tewf.github.io/after-hours/)

A CNN learning Flappy Bird from raw pixels, where the largest gain came from the
observation rather than a hyperparameter. Taking the blue channel instead of a luminance
greyscale moved the agent from 0.4 pipes to **12.65** at the same 250k steps. Alongside it,
a 3-SAT solver over GF(2) and the French income tax modelled with the Lambert W function.

**[University-Coursework](https://github.com/Tewf/University-Coursework)** · [browse it ↗](https://tewf.github.io/University-Coursework/)

The Licence MIASHS and the M1 AI at UGA, end to end. A C++20 travelling salesman solver:
its furthest-pair insertion lands a median 7.6% above the optimum on 15 TSPLIB instances,
and every tour is drawn. Hedonic pricing on open property data, where the log-linear
specification is what makes the model work, and five classifiers evaluated over 24 000
fragrances.

**[reader-ergonomics](https://github.com/Tewf/reader-ergonomics)** · [browse it ↗](https://tewf.github.io/reader-ergonomics/)

What cognitive science, psycholinguistics and software engineering have measured about
writing that costs the reader as little as possible, in one graded standard: each
principle says how strong its evidence is. Its checks need only the Python standard
library; an exact finding fails the run, and the questions a program cannot answer are
written to a file for a person to settle. One maintainer keeps it with AI agents, and it
is not peer reviewed.

---

| | |
|---|---|
| **Languages** | C++ · Python · Java · R · Julia · SQL · Prolog |
| **Libraries** | PyTorch · scikit-learn · tidyverse · Quarto |
| **Spoken** | Arabic · French · English |

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohamed%20Hamlil-blue?logo=linkedin)](https://linkedin.com/in/mohamedalitewfikhamlil)
[![Email](https://img.shields.io/badge/Email-UGA-blue?logo=gmail)](mailto:mohamed.hamlil@etu.univ-grenoble-alpes.fr)
