On prendra l'exemple du traitement des données de la DIR CE à Lyon.    
Le programme `tipiLy2bq.py` fait des requêtes sur le site diffusion-numerique.info-routiere.gouv.fr. Pour cela, il lit le nom d'utilisateur et le mot de passe, dans le fichier : `tipCredentialstpC`.  
Le programme`tipiLy2bq.py` est lancé automatiquement, 4 fois par jour, il pourrait aussi bien être lancé une fois par jour mais cela permet de ne pas perdre de donnée en cas d'indisponibilité momentanée des serveurs. 
Il est possible que les mêmes données soient lues et importées 2 fois, mais le programme inscrit, dans le fichier `last_tsl`, le timestamp de la dernière interrogation et ne réinterroge pas les dates antérieurs par la suite.  
Dans BigQuery, un dataset dédié appelé tipiLyon.  
Les données sont importées dans la table impLyon.  
Une fois par jour, à 0h05, les _données distinctes_ de impLyon sont insérées dans la table tbTp20.  C'est dans cette table que sont durablement stockées les données détaillées. impLyon est ensuite purgée.
Une table de données agrégées à la journée, tbTrfJ , est recalculée après chaque mise à jour de tvTp20.
C'est à partir de cette table que des visualisations sont réalisées dans DataStudio.
