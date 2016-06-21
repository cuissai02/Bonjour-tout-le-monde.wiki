# Algorithmes diviser et conquérir

## Règles
On divise un problème en sous problèmes de même type (on divise un carré en carré pas en triangle), et ces sous problème ne doivent pas se chevaucher. C'est une solution récursive qui combine les différents résultats.

### Recherche linéaire sur un tableau non trié

<pre>
<strong>entrée: </strong> un tableau A avec n éléments, une clé K.
<strong>sortie: </strong> un indice i lorsque A[i] = K, si i n'existe pas "Non_trouvé". 
L'indice tient compte du fait qu'il peut y avoir des doublons.
</pre>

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

<pre>
<strong>entrée: </strong> un tableau A trié [bas,...,haut]. Un tableau monotone croissant.
(&forall; bas &le; i &lt; haut: A[i] &le; A[i+1]).
une clé K.
<strong>sortie: </strong> un indice i (bas &le; i &le; haut) quand A[i] = K. <i>il peut y avoir des doublons</i>
Sinon le plus grand indice i quand A[i] &lt; K. <i>Permet de définir un indice d'insertion possible. 
Donne haut pour tout ce qui est supérieur au haut</i>
Sinon (K &lt; A[bas]) le résultat est bas - 1. <i>Si la cle est inférieur au bas du tableau.</i>
</pre>

<pre>
<strong>RechercheBinaire(A, bas, haut, K)</strong>
si haut &lt; bas:
    retourner bas - 1
mid &larr; &lfloor;bas + (haut - bas)/2&rfloor; <i> partie entière basse</i>
retourner Non_trouvé
</pre>