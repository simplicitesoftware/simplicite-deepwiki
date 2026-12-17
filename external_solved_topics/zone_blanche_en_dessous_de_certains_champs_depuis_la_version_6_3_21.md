# Zone blanche en dessous de certains champs depuis la version 6.3.21

**URL:** https://community.simplicite.io/t/13542

## Question
Bonjour François,
Pour faire suite aux différents tickets concernant les problèmes d'affichage :
* [Non-affichage des champs étendus au clic sur « Étendre »](https://community.simplicite.io/t/non-affichage-des-champs-etendus-au-clic-sur-etendre/13164)
* https://community.simplicite.io/t/zone-blanche-en-dessous-des-rubriques-depuis-la-version-6-3-18/13342/5
* [Problème d'affichage en monocolonne depuis la version 6.3.19](https://community.simplicite.io/t/probleme-daffichage-en-monocolonne-depuis-la-version-6-3-19/13407)
* https://community.simplicite.io/t/zone-blanche-en-dessous-de-certains-champs-depuis-la-version-6-3-20/13439

Nous constatons qu'à code applicatif identique, une zone blanche, correspondant à l'espace réservé par un champ visible en mode étendu, continue de s'afficher. 

![zone-champ-etendu (1)|690x435, 75%](upload://x9cnGf7TZhMpXBYJUxOmGCNfKWJ.png)
![zone-champ-etendu (2)|690x452, 75%](upload://qs9BAhslYNitiYfw4OgW1oLQw2f.png)

Ce problème impacte spécifiquement les lignes, et non les colonnes.

Nous avons ajouté la règle CSS dans notre thème : .fields-row > div:has(> .hidden) { display: none; }. Malheureusement, cela n'a eu aucun effet.

## Answer
_No answer provided._
