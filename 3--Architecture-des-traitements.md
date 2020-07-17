On prendra l'exemple du traitement des données de la DIRMed (TraficMarius).
    
Le programme `mariusTipiScrape.py` fait des requêtes sur le site diffusion-numerique.info-routiere.gouv.fr qui est un "serveur HTTP". Pour cela, il utilise le nom d'utilisateur et le mot de passe fournis par la DIT (diffusion-numerique.info-routiere).
Pour limiter les doublons, le programme commence par lire, dans la base BigQuery, la date des dernières données enregistrées.
Ensuite, il enregistre les données à partir de cette date.
Des fonctions lancent des boucles emboîtées pour lire les données du serveur et extraire les noms des stations, les dates et les débits qui sont enregistrés dans un fichier texte.
Le fichier texte est importé dans Google Storage puis intégré dans la table marsImp de la base BigQuery.
A la fin de chaque journée, les données dédoublonnées sont transférées dans la table : tbUn.
Une table des trafics journaliers par station est créée : tbTrfJ.

Le programme`mariusTipiScrape.py` est lancé automatiquement, toutes les heures, il pourrait aussi bien être lancé une fois par jour mais cela permet de ne pas perdre de donnée en cas d'indisponibilité momentanée des serveurs. 

C'est à partir de cette table que des visualisations sont réalisées dans DataStudio.
