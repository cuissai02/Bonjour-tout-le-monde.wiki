# Algorithmes diviser et conquérir

## Règles
On divise un problème en sous problèmes de même type (on divise un carré en carré pas en triangle), et ces sous problèmes ne doivent pas se chevaucher. C'est une solution récursive qui combine les différents résultats.

## Introduction
### Recherche linéaire sur un tableau non trié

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

### Accélération avec une recherche binaire

<strong>entrée: </strong> un tableau A trié [bas,...,haut]. Un tableau monotone croissant, comme un dictionnaire.(&forall; bas &le; i &lt;  haut : A[i] &le; A[i+1]).  
une clé K.  
<strong>sortie: </strong> un indice i (bas &le; i &le; haut) quand A[i] = K. <i>il peut y avoir des doublons</i>  
Sinon le plus grand indice i quand A[i] &lt; K. <i>Permet de définir un indice d'insertion possible. Donne haut pour tout ce qui est supérieur au haut</i>  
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

## Multiplication polynomiale

On prend deux polynômes et on les multiplie ensembles
Example  
A(x) = 3x<SUP>2</SUP> + 2x + 5  
B(x) = 5x<SUP>2</SUP> + x + 2  
A(x)B(x) = 15x<SUP>4</SUP> + 13x<SUP>3</SUP> + 33x<SUP>2</SUP> + 9x + 10  

<strong>entrée:</strong> 2 polynomes de degrés n-1  
a<sub>n−1</sub>x<sup>n−1</sup> + a<sub>n−2</sub>x<sup>n−2</sup> + · · · + a<sub>1</sub>x + a<sub>0</sub>  
b<sub>n−1</sub>x<sup>n−1</sup> + bn−2xn−2 + · · · + b<sub>1</sub>x + b<sub>0</sub>  
Output: The product polynomial:  
c2n−2x2n−2 + c2n−3x2n−3 + · · · + c<sub>1</sub>x + c0  
where:  
c2n−2 = an−1bn−1  
c2n−3 = an−1bn−2 + an−2bn−1  
...  
c2 = a2b<sub>0</sub> + a<sub>1</sub>b<sub>1</sub> + a<sub>0</sub>b2  
c<sub>1</sub> = a<sub>1</sub>b<sub>0</sub> + a0b<sub>1</sub>  
c0 = a<sub>0</sub>b<sub>0</sub>  
  