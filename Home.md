# Sommaire  
## Les Algorithmes  
* la boîte à outils  
    * tester ses algorithmes  
    * [Algorithmes gloutons](https://github.com/cuissai02/Bonjour-tout-le-monde/wiki/Algorithmes-gloutons)  
    * [Algorithmes diviser et conquérir](https://github.com/cuissai02/Bonjour-tout-le-monde/wiki/Algorithmes-diviser-et-conqu%C3%A9rir)

# Spark Hadoop

Spark ne comprend pas son propre système d'organisation des fichiers de manière distribuée (le système de fichiers) de sorte qu'il exige une condition par un tiers. Pour cette raison , de nombreux projets Big Data impliquent l' installation de Spark sur le dessus de Hadoop, où des applications avancées d'analyse de Spark peuvent utiliser des données stockées en utilisant le système Hadoop Distributed File (HDFS)

Spark gère la plupart de ses opérations "en mémoire" - les copiant depuis le stockage physique distribué dans la mémoire RAM loin logique plus rapide. Cela réduit la quantité de temps écriture et la lecture vers et depuis lents, disques durs mécaniques maladroit qui doit être fait dans le cadre du système de MapReduce Hadoop de. MapReduce écrit toutes les données vers le support de stockage physique après chaque opération. Cela a été initialement fait pour assurer un rétablissement complet pourrait être faite dans le cas où quelque chose va mal - que les données détenues par voie électronique dans la RAM est plus volatile que celle stockée magnétiquement sur ​​des disques. 

Cependant Spark données dispose sur ce qu'on appelle les datasets résilients distribués, qui peuvent être récupérés après une panne. La fonctionnalité de Spark pour le traitement des tâches avancées de traitement de données telles que le temps réel le traitement des flux et l' apprentissage de la machine est en avance sur ce qui est possible avec Hadoop seul