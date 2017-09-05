> ### Au cours de ce chapitre nous allons aborder les points suivants :
> * Implémenter jQuery Mobile en local
> * Créer une première page jQuery Mobile
> * Ouvrir un localhost avec lite-serveur
> * Les balises spécifiques aux smartphones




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

### Créer une page 

```html
<div data-role="page">
   //code
</div>
```
L'attribut data-role=page permet de délimiter un bloc représentant une page.

```html
<div data-role="header">
   //code
</div>
````
L'attribut data-role=header permet de créer une entête.

```html
<div role="main" class="ui-content">
   //code
</div>
````
L'attribut role=main et la class=ui-content permettent de créer le corps de la page.

```html
<div data-role="footer">
   //code
</div>
````
L'attribut data-role=footer permet de créer un pied de page.

### Rendu final

[https://christophegueroult.github.io/jQueryMobile/CHAPITRE-01/p1.html](https://christophegueroult.github.io/jQueryMobile/CHAPITRE-01/p1.html)
[https://christophegueroult.github.io/jQueryMobile/CHAPITRE-01/p2.html](https://christophegueroult.github.io/jQueryMobile/CHAPITRE-01/p2.html)