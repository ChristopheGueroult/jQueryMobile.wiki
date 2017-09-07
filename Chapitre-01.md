# Préparer son premier projet jQuery Mobile

## Notions abordées lors de ce chapitre 

* <a href="#installJqm">Installer jQuery Mobile en local</a>
* <a href="#createPage">Créer une première page jQuery Mobile</a>
* <a href="#liteServer">Ouvrir un localhost avec lite-serveur</a>
* <a href="#specialTags">Les balises spécifiques aux smartphones</a>

<h2 id="installJqm">Installer jQuery Mobile en local</h2>

* Télécharger _jquery.mobile-1.4.5.zip_ depuis le site jQuery Mobile à l'adresse [http://jquerymobile.com/download/](http://jquerymobile.com/download/)
* Dans le dossier _demos_, extraire les fichiers _js/jquery.min.js_, _js/jquery.mobile-1.4.5.min.js_
* Extraire à la racine le fichier _jquery.mobile-1.4.5.css_
* Extraire à la racine le dossier _images_
* Ajouter les balises `link `et `script `dans la page html

```html
<link rel="stylesheet" href="jquery.mobile-1.4.5.min.css" />
<script type="text/javascript" src="jquery.min.js"></script>
<script type="text/javascript" src="jquery.mobile-1.4.5.min.js"></script>
```

<h2 id="createPage">Créer une première page jQuery Mobile</h2> 

```html
<div data-role="page">
   //code
</div>
```
L'attribut `data-role=page` permet de délimiter un bloc représentant une page.

```html
<div data-role="header">
   //code
</div>
````
L'attribut `data-role=header` permet de créer une entête.

```html
<div role="main" class="ui-content">
   //code
</div>
````
L'attribut `role=main` et la `class=ui-content` permettent de créer le corps de la page.

```html
<div data-role="footer">
   //code
</div>
````
L'attribut `data-role=footer` permet de créer un pied de page.

<h2 id="liteServer">Ouvrir un localhost avec lite-serveur</h2>

> Terminal : 
> * `npm run dev` 
> * Ouvrir dans le navigateur http://localhost:3000/CHAPITRE-01/p1.html

<h2 id="specialTags">Balises spécifiques aux smartphones</h2>

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
````

Indique au smartphone qu'il ne doit plus redimensionner les éléments du site pour les adapter à son device. Le viewport prend la taille du device. Initialise la transformation à 1 pour 1. Les redimensionnements se feront désormais via les media queries dans le css.

```html 
<meta name="apple-mobile-web-app-capable" content="yes">
````

Permet d'afficher une web app en mode plein écran sur un smartphone ou une tablette. Fonctionne également sous Android.

```html
<link rel="apple-touch-icon" href="images/logo-jquerym.jpg">
````
Permet de définir une image d'icon pour ajouter l'application web à l'écran d'accueil du smartphone. L'icon prend les styles du téléphone (bords arrondis) comme pour les applications téléchargées sur les stores.

```html
<meta name="apple-touch-startup-image" content="images/ajax-loader.gif">
````

Permet d'afficher une image lors du chargement de la web app.

## Démos

[https://christophegueroult.github.io/jQueryMobile/CHAPITRE-01/p1.html](https://christophegueroult.github.io/jQueryMobile/CHAPITRE-01/p1.html)
[https://christophegueroult.github.io/jQueryMobile/CHAPITRE-01/p2.html](https://christophegueroult.github.io/jQueryMobile/CHAPITRE-01/p2.html)