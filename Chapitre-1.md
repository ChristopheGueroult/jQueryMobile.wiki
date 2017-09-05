> ## Ce que nous allons voir

> * Implémenter jQuery Mobile en local
> * Créer une première page jQuery Mobile
> * Ouvrir un localhost avec lite-serveur


***


### Installer jQuery Mobile en local.

1. Télécharger **jquery.mobile-1.4.5.zip** depuis le site jQuery Mobile à l'adresse [http://jquerymobile.com/download/](http://jquerymobile.com/download/)
2. Dans le dossier demos, extraire les fichiers **js/jquery.min.js**, **js/jquery.mobile-1.4.5.min.js**
3. Extraire à la racine le fichier **jquery.mobile-1.4.5.css**
4. Extraire à la racine le dossier **images**
5. Ajouter les balises link et script dans la page html

```html
<link rel="stylesheet" href="jquery.mobile-1.4.5.min.css" />
<script type="text/javascript" src="jquery.min.js"></script>
<script type="text/javascript" src="jquery.mobile-1.4.5.min.js"></script>
```
6. Terminal : lancer la commande **npm run dev**. 
7. Ouvrir dans le navigateur **http://localhost:3000/CHAPITRE-01/p1.html**