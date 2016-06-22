# Algorithmes diviser et conquérir

## Règles
On divise un problème en sous problèmes de même type (on divise un carré en carré pas en triangle), et ces sous problèmes ne doivent pas se chevaucher. C'est une solution récursive qui combine les différents résultats.

## Sommaire
[Recherche linéaire](https://github.com/cuissai02/Bonjour-tout-le-monde/wiki/Algorithmes-diviser-et-conqu%C3%A9rir/_edit#recherche-lin%C3%A9aire-sur-un-tableau-non-tri%C3%A9)  
[Recherche binaire](https://github.com/cuissai02/Bonjour-tout-le-monde/wiki/Algorithmes-diviser-et-conqu%C3%A9rir/_edit#acc%C3%A9l%C3%A9ration-avec-une-recherche-binaire)  
[Multiplication polynomiale](https://github.com/cuissai02/Bonjour-tout-le-monde/wiki/Algorithmes-diviser-et-conqu%C3%A9rir/_edit#multiplication-polynomiale)  
[L'algorithme Karatsuba](https://github.com/cuissai02/Bonjour-tout-le-monde/wiki/Algorithmes-diviser-et-conqu%C3%A9rir/_edit#acc%C3%A9l%C3%A9ration-de-la-multiplication-avec-lalgorithme-karatsuba)
  
## Recherche dans un tableau
###  Recherche linéaire sur un tableau non trié 
<strong>entrée: </strong> un tableau A avec n éléments, une clé K.  
<strong>sortie: </strong> un indice i lorsque A[i] = K, si i n'existe pas "Non_trouvé". 
On tient compte du fait qu'il peut y avoir des doublons.

<pre>
<strong>RechercheLineaire(A, bas, haut, K)</strong>
si haut &lt bas:
    retourner Non_trouvé
si A[bas] = K:
    retourner bas
retourner RechercheLineaire(A, bas + 1, haut, K)
</pre>
  
La relation de récurrence définie une séquence de valeurs de manière récursive. Comme dans la suite de Fibonacci. Cette algorithme est d'ordre O(n). A chaque récurrence on a un travail en temps constant C, et comme la récurrence a lieu au plus n fois, ceci nous donne O(n).  

<pre>
<strong>Version Itérative</strong>
<strong>RechercheLineaire(A, bas, haut, K)</strong>
pour i allant de bas à haut:
    si A[i] = K:
        retourner i
retourner Non_trouvé
</pre>  

### Accélération avec une recherche binaire

<strong>entrée: </strong> un tableau trié A[bas,...,haut]. <i>Un tableau monotone croissant, comme un dictionnaire.(&forall; bas &le; i &lt;  haut : A[i] &le; A[i+1]).</i>  
une clé K.  
<strong>sortie: </strong> un indice i (bas &le; i &le; haut) quand A[i] = K. <i>il peut y avoir des doublons</i>  
Le plus grand indice i quand A[i] &lt; K. <i>Définir un indice d'insertion possible. Donne haut pour tout ce qui est supérieur au haut</i>  
Sinon pour (K &lt; A[bas]) le résultat est bas - 1. <i>Si la cle est inférieur au bas du tableau.</i>  

<pre>
<strong>RechercheBinaire(A, bas, haut, K)</strong>
si haut &lt; bas: <i> tableau vide ou on a pas trouver K</i>
    retourner bas - 1
median ← &lfloor;bas + (haut - bas)/2&rfloor; <i> partie entière basse</i>
si K = A[median]:
    retourner median
sinon si K &lt A[median]:
    retourner RechercheBinaire(A, bas, median - 1, K)
sinon:
    retourner RechercheBinaire(A, median + 1, haut, K)
</pre>

Nous avons divisé le problème en éléments de même type qui ne se chevauchent  pas et traité les sous problèmes de façon récursive, et combiné les résultats des sous problèmes.
<p>Cette algorithme est d'ordre O(log&#x2082n) = O(log n).</p> Comme on divise par deux à chaque récurrence, on travail en temps n/2 du temps constant pour le calcul du median et la vérification de la clé.

<pre>
<strong>Version Itérative</strong>
<strong>RechercheBinaire(A, bas, haut, K)</strong>
tant que bas &le; haut:
    median ← &lfloor;bas + (haut - bas)/2&rfloor;
    si K = A[median]:
        retourner median
    sinon si K &lt A[median]:
        haut = median - 1
    sinon:
        bas = median + 1
retourner bas - 1 <i>on a pas trouvé K dans le tableau</i>
</pre>  

## Multiplication polynomiale
 
On prend deux polynômes et on les multiplie ensembles  

<strong>entrée:</strong> 2 polynomes de degrés n-1  
a<sub>n−1</sub>x<sup>n−1</sup> + a<sub>n−2</sub>x<sup>n−2</sup> + • • • + a<sub>1</sub>x + a<sub>0</sub>  
b<sub>n−1</sub>x<sup>n−1</sup> + b<sub>n−2</sub>x<sup>n−2</sup>n−2 + • • • + b<sub>1</sub>x + b<sub>0</sub>  
<strong>sortie:</strong> Le produit polynomial:  
c<sub>2n−2</sub>x<sup>2n−2</sup> + c<sub>2n−3</sub>x<sup>2n−3</sup> + • • • + c<sub>1</sub>x + c<sub>0</sub>  
avec:  
c<sub>2n−2</sub> = a<sub>n−1</sub> b<sub>n−1</sub>  
c<sub>2n−3</sub> = (a<sub>n−1</sub> b<sub>n−2</sub>) + (a<sub>n−2</sub> b<sub>n−1</sub>)  
...  
c<sub>2</sub> = a<sub>2</sub>b<sub>0</sub> + a<sub>1</sub>b<sub>1</sub> + a<sub>0</sub>b<sub>2</sub>  
c<sub>1</sub> = a<sub>1</sub>b<sub>0</sub> + a<sub>0</sub>b<sub>1</sub>  
c<sub>0</sub> = a<sub>0</sub>b<sub>0</sub>  

>Exemple
>n = 3, A = (3, 2, 5), B = (5, 1, 2)  
>A(x) = 3x<sup>2</sup> + 2x + 5  
>B(x) = 5x<sup>2</sup> + x + 2  
>A(x)B(x) = 15x<sup>4</sup> + 13x<sup>3</sup> + 33x<sup>2</sup> + 9x + 10  
>Output: C = (15, 13, 33, 9, 10)


### Algorithme naif  
<pre>
<strong>ProduitPolynomial(A, B, n)</strong>
paire ← Tableau[n][n] <i> // tableau des produits deux à deux</i>
pour i de 0 à n−1:
    pour j de 0 à n−1:
        paire[i][j] ← A[i]*B[j]
produit ← Tableau[2n−1] <i> // tableau de résultats 2n-1 taille du tableau </i>
pour i de 0 à 2n−2: <i> // 2n-2 index du tableau </i>
    produit[i] ← 0
pour i de 0 à n−1:
    pour j de 0 à n−1:
        produit[i+j] ← produit[i+j] + paire[i][j]
retourner produit
</pre>

Cette algorithme est d'ordre O(n<sup>2</sup>). Comme on multiplie toutes les paires deux à deux.

Posons A(x) = D<sub>1</sub>(x)x<sup>n/2</sup> + D<sub>0</sub>(x) lorsque   
D<sub>1</sub>(x) = a<sub>n−1</sub>x<sup>n/2−1</sup> + a<sub>n−2</sub>x<sup>n/2−2</sup> + ... + a<sub>n/2</sub>  
D<sub>0</sub>(x) = a<sub>n/2−1</sub>x<sup>n/2−1</sup> + a<sub>n/2−2</sub>x<sup>n/2−2</sup> + ... + a<sub>0</sub>  
Posons B(x) = E<sub>1</sub>(x)x<sup>n/2</sup> + E<sub>0</sub>(x) lorsque  
E<sub>1</sub>(x) = b<sub>n−1</sub>x<sup>n/2−1</sup> + b<sub>n−2</sub>x<sup>n/2−2</sup> + ... + b<sub>n/2</sub>  
E<sub>0</sub>(x) = b<sub>n/2−1</sub>x<sup>n/2−1</sup> + b<sub>n/2−2</sub>x<sup>n/2−2</sup> + ... + b<sub>0</sub>  
AB = (D<sub>1</sub>x<sup>n/2</sup> + D<sub>0</sub>)(E<sub>1</sub>x<sup>n/2</sup> + E<sub>0</sub>) = (D<sub>1</sub>E<sub>1</sub>)x<sup>n</sup> + (D<sub>1</sub>E<sub>0</sub> + D<sub>0</sub>E<sub>1</sub>)x<sup>n/2</sup> + D<sub>0</sub>E<sub>0</sub>  
On peut alors calculer  D<sub>1</sub>E<sub>1</sub>,D<sub>1</sub>E<sub>0</sub>,D<sub>0</sub>E<sub>1</sub>, et D<sub>0</sub>E<sub>0</sub>

>Exemple  
>A(x) = 4x<sup>3</sup> + 3x<sup>2</sup> + 2x + 1   
>D<sub>1</sub>(x) = 4x + 3   
>D0(x) = 2x + 1  
>B(x) = x<sup>3</sup> + 2x<sup>2</sup> + 3x + 4   
>E<sub>1</sub>(x) = x + 2    
>E0(x) = 3x + 4   

>D<sub>1</sub>E<sub>1</sub> = 4x<sup>2</sup> + 11x + 6  
>D<sub>1</sub>E<sub>0</sub> = 12x<sup>2</sup> + 25x + 12  
>D<sub>0</sub>E<sub>1</sub> = 2x<sup>2</sup> + 5x + 2   
>D<sub>0</sub>E<sub>0</sub> = 6x<sup>2</sup> + 11x + 4  
>AB = (4x<sup>2</sup> + 11x + 6)x<sup>4</sup> + (12x<sup>2</sup> + 25x + 12 + 2x<sup>2</sup> + 5x + 2)x<sup>2</sup> + 6x<sup>2</sup> + 11x + 4  
>=4x<sup>6</sup> + 11x<sup>5</sup> + 20x<sup>4</sup> + 30x<sup>3</sup> + 20x<sup>2</sup> + 11x + 4

<pre><strong>MultPoly(A, B, n, a<sub>l</sub> , b<sub>l</sub> )</strong> <i>a<sub>l</sub> et b<sub>l</sub> limites inférieures des sous polynomes coefficient les plus faibles</i>
R = tableau[0..2n−2]
si n = 1:
    R[0] = A[a<sub>l</sub>] * B[b<sub>l</sub>]
    retourner R
R[0..n−2] = MultPoly(A, B, n/2, a<sub>l</sub>, b<sub>l</sub>) <i>début du tableau de résultat</i>
R[n..2n−2] = MultPoly(A, B, n/2, a<sub>l</sub>+n/2, b<sub>l</sub>+n/2) <i>fin du tableau de résultat</i>
D<sub>0</sub>E<sub>1</sub> = MultPoly(A, B, n/2, a<sub>l</sub>, b<sub>l</sub>+n/2)
D<sub>1</sub>E<sub>0</sub> = MultPoly(A, B, n2, a<sub>l</sub>+n/2, b<sub>l</sub>)
R[n/2...n+n/2−2] += D<sub>1</sub>E<sub>0</sub> + D<sub>0</sub>E<sub>1</sub> <i>milieu du tableau de résultat</i>
return R
</pre>

Cette algorithme est d'ordre O(n<sup>2</sup>). Même après avoir effectué une division du problème.

### Accélération de la multiplication avec l'algorithme Karatsuba

L'Approche de Karatsuba  
A(x) =a<sub>1</sub>x + a<sub>0</sub>  
B(x) =b<sub>1</sub>x + b<sub>0</sub>  
C(x) =a<sub>1</sub>b<sub>1</sub>x2 + (a<sub>1</sub>b<sub>0</sub> + a<sub>0</sub>b<sub>1</sub>)x + a<sub>0</sub>b<sub>0</sub>  
4 multiplications nécessaires  
Réécrit comme suit:  
C(x) =a<sub>1</sub>b<sub>1</sub>x<sup>2</sup>+((a<sub>1</sub> + a<sub>0</sub>)(b<sub>1</sub> + b<sub>0</sub>) − a<sub>1</sub>b<sub>1</sub> − a<sub>0</sub>b<sub>0</sub>)x + a<sub>0</sub>b<sub>0</sub>  
3 multiplications nécessaires

>Karatsuba  
>Example
>A(x) = 4x<sup>3</sup> + 3x<sup>2</sup> + 2x + 1  
>B(x) = x<sup>3</sup> + 2x<sup>2</sup> + 3x + 4  
>D<sub>1</sub>(x) = 4x + 3           D<sub>0</sub>(x) = 2x + 1  
>E<sub>1</sub>(x) = x + 2            E<sub>0</sub>(x) = 3x + 4  
>D<sub>1</sub>E<sub>1</sub> = 4x<sup>2</sup> + 11x + 6         D<sub>0</sub>E<sub>0</sub> = 6x<sup>2</sup> + 11x + 4  
>(D<sub>1</sub> + D<sub>0</sub>)(E<sub>1</sub> + E<sub>0</sub>) = (6x + 4)(4x + 6) = 24x<sup>2</sup> + 52x + 24  
>AB = (4x<sup>2</sup> + 11x + 6)x4 + (24x<sup>2</sup> + 52x + 24 − (4x<sup>2</sup> + 11x + 6)− (6x<sup>2</sup> + 11x + 4))x<sup>2</sup> +6x<sup>2</sup> + 11x + 4  
>=4x<sup>6</sup> + 11x<sup>5</sup> + 20x<sup>4</sup> + 30x<sup>3</sup> + 20x<sup>2</sup> + 11x + 4 

Cette algorithme est d'ordre plus rapide O(n<sup>log<sub>2</sub>3</sup>) = O(n<sup>log 1.58</sup>). On est passé de 4 multiplications à trois. 