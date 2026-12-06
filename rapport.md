---
title: "Labo 2 - Heuristique DSATUR"
author: Bleuer Rémy, Duruz Florian
date: 26.11.2026
geometry: margin=2cm
output: pdf_document
---

> **Note:** une IA a été utilisée pour la mise en forme du document ainsi que pour la mise en forme des formules mathématiques et des symboles.

## Tableau des résultats

Temps: moyenne sur 20 répétitions, après 5 exécutions d'échauffement.

| Instance | n | m | Δ | D | Couleurs LF | Couleurs DSATUR | Gain DSATUR sur LF | Temps LF en µs | Temps DSATUR en µs | Augmentation entre DSATUR et LF |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| EX_SERIE1_4_a | 8 | 13 | 4 | 0,464 | 4 | 3 | 25,0 % | 4,0 | 4,6 | 13,9 % |
| Flat1000_50 | 1000 | 245000 | 520 | 0,490 | 123 | 114 | 7,3 % | 1506,5 | 3212,6 | 113,2 % |
| Flat1000_60 | 1000 | 245830 | 524 | 0,492 | 121 | 114 | 5,8 % | 1008,8 | 2859,3 | 183,5 % |
| Flat1000_76 | 1000 | 246708 | 532 | 0,494 | 123 | 115 | 6,5 % | 1017,0 | 2603,7 | 156,0 % |
| Queen08_08 | 64 | 728 | 27 | 0,361 | 13 | 12 | 7,7 % | 1,4 | 4,7 | 243,1 % |
| Queen10_10 | 100 | 1470 | 35 | 0,297 | 17 | 14 | 17,6 % | 2,5 | 10,2 | 314,9 % |
| Queen12_12 | 144 | 2596 | 43 | 0,252 | 19 | 16 | 15,8 % | 4,0 | 19,1 | 380,4 % |
| Queen16_16 | 256 | 6320 | 59 | 0,194 | 27 | 23 | 14,8 % | 9,4 | 57,3 | 510,5 % |
| R500_1 | 500 | 12481 | 79 | 0,100 | 33 | 30 | 9,1 % | 20,9 | 196,7 | 840,3 % |
| R500_5 | 500 | 62366 | 391 | 0,500 | 140 | 134 | 4,3 % | 92,0 | 405,1 | 340,1 % |
| R500_9 | 500 | 112302 | 499 | 0,900 | 316 | 313 | 0,9 % | 153,6 | 453,5 | 195,3 % |
| R1000_1 | 1000 | 49980 | 138 | 0,100 | 58 | 52 | 10,3 % | 543,4 | 1094,4 | 101,4 % |
| R1000_5 | 1000 | 249863 | 807 | 0,500 | 278 | 255 | 8,3 % | 1126,0 | 2282,2 | 102,7 % |
| R1000_9 | 1000 | 449626 | 999 | 0,900 | 609 | 610 | -0,2 % | 1106,9 | 2280,8 | 106,1 % |
| R2000_1 | 2000 | 200053 | 268 | 0,100 | 112 | 91 | 18,8 % | 927,8 | 4485,7 | 383,5 % |
| R2000_5 | 2000 | 999515 | 1625 | 0,500 | 542 | 519 | 4,2 % | 4185,9 | 9181,2 | 119,3 % |
| R2000_9 | 2000 | 1799047 | 1999 | 0,900 | 1221 | 1232 | -0,9 % | 5304,2 | 9577,9 | 80,6 % |
| R4000_1 | 4000 | 800073 | 509 | 0,100 | 229 | 172 | 24,9 % | 4107,0 | 18671,8 | 354,6 % |
| R4000_5 | 4000 | 3998358 | 3278 | 0,500 | 1059 | 1012 | 4,4 % | 17451,4 | 37360,2 | 114,1 % |
| R4000_9 | 4000 | 7199158 | 3999 | 0,900 | 2430 | 2456 | -1,1 % | 18566,7 | 38180,7 | 105,6 % |
| R8000_1 | 8000 | 3199456 | 1023 | 0,100 | 449 | 339 | 24,5 % | 17746,3 | 77066,5 | 334,3 % |
| R8000_5 | 8000 | 15994563 | 6548 | 0,500 | 2107 | 2050 | 2,7 % | 69288,4 | 165544,5 | 138,9 % |
| R8000_9 | 8000 | 28805651 | 7999 | 0,900 | 4842 | 4877 | -0,7 % | 75696,8 | 199653,9 | 163,8 % |

On chronomètre uniquement l'appel à `color(graph)`. Gain $= \frac{k_{LF} - k_{DSATUR}}{k_{LF}}$ (positif si DSATUR utilise moins de couleurs), augmentation $= \frac{t_{DSATUR} - t_{LF}}{t_{LF}}$ (positive si DSATUR est plus lent).

Notre DSATUR suit le pseudocode du travail précédent: recherche linéaire du sommet à chaque itération et matrice booléenne `forbiddenColors` de taille $n \times n$, donc $O(n^2)$ en temps et en espace.

## Réponses aux questions

### Question 1: Qualité des solutions

#### 1a) En comparant le nombre de couleurs utilisées, y a-t-il une supériorité systématique de DSATUR sur LF ?

Non. DSATUR utilise moins de couleurs que LF sur 19 des 23 instances, mais il en utilise un peu plus sur 4 des 5 graphes de densité 0.9, de R1000_9 à R8000_9 (par exemple 4877 contre 4842 pour R8000_9). Le gain moyen est d'environ 9 %, avec un maximum de 25 % (EX_SERIE1_4_a) et un minimum de -1.1 % (R4000_9). Les deux méthodes sont gloutonnes et aucune ne bat l'autre partout.

#### 1b) Peut-on établir un lien entre certaines caractéristiques des graphes (taille, degré maximal, densité, ...) et les performances des deux heuristiques ?

Oui, surtout avec la densité. Sur les graphes R, le gain de DSATUR baisse quand la densité monte:

| n | Gain D = 0.1 | Gain D = 0.5 | Gain D = 0.9 |
|--:|--:|--:|--:|
| 500 | 9.1 % | 4.3 % | 0.9 % |
| 1000 | 10.3 % | 8.3 % | -0.2 % |
| 2000 | 18.8 % | 4.2 % | -0.9 % |
| 4000 | 24.9 % | 4.4 % | -1.1 % |
| 8000 | 24.5 % | 2.7 % | -0.7 % |

Dans un graphe peu dense, une couleur peut être donnée à beaucoup de sommets (environ 24 par couleur pour R8000_1), donc l'ordre de coloration compte beaucoup. LF fixe cet ordre au départ alors que DSATUR l'adapte avec la saturation. Dans un graphe très dense, presque tous les sommets ont la même saturation et DSATUR choisit surtout selon le degré, comme LF. Les deux donnent alors presque le même résultat.

La taille joue surtout à faible densité: à D = 0.1, le gain passe de 9 % pour $n = 500$ à environ 25 % pour $n \geq 4000$. Le degré maximal n'apporte rien de plus, car il grandit avec $n$ et $D$. Pour LF, c'est plutôt l'écart entre les degrés qui compte: sur les graphes Flat, tous les degrés sont proches (entre 455 et 532) et le tri par degré ne sert presque à rien.

Sur les graphes Queen, DSATUR gagne entre 7.7 % et 17.6 % sur LF. Sur les graphes Flat, où les degrés presque identiques ne donnent aucune information utile à LF, DSATUR ne gagne pourtant que 6 à 7 %.

### Question 2: Temps d'exécution

#### 2a) Les temps observés sont-ils cohérents avec les complexités théoriques attendues ($O(n+m)$ pour LF, $O(n^2)$ pour DSATUR) ?

Oui. À densité fixée, $m = D \cdot n(n-1)/2$ est proportionnel à $n^2$, donc les deux complexités croissent de la même façon avec $n$. Pour les vérifier, on divise le temps par le terme dominant. Si la complexité est la bonne, le résultat doit rester à peu près constant.

| Instance | $t_{LF}/(n+m)$ [ns] | $t_{DSATUR}/n^2$ [ns] | $t_{DSATUR}/t_{LF}$ |
|---|--:|--:|--:|
| R500_1 | 1.61 | 0.79 | 9.4 |
| R500_5 | 1.46 | 1.62 | 4.4 |
| R500_9 | 1.36 | 1.81 | 3.0 |
| R1000_1 | 10.66 | 1.09 | 2.0 |
| R1000_5 | 4.49 | 2.28 | 2.0 |
| R1000_9 | 2.46 | 2.28 | 2.1 |
| R2000_1 | 4.59 | 1.12 | 4.8 |
| R2000_5 | 4.18 | 2.30 | 2.2 |
| R2000_9 | 2.95 | 2.39 | 1.8 |
| R4000_1 | 5.11 | 1.17 | 4.5 |
| R4000_5 | 4.36 | 2.34 | 2.1 |
| R4000_9 | 2.58 | 2.39 | 2.1 |
| R8000_1 | 5.53 | 1.20 | 4.3 |
| R8000_5 | 4.33 | 2.59 | 2.4 |
| R8000_9 | 2.63 | 3.12 | 2.6 |

Pour LF, $t/(n+m)$ reste entre 1.4 et 5.5 ns (hors R1000_1, voir plus bas) alors que $n+m$ varie d'un facteur 2000. Ces variations s'expliquent probablement par des effets de cache : les petits graphes tiennent sans doute entièrement en mémoire cache, et les listes d'adjacence des graphes denses se parcourent de façon plus séquentielle.

Pour DSATUR, $t/n^2$ est presque constant à densité donnée (environ 1.1 ns à D = 0.1, 2.3 ns à D = 0.5 et 0.9). Seul R8000_9 est plus lent que prévu. Ce n'est pas dû à la seule taille de la matrice, puisque R8000_1 et R8000_5 utilisent la même. Une explication possible est le nombre de couleurs beaucoup plus élevé (4877), qui rend plus longue la recherche de la plus petite couleur libre. À $n$ fixé, quand $m$ est multiplié par 9, le temps de LF est multiplié par environ 4.4 et celui de DSATUR par seulement 2 à 2.6: une bonne partie du travail de DSATUR coûte $n^2$ quel que soit le nombre d'arêtes.

Deux mesures de LF sont anormalement hautes (R1000_1 et Flat1000_50). Ce sont les premières grandes instances traitées après des petites, donc l'écart vient sans doute de la JVM (compilation JIT, ramasse-miettes) et pas de l'algorithme.

#### 2b) Le gain de DSATUR en nombre de couleurs justifie-t-il son surcoût en temps ?

Oui, sauf pour les graphes très denses. Sur nos instances, DSATUR est environ 2 à 5 fois plus lent que LF sur les grands graphes (jusqu'à environ 9 fois sur les petits), mais le pire cas reste autour de 0.2 s (R8000_9). Sur R8000_1, 59 ms de plus permettent d'économiser 110 couleurs, ce qui en vaut clairement la peine. Sur R8000_9 par contre, DSATUR met 124 ms de plus pour utiliser 35 couleurs de plus. La principale limite de notre implémentation est la taille de la matrice $n \times n$ : elle compte $n^2$ cases, soit $6.4 \cdot 10^7$ pour $n = 8000$, mais $10^{10}$ pour $n = 10^5$, environ 150 fois plus.

#### 2c) Pouvez-vous identifier des contextes où vous recommanderiez l'une ou l'autre heuristique ?

Oui. On prendrait DSATUR quand chaque couleur a un coût réel (créneaux d'examens, fréquences radio, allocation de registres) et que le graphe reste de taille modérée, comme nos instances (jusqu'à 8000 sommets), puisque la matrice compte $n^2$ cases. On prendrait LF pour les très grands graphes, pour les graphes très denses, ou quand il faut recalculer une coloration très souvent. Sur des graphes de taille moyenne, on peut aussi lancer les deux et garder la meilleure coloration. Une version de DSATUR avec une file de priorité, en $O((n+m)\log n)$, éviterait la matrice $n \times n$ et rendrait DSATUR utilisable sur de grands graphes creux.

## Conclusion

DSATUR fait mieux que LF sur 19 instances sur 23, avec 9 % de couleurs en moins en moyenne. Son avance est la plus grande sur les graphes grands et peu denses et disparaît à densité 0.9. Les temps mesurés sont cohérents avec $O(n+m)$ pour LF et $O(n^2)$ pour DSATUR, qui reste 2 à 5 fois plus lent sur les grands graphes (jusqu'à environ 9 fois sur les petits). DSATUR est le bon choix quand la qualité compte et que le graphe n'est pas trop grand, LF quand le graphe est trop grand pour une matrice de $n^2$ cases.
