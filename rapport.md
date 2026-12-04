---
title: "Labo 2 - Heuristique DSATUR"
author: Bleuer Rémy, Duruz Florian
date: 26.11.2026
geometry: margin=2cm
output: pdf_document
---

> **Note :** une IA a été utilisée pour la mise en forme du document ainsi que pour la mise en forme des formules mathématiques et des symboles.

## Tableau des résultats

Temps: moyenne sur 20 répétitions après 5 exécutions d'échauffement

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

Seul l'appel à `color(graph)` est chronométré. Gain $= \frac{k_{LF} - k_{DSATUR}}{k_{LF}}$ (positif si DSATUR utilise moins de couleurs), augmentation $= \frac{t_{DSATUR} - t_{LF}}{t_{LF}}$ (positive si DSATUR est plus lent).

DSATUR est implémenté exactement selon le pseudocode du travail précédent, sans modification : sélection linéaire du sommet à chaque itération et matrice booléenne `forbiddenColors` de taille $n \times n$, soit $O(n^2)$ en temps et en espace.

## Réponses aux questions

### Question 1 : Qualité des solutions

#### 1a) En comparant le nombre de couleurs utilisées, y a-t-il une supériorité systématique de DSATUR sur LF ?

**Réponse : non.** Sur les 23 instances, DSATUR utilise moins de couleurs que LF dans 19 cas, mais il en utilise davantage sur les 4 graphes aléatoires de densité 0.9 (R1000_9 : 610 contre 609, R2000_9 : 1232 contre 1221, R4000_9 : 2456 contre 2430, R8000_9 : 4877 contre 4842). Il n'y a aucune égalité. Le gain moyen sur l'ensemble des instances est d'environ 9.1 %, avec un maximum de 25.0 % (EX_SERIE1_4_a) et un minimum de -1.1 % (R4000_9). Ces deux méthodes restent des heuristiques gloutonnes : aucune ne garantit l'optimum et aucune ne domine l'autre sur toutes les instances.

#### 1b) Peut-on établir un lien entre certaines caractéristiques des graphes (taille, degré maximal, densité, ...) et les performances des deux heuristiques ?

**Réponse : oui.** La densité est le facteur principal, la taille compte surtout pour les graphes peu denses, et la structure du graphe (variabilité des degrés) joue aussi un rôle. Le degré maximal, en revanche, n'apporte pas d'information propre.

**La densité est la caractéristique la plus déterminante.** Sur les graphes aléatoires, à taille égale, le gain diminue nettement quand la densité augmente :

| n | Gain D = 0.1 | Gain D = 0.5 | Gain D = 0.9 |
|--:|--:|--:|--:|
| 500 | 9.1 % | 4.3 % | 0.9 % |
| 1000 | 10.3 % | 8.3 % | -0.2 % |
| 2000 | 18.8 % | 4.2 % | -0.9 % |
| 4000 | 24.9 % | 4.4 % | -1.1 % |
| 8000 | 24.5 % | 2.7 % | -0.7 % |

On peut l'expliquer par le fonctionnement de DSATUR :

- **Graphes peu denses** : chaque couleur peut être donnée à beaucoup de sommets (pour R8000_1, en moyenne $8000/339 \approx 24$ sommets par couleur pour DSATUR). L'ordre dans lequel on colorie les sommets a alors beaucoup d'impact, et la saturation donne une information dynamique très utile : elle indique quels sommets sont devenus les plus contraints par les choix déjà faits, alors que LF utilise un ordre statique fixé au départ. C'est là que DSATUR gagne le plus (jusqu'à 110 couleurs de moins sur R8000_1).
- **Graphes très denses** : presque tous les sommets sont voisins de presque tous les sommets déjà coloriés, donc les saturations sont presque toutes égales au nombre de couleurs déjà utilisées. Le critère de saturation ne départage presque plus les sommets, et le choix se fait surtout sur le degré, comme pour LF. Les classes de couleurs sont aussi très petites (pour R8000_9, en moyenne $8000/4842 \approx 1.65$ sommet par couleur), ce qui laisse très peu de marge à l'heuristique. Les deux méthodes donnent donc des résultats quasiment identiques, et les petits écarts (dans un sens ou dans l'autre) dépendent surtout des égalités. Ici, ces écarts sont tous légèrement en faveur de LF.

**La taille intervient surtout pour les graphes peu denses.** À densité 0.1, le gain augmente avec $n$ (9.1 %, 10.3 %, 18.8 %, 24.9 %, 24.5 %) : plus le graphe est grand, plus l'ordre de coloration a d'influence et plus DSATUR prend l'avantage. À densité 0.5, on ne voit pas de tendance claire (entre 2.7 % et 8.3 %), et à densité 0.9 l'écart reste toujours inférieur à 1.1 %.

**Le degré maximal $\Delta$ n'est pas un facteur indépendant.** Dans ces instances, $\Delta$ augmente avec $n$ et $D$, il ne donne donc pas plus d'information que ces deux paramètres. Les deux heuristiques sont d'ailleurs loin de la borne $\Delta + 1$ (par exemple R8000_1 : $\Delta + 1 = 1024$, LF 449, DSATUR 339). Ce qui compte davantage pour LF, c'est la **variabilité des degrés** : LF trie selon le degré, donc si tous les sommets ont presque le même degré, son ordre est pratiquement arbitraire. Le coefficient de variation des degrés (écart-type / moyenne) l'illustre :

- graphes R : coefficient de variation de 0.10 à 0.28, le degré donne une vraie information ;
- graphes Queen : environ 0.08 ;
- graphes Flat : environ 0.02 (degrés compris entre 455 et 532), le tri par degré n'apporte presque rien.

**Les graphes structurés profitent bien de DSATUR.**

- *EX_SERIE1_4_a* : le graphe contient le triangle $\{0, 1, 2\}$, donc $\chi \geq 3$. DSATUR trouve 3 couleurs, ce qui est **optimal**, alors que LF en utilise 4.
- *Queen* : chaque ligne de l'échiquier $k \times k$ forme une clique de taille $k$, donc $\chi \geq k$. DSATUR gagne entre 7.7 % et 17.6 % sur LF, et reste plus proche de cette borne (12 contre une borne de 8 pour Queen08_08, 23 contre 16 pour Queen16_16).
- *Flat* : ces graphes sont construits avec une coloration cachée en 50, 60 et 76 couleurs (le nombre dans le nom de l'instance), justement pour piéger les heuristiques gloutonnes : les degrés sont rendus presque uniformes. Les deux heuristiques échouent largement (114-123 couleurs, soit plus du double de l'optimum pour Flat1000_50) et DSATUR ne gagne que 5.8 à 7.3 %.

**En résumé**, DSATUR est en général meilleur que LF, d'autant plus que le graphe est grand, peu dense ou structuré. Sur les graphes très denses, son avantage disparaît et LF peut même être légèrement meilleur.

### Question 2 : Temps d'exécution

#### 2a) Les temps observés sont-ils cohérents avec les complexités théoriques attendues ($O(n+m)$ pour LF, $O(n^2)$ pour DSATUR) ?

**Réponse : oui.** Le temps de LF suit le nombre d'arêtes et celui de DSATUR suit $n^2$, aux effets de cache et de la JVM près.

**Remarque préliminaire.** Pour une densité $D$ fixée, $m = D \cdot n(n-1)/2 = \Theta(n^2)$. Pour toutes les familles d'instances fournies, $O(n + m)$ et $O(n^2)$ sont donc du **même ordre** quand $n$ augmente. Doubler $n$ doit donc multiplier le temps des deux heuristiques par environ 4. Pour distinguer les deux complexités, il faut aussi regarder ce qui se passe quand on fait varier $m$ à $n$ fixé.

Pour vérifier les complexités, on divise le temps mesuré par le terme dominant attendu : $t_{LF}/(n+m)$ et $t_{DSATUR}/n^2$, en nanosecondes. Si la complexité est respectée, ces valeurs doivent rester à peu près constantes.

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

**LF : cohérent avec $O(n+m)$.** Le temps par élément reste borné, entre 1.4 et 5.5 ns, sur des instances dont la taille $n + m$ varie d'un facteur 2000 (de $1.3 \cdot 10^4$ à $2.9 \cdot 10^7$). Quand on passe de $n = 4000$ à $n = 8000$, $m$ est multiplié par 4.00 et le temps de LF par 4.32 (D = 0.1), 3.97 (D = 0.5) et 4.08 (D = 0.9) : la croissance suit bien celle de $m$. La valeur de la constante varie quand même :

- elle est plus faible pour les petits graphes (environ 1.5 ns jusqu'à $n = 500$), car toutes leurs données tiennent dans le cache du processeur ;
- elle est plus faible pour les graphes denses (environ 2.6 ns contre 5.5 ns à D = 0.1), car les listes d'adjacence longues sont parcourues de façon séquentielle et le coût fixe par sommet est réparti sur plus d'arêtes.

Ces effets matériels changent la constante cachée dans le $O$, mais pas l'ordre de croissance.

**DSATUR : cohérent avec $O(n^2)$.** Pour une densité donnée, $t/n^2$ est presque constant : environ 1.1-1.2 ns à D = 0.1 et environ 2.3 ns à D = 0.5 et D = 0.9 pour $n \geq 1000$. Doubler $n$ multiplie le temps par 4 à 4.4, sauf pour R8000_9 (×5.2). Ce surcoût s'explique par la matrice `forbiddenColors` de $8000^2$ booléens (64 Mo), qui ne tient plus dans le cache, et par son allocation et sa mise à zéro, refaites à chaque appel. À $n$ fixé, le temps de DSATUR dépend beaucoup moins de $m$ que celui de LF. De D = 0.1 à D = 0.9, $m$ est multiplié par 9 :

- n = 8000 : LF ×4.3, DSATUR ×2.6 ;
- n = 4000 : LF ×4.5, DSATUR ×2.0.

C'est attendu : DSATUR a une partie en $n^2$ qui ne dépend pas des arêtes (sélection linéaire du sommet à chaque itération, allocation de la matrice), à laquelle s'ajoutent un terme en $O(m)$ (mise à jour des voisins) et le coût de la recherche de la plus petite couleur libre, qui grandit avec le nombre de couleurs utilisées.

**Le rapport $t_{DSATUR}/t_{LF}$** reflète directement les complexités : environ 4.3 à 4.8 à D = 0.1 et environ 2 à 2.6 à D = 0.5 et D = 0.9 (pour $n \geq 2000$). On peut l'expliquer simplement : si $t_{DSATUR} \approx a n^2 + b m$ et $t_{LF} \approx c\,m$, alors $t_{DSATUR}/t_{LF} \approx \frac{2a}{cD} + \frac{b}{c}$. Plus le graphe est creux, plus le terme en $n^2$ de DSATUR pèse par rapport au travail utile de LF. Pour un graphe vraiment creux ($m = O(n)$, par exemple un réseau routier ou un graphe planaire), ce rapport augmenterait linéairement avec $n$. Dans les instances fournies, la densité est fixe dans chaque famille, donc on observe seulement un facteur constant de 2 à 5.

**Limites des mesures.** Deux valeurs sont anormalement élevées : LF sur R1000_1 (10.7 ns par élément) et sur Flat1000_50 (1506 µs contre environ 1010 µs pour Flat1000_60 et Flat1000_76, qui sont presque identiques). Dans l'ordre lexicographique de traitement des fichiers, ces deux instances sont les premières grandes instances après des petites (EX_SERIE1_4_a et Queen16_16). Ces écarts viennent très probablement de la JVM (recompilation JIT, ramasse-miettes lors de grosses allocations) plutôt que de l'algorithme : 5 exécutions d'échauffement ne suffisent pas toujours à stabiliser les mesures. Les tendances générales restent claires malgré ces deux valeurs.

#### 2b) Le gain de DSATUR en nombre de couleurs justifie-t-il son surcoût en temps ?

**Réponse : oui pour les graphes peu ou moyennement denses et les graphes structurés, non pour les graphes très denses.** La mémoire en $O(n^2)$ limite aussi l'usage de DSATUR sur les très grands graphes.

- *En temps absolu*, le surcoût reste faible pour toutes les instances : au maximum environ 0.2 s pour DSATUR contre 0.076 s pour LF (R8000_9). C'est bien moins que le temps nécessaire pour lire un fichier de 28.8 millions d'arêtes.
- *Sur les graphes peu denses et les graphes structurés*, le gain en vaut clairement la peine : sur R8000_1, environ 59 ms de plus permettent d'économiser 110 couleurs (-24.5 %), et sur les graphes Queen on obtient 8 à 18 % de couleurs en moins pour quelques dizaines de microsecondes.
- *Sur les graphes très denses*, le surcoût n'est pas justifié : DSATUR prend 2 à 2.6 fois plus de temps pour un résultat équivalent ou légèrement moins bon (R8000_9 : 124 ms de plus pour 35 couleurs de plus).
- *En mémoire*, la matrice $n \times n$ de DSATUR est la vraie limite : 64 Mo pour $n = 8000$, mais environ 10 Go pour $n = 10^5$, et cela quel que soit le nombre d'arêtes. LF n'a besoin que de $O(n + \Delta)$ mémoire en plus du graphe.

#### 2c) Pouvez-vous identifier des contextes où vous recommanderiez l'une ou l'autre heuristique ?

**Réponse : oui.** Le choix dépend du coût d'une couleur, de la taille et de la densité du graphe :

- **DSATUR** quand le nombre de couleurs a un coût réel (créneaux d'examens, fréquences radio, allocation de registres, salles) et que $n$ reste modéré (jusqu'à environ $10^4$ sommets avec notre implémentation en $O(n^2)$), en particulier pour les graphes peu ou moyennement denses et les graphes structurés. C'est là que son gain est le plus grand. DSATUR est aussi exact sur certaines classes de graphes (par exemple les graphes bipartis), ce que LF ne garantit pas.
- **LF** pour les très grands graphes creux, où la mémoire et le temps en $O(n^2)$ de DSATUR deviennent impossibles à tenir alors que LF reste linéaire. LF est aussi préférable pour les graphes très denses, où DSATUR n'apporte rien, et quand la coloration doit être recalculée très souvent ou très vite (par exemple comme sous-routine d'une métaheuristique, ou pour obtenir rapidement une borne supérieure de $\chi$).
- **Compromis** : sur des instances de taille moyenne, comme les deux méthodes sont rapides, on peut exécuter les deux et garder la meilleure coloration. On évite ainsi les rares cas où LF est meilleur (graphes denses). Pour des graphes creux de grande taille, une version de DSATUR avec une file de priorité, en $O((n+m)\log n)$ et sans matrice $n \times n$, permettrait de garder la qualité de DSATUR sans son coût quadratique.

## Conclusion

DSATUR donne presque toujours de meilleures colorations que LF (19 instances sur 23, 9 % de couleurs en moins en moyenne et jusqu'à 25 %). Son avantage est d'autant plus grand que le graphe est grand, peu dense ou structuré, et il disparaît sur les graphes très denses, où LF est même légèrement meilleur. Les temps mesurés sont cohérents avec les complexités théoriques $O(n+m)$ et $O(n^2)$. Pour les instances fournies, le surcoût de DSATUR reste un facteur constant de 2 à 5, car $m$ y est proportionnel à $n^2$. DSATUR est donc le bon choix quand la qualité de la solution compte et que la taille reste raisonnable, et LF quand la taille du graphe ou les contraintes de temps et de mémoire l'emportent.
