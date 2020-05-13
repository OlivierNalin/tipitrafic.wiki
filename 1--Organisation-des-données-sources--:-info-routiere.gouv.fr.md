Les données sont organisées sous la forme d'un répertoire par agglomération  
Bordeaux : `https://diffusion-numerique.info-routiere.gouv.fr/tipitrafic/ALIENOR/`   
Marseille : `https://diffusion-numerique.info-routiere.gouv.fr/tipitrafic/TraficMarius/`  
Lyon : `https://diffusion-numerique.info-routiere.gouv.fr/tipitrafic/TraficLyon/`  
L'accès à ces répertoire est protégé par une authentification par mot de passe.
## répertoire par agglomération
Chaque répertoire est composé d'une liste de sous-répertoires, pour les dernières heures  
[DIR]	2020-05-06_23/	2020-05-07 23:22	-	   
[DIR]	2020-05-07_00/	2020-05-07 00:57	-	   
[DIR]	2020-05-07_01/	2020-05-07 01:57	-	     
	 (...)	     
[DIR]	2020-05-08_07/	2020-05-08 07:03	-   

Il semble que les données du jour N sont effacée le jour N+2.  
## répertoires par heure
Les répertoires correspondant à chaque heure sont composés de fichiers .XML au format DATEX.  
Exemple de répertoire :  
`https://diffusion-numerique.info-routiere.gouv.fr/tipitrafic/TraficLyon/2020-05-07_15/`  
 (développement abrégé) :   
[ ]	TraficLyon_DataTRT_20200507_150001.xml	2020-05-07 15:00	161K	        
[   ]	TraficLyon_DataTRT_20200507_150301.xml	2020-05-07 15:03	161K	       
[   ]	TraficLyon_DataTRT_20200507_150601.xml	2020-05-07 15:06	161K	     
(...)  	      
[   ]	TraficLyon_DataTRT_20200507_155701.xml	2020-05-07 15:57	161K  	      
[   ]	TraficLyon_DataTR_20200507_150001.xml	2020-05-07 15:00	386K  	      
(...)       
[   ]	TraficLyon_DataTR_20200507_155401.xml	2020-05-07 15:54	386K	      

Nous ne documenterons que les répertoires enregistrés toutes les 6mn (DataTR) qui contiennent les données de trafic.
La fréquence de 6mn est utilisées pour Lyon, Lille et Marseille mais d'autres site présentent des données pour chaque minute. Cependant, j'ai constaté que les données semblait correspondre à des données 6mn et que les mêmes valeurs étaient reproduites dans plusieurs fichiers successifs. 

## Fichier .XML par période de 6mn
Pour chaque période de 6 mn, le fichier XML comporte, pour chaque station, la valeur du débit et de la vitesse.  
Parfois les formats, les dates par exemple, peuvent être différents d'une DIR à l'autre.  
/tipitrafic/TraficBreizhRennes : `<publicationTime>2020-05-12T02:00:31</publicationTime>`  
/tipitrafic/TraficMarius : `<publicationTime>2020-05-12T02:00:00.000+02:00</publicationTime>`  
Les programmes doivent donc être testés et adaptés, spécifiquement pour chaque site/DIR.





