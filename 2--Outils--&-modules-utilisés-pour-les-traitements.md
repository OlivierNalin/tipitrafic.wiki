Les fichiers du site `diffusion-numerique.info-routiere.gouv.fr` peuvent être ouverts "à la main" et lu directement, mais cela ne peut servir qu'à en comprendre la structure. Le mode nominal d'utilisation du site est la lecture par un programme. Nous présentons les bibliothèques utilisées (modules) pour Python3.
Une grande partie des choix qui ont été retenus sont repris du repository suivant : github.com/thlc/tflow

Pour faire des requêtes HTTP, le module requests est classique.  
De même, on ne présente pas le module re pour traiter les "expressions régulières".  
Pour sélectionner certaines lignes dans les pages de répertoires, on utilise une fonction de BeautifulSoup.  
Pour aller chercher les données dans les fichiers XML, on a utilisé le module xml.dom.minidom  
Le projet thlc/tflow utilise strict_rfc3339 pour lire le format de date utilisé pour Marseille mais le format n'est pas le même à Lyon, Rennes ou Toulouse. Nous avons alors modifié le code avec les modules plus classiques: time, datetime.  
### Google Cloud Platform
On a eu recours aux outils de Google Cloud qui sont gratuits pour les (relativement faibles) volumes de traitement dont on a besoin.  
Les programmes tournent sur une instance "compute engine" ubuntu de Google Cloud.  
Les données sont stockées dans des tables BigQuery dont l'API est bien documentée par Google. Google préconise de passer par Google Storage pour l'importation des données.  
La plus grosse difficulté, pour utiliser les outils de Google Cloud, est de comprendre les mécanismes d'authentification, mais cela n'est pas spécifique au sujet des données TIPI et la documentation de Google a réponse à tout, il suffit de lire avec attention...  

