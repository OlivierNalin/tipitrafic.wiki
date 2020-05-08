On prendra l'exemple du traitement des données de la DIR CE
Le programme tipiLy2bq.py fait des requêtes sur le site diffusion-numerique.info-routiere.gouv.fr, pour cela il lit le nom de l'utilisateur et le mot de passe dans un fichier :tipCredentialstpC.  
Le programme est lancé automatiquement toutes les 15 minutes mais il pourrait aussi bien être lancé une fois par jour. 
Il est possible que les mêmes données soient lues et importées 2 fois, mais le programme inscrit dans un fichier last_tsl le timestamp de la dernière interrogation et ne réinterroge pas les dates antérieurs par la suite.
Dans BigQuery, un dataset dédié appelé tipiLyon.  
Les données sont importées dans la table impLyon.
Une fois par jour, à 0h05, les données distincts de impLyon sont insérées dans la table tbTp20.  C'est dans cette table que sont durablement stockées les données détaillées. impLyon est ensuite purgée.
Une table de données agrégées tbTrfJ à la journée est recalculée à chaque mise à jour de tvTp20.
C'est à partir de cette table que des visualisation sont réalisées dans Datastudio.
