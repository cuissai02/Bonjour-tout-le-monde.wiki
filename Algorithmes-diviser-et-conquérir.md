# Algorithmes diviser et conquérir

## Règles
On divise un problème en sous problèmes de même type (on divise un carré en carré pas en triangle), et ces sous problèmes ne doivent pas se chevaucher. C'est une solution récursive qui combine les différents résultats.
## Sommaire
[Recherche linéaire](#Recherche linéaire)  
[Recherche binaire](#Recherche binaire)  
[Multiplication polynomiale](#Multiplication polynomiale)  

### <a id="Recherche linéaire"></a> Recherche linéaire sur un tableau non trié 

<strong>entrée: </strong> un tableau A avec n éléments, une clé K.  
<strong>sortie: </strong> un indice i lorsque A[i] = K, si i n'existe pas "Non_trouvé". 
L'indice tient compte du fait qu'il peut y avoir des doublons.

<pre>
<strong>RechercheLineaire(A, bas, haut, K)</strong>
si haut &lt; bas:
    retourner Non_trouvé
si A[bas] = K:
    retourner bas
retourner RechercheLineaire(A, bas + 1, haut, K)
</pre>

Une relation de récurrence est une équation qui définie une séquence de valeurs de manière récursive. Comme dans la suite de Fibonacci.
Cette algorithme est d'ordre O(n).
A chaque récurrence on a un travail en temps constant C, et comme la récurrence a lieu au plus n fois, ceci nous donne O(C*n)=O(n)

<pre>
<strong>Version Itérative</strong>
<strong>RechercheLineaire(A, bas, haut, K)</strong>
pour i allant de bas à haut:
    si A[i] = K:
        retourner i
retourner Non_trouvé
</pre>

### <a id="Recherche binaire"></a>Accélération avec une recherche binaire

<strong>entrée: </strong> un tableau A trié [bas,...,haut]. Un tableau monotone croissant, comme un dictionnaire.(&forall; bas &le; i &lt;  haut : A[i] &le; A[i+1]).  
une clé K.  
<strong>sortie: </strong> un indice i (bas &le; i &le; haut) quand A[i] = K. <i>il peut y avoir des doublons</i>  
Sinon le plus grand indice i quand A[i] &lt; K. <i>Définir un indice d'insertion possible. Donne haut pour tout ce qui est supérieur au haut</i>  
Sinon (K &lt; A[bas]) le résultat est bas - 1. <i>Si la cle est inférieur au bas du tableau.</i>  
  
<pre>
<strong>RechercheBinaire(A, bas, haut, K)</strong>
si haut &lt; bas: <i> tableau vide ou on a pas trouver K</i>
    retourner bas - 1
median &larr; &lfloor;bas + (haut - bas)/2&rfloor; <i> partie entière basse</i>
si K = A[median]:
    retourner median
sinon si K &lt A[median]:
    retourner RechercheBinaire(A, bas, median - 1, K)
sinon:
    retourner RechercheBinaire(A, median + 1, haut, K)
</pre>
Nous avons divisé le problème en éléments de même type qui ne se chevauchent  pas et traité les sous problèmes de façon récursive, et combiné les résultats des sous problèmes.
<p>Cette algorithme est d'ordre O(log&#x2082n) = O(log n).</p>
Comme on divise par deux à chaque récurrence, on travail en temps n/2 du temps constant pour le calcul du median et la vérification de la clé.

<pre>
<strong>Version Itérative</strong>
<strong>RechercheBinaire(A, bas, haut, K)</strong>
tant que bas &le; haut:
    median &larr; &lfloor;bas + (haut - bas)/2&rfloor;
    si K = A[median]:
        retourner median
    sinon si K &lt A[median]:
        haut = median - 1
    sinon:
        bas = median + 1
retourner bas - 1 <i>on a pas trouvé K dans le tableau</i>
</pre>

## <a id="Multiplication polynomiale"></a> Multiplication polynomiale

On prend deux polynômes et on les multiplie ensembles
Example  
A(x) = 3x<sup>2</sup> + 2x + 5  
B(x) = 5x<sup>2</sup> + x + 2  
A(x)B(x) = 15x<sup>4</sup> + 13x<sup>3</sup> + 33x<sup>2</sup> + 9x + 10  

<strong>entrée:</strong> 2 polynomes de degrés n-1  
a<sub>n−1</sub>x<sup>n−1</sup> + a<sub>n−2</sub>x<sup>n−2</sup> + · · · + a<sub>1</sub>x + a<sub>0</sub>  
b<sub>n−1</sub>x<sup>n−1</sup> + b<sub>n−2</sub>x<sup>n−2</sup>n−2 + · · · + b<sub>1</sub>x + b<sub>0</sub>  
<strong>sortie:</strong> Le produit polynomial:  
c<sub>2n−2</sub>x<sup>2n−2</sup> + c<sub>2n−3</sub>x<sup>2n−3</sup> + · · · + c<sub>1</sub>x + c<sub>0</sub>  
avec:  
c<sub>2n−2</sub> = a<sub>n−1</sub> b<sub>n−1</sub>  
c<sub>2n−3</sub> = (a<sub>n−1</sub> b<sub>n−2</sub>) + (a<sub>n−2</sub> b<sub>n−1</sub>)  
...  
c<sub>2</sub> = a<sub>2</sub>b<sub>0</sub> + a<sub>1</sub>b<sub>1</sub> + a<sub>0</sub>b<sub>2</sub>  
c<sub>1</sub> = a<sub>1</sub>b<sub>0</sub> + a<sub>0</sub>b<sub>1</sub>  
c<sub>0</sub> = a<sub>0</sub>b<sub>0</sub>  

Example
n = 3, A = (3, 2, 5), B = (5, 1, 2)  
A(x) = 3x<sup>2</sup> + 2x + 5  
B(x) = 5x<sup>2</sup> + x + 2  
A(x)B(x) = 15x<sup>4</sup> + 13x<sup>3</sup> + 33x<sup>2</sup> + 9x + 10  
Output: C = (15, 13, 33, 9, 10)  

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

<p>Cette algorithme est d'ordre O(n<sup>2</sup>).</p>
Comme on multiplie toutes les paires deux à deux.
