# Algorithmes diviser et conquérir

## Règles
On divise un problème en sous problèmes de même type (on divise un carré en carré pas en triangle), et ces sous problème ne doivent pas se chevaucher. C'est une solution récursive qui combine les différents résultats.

### Recherche linéaire sur un tableau non trié
<pre>
<strong>entrée: </strong> un tableau A avec n éléments, une clé K
<strong>sortie: </strong> un indice i lorsque A[i] = K, si i n'existe pas "Non trouvé". L'indice tient compte du fait qu'il peut y avoir des doublons.
</pre>
### Accélération avec une recherche binaire

