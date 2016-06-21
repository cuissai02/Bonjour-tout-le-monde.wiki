# algorithmes gloutons

### problème du plein d'essence
Optimiser le nombre de plein d'essence sur un trajet

### problème de regroupement
Regrouper par tranche un nombre d'objet pour optimiser le regroupement

### problème du sac à dos
Maximiser la valeur des objets dans le sacs à dos avec une restriction sur le poids total
Exemple:

|  | objet1 | objet2 | objet3 |
|-------|:------:|:------:|:------:|
| v le prix | 20 | 18 | 14 |
| w le poids | 4 | 3 | 2 |
| prix/poids |5 |6 |7 |

> Lemme: Intuitivement, la solution optimale utilisera le plus possible l'objet avec un poids unitaire le plus élevé, et il existe toujours une solution à notre problème qui utilise le plus possible cet objet.

> <p> Algorithme: tant que notre sac à dos n'est pas plein choisir l'objet i avec v&#x2071;/w&#x2071; maximum puis prendre tout l'objet si il rentre dans le sac sans restriction de poids, sinon prendre la fraction respectant la restriction, puis retourner le montant de la valeur totale en fonction des fractions d'objet utilisée.</p>

<pre>
<strong>entrée: </strong> les poids w&#x2081;,...,w&#x2099; et valeurs v&#x2081;,...,v&#x2099; de n objets et la capacité W du sac à dos.
<strong>sortie: </strong> la valeur totale maximum de fraction d'objet qui entre dans le sac à dos de capacité W.
</pre>

<pre>
<strong>SacADos(W,w&#x2081;,v&#x2081;...,w&#x2099;,v&#x2099;)</strong>
A &#x2190; [0,0,....,0], V &larr; 0
répéter n fois:
	si W = 0 :
		retourner (V,A)
	sélectionner i avec w&#x2071; > 0 et maximum v&#x2071;/w&#x2071;
	a &larr; minimum(w&#x2071;,W)
	V &larr; V + a * v&#x2071;/w&#x2071;
	w&#x2071; &larr; w&#x2071; - a, A[i] &larr; A[i] + a, W &larr; W - a
retourner (V,A)
</pre>

<p>Cette algorithme est O(n<sup>2</sup>), on est en temps linéaire n fois pour la sélection du meilleur objet, et nous effectuons cette boucle n fois au maximum</p>
<p>On l'améliore en triant de façon décroissante v&#x2071;/w&#x2071;, à chaque itération le meilleur objet sera toujours à gauche en premier. On vérifie donc que le sac a encore une capacité suffisante, la sélection de l'objet se fait en temps constant, ce qui nous donne un algorithme travaillant en O(n) et l'ensemble avec le trie travaille en O(n log n)</p>

<pre>
<strong>Assumons que v&#x2081;/w&#x2081; &#x2265; w&#x2082;/v&#x2082; &#x2265; .... &#x2265; w&#x2099;/v&#x2099;
<strong>SacADos(W,w&#x2081;,v&#x2081;...,w&#x2099;,v&#x2099;)</strong>
A &#x2190; [0,0,....,0], V &larr; 0
pour i allant de 1 à n:
	si W = 0 :
		retourner (V,A)
	sélectionner i avec w&#x2071; > 0 et maximum v&#x2071;/w&#x2071;
	a &larr; minimum(w&#x2071;,W)
	V &larr; V + a * v&#x2071;/w&#x2071;
	w&#x2071; &larr; w&#x2071; - a, A[i] &larr; A[i] + a, W &larr; W - a
retourner (V,A)
</pre>