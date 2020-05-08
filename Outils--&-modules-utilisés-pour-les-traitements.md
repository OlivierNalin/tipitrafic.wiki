Les fichiers peuvent être ouverts "à la main" et lu directement, mais cela ne peut servir qu'à en comprendre la structure. le mode nominal d'utilisation du site est la lecture par un programme. Nous présentons les bibliothèques (modules) pour Python3.
Un grande partie des choix qui ont été retenus sont repris du repository suivant : github.com/thlc/tflow

Pour faire des requêtes HTTP, le module requests est classique.  
De même, on ne présente pas le module re pour traiter les "expressions régulières".  
Pour sélectionner certaines lignes dans les pages de répertoires, on utilise une fonction de BeautifulSoup.  
Pour aller chercher les données dans les fichiers XML, on a utilisé le module xml.dom.minidom  

On a eu recours aux outils Google Cloud qui sont gratuit pour les (relativement faibles) volumes de traitement dont on a besoin.  
Les programmes tournent sur une instance "compute engine" ubuntu de Google Cloud.  
Les données sont stockées dans des tables BigQuery dont l'API est bien documenté par Google. Google préconise de passer par Google Storage.  
La plus grosse difficulté pour utiliser ces outils est de comprendre les mécanismes d'authentification mais cela n'est pas spécifique au sujet des données TIPI.  

