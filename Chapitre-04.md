# Les listes

## Notions abordées lors de ce chapitre

* <a href="#createList">Créer une liste</a>
* <a href="#createLinkList">Créer une liste de liens</a>
* <a href="#listFunc">Travailler avec les fonctions dédiées aux listes</a>

<h2 id="createList">Créer une liste</h2>

Pour créer une liste avec la mise en forme jQuery Mobile il suffit d'ajouter l'attribut `data-role="listview"` sur un élément `<ul>` (ou `<ol>` pour les listes ordonnées.  

```html
<ul data-role="listview">
    <li>Xavier Dupond</li>
    <li>Julie Lescot</li>
    <li>Max Durand</li>
    <li>Nathalie Martin</li>
</ul>
```

[Voir la démo](https://christophegueroult.github.io/jQueryMobile/CHAPITRE-04/c4-simple-list.html)

<h2 id="createLinkList">Créer une liste de liens</h2>

Comme en html classique, ajouter simple une balise `<a>` dans chaque `<li>`. jQuery Mobile ajoute un icon à droite de chaque ligne.

```html
<ul data-role="listview">
    <li><a href="c4-xavier.html">Xavier Dupond</a></li>
    <li><a href="c4-julie.html">Julie Lescot</a></li>
    <li><a href="c4-max.html">Max Durand</a></li>
    <li><a href="c4-nathalie.html">Nathalie Martin</a></li>
</ul>
```

[Voir la démo](https://christophegueroult.github.io/jQueryMobile/CHAPITRE-04/c4-list-with-links.html)

<h2 id="listFunc">Travailler avec les fonctions dédiées aux listes</h2>

### Liste insérée

L'utilisation de l'attribut `data-inset="true"` permet d'obtenir une liste insérée dans le main. Cette liste ne prend plus la largeur de la page. Les premier et dernier `<li>` sont dotés de bords arrondis.

```html 
<ul data-role="listview" data-inset="true">
    <li><a href="c4-xavier.html">Xavier Dupond</a></li>
    <li><a href="c4-julie.html">Julie Lescot</a></li>
    <li><a href="c4-max.html">Max Durand</a></li>
    <li><a href="c4-nathalie.html">Nathalie Martin</a></li>
</ul>
````

[Voir la démo](https://christophegueroult.github.io/jQueryMobile/CHAPITRE-04/c4-inset-list.html)

### Ajouter des diviseurs

Il est possible d'ajouter des diviseurs dans une liste jQuery Mobile en utilisant l'attribut `data-role="list-divider"`. On peut ajouter autant de diviseurs que l'on veut.

```html
<ul data-role="listview" data-inset="true">
    <li data-role="list-divider">Direction</li>
    <li><a href="c4-xavier.html">Xavier Dupond</a></li>
    ...
</ul>
```

[Voir la démo](https://christophegueroult.github.io/jQueryMobile/CHAPITRE-04/c4-list-dividers.html)

### Les diviseurs automatiques

L'attribut `data-autodividers="true"` sur l'élément `<ul>` crée automatiquement des diviseurs par ordre alphabétique (un peu à la manière d'un agenda téléphonique).

```html
<ul data-role="listview" data-inset="true" data-autodividers="true">
    ...
</ul>
````

[Voir la démo](https://christophegueroult.github.io/jQueryMobile/CHAPITRE-04/c4-auto-dividers.html)

### Ajouter des compteurs sous forme d'info-bulles

L'attribut `ui-li-count` sur un `<span>` placé dans un `<li>` ajoute une info-bulle avec un compteur. L'icon affiché à droite des liens de la liste est remplacé par cette info-bulle.

```html
<li>
    <a href="c4-julie.html">Julie Lescot</a>
    <span class="ui-li-count">9</span>
</li>
````
[Voir la démo](https://christophegueroult.github.io/jQueryMobile/CHAPITRE-04/c4-list-with-count-bubbles.html)

### Ajouter des vignettes dans une liste

Pour cela il suffit d'ajouter une balise `<img>` à l'intérieur de la balise `<a>`.

```html
<li>
    <a href="c4-julie.html"><img src="images/avatar-femme.jpg">Julie Lescot</a>
</li>

````
[Voir la démo](https://christophegueroult.github.io/jQueryMobile/CHAPITRE-04/c4-list-with-thumbnails-icons.html)

### Des vignettes sous forme d'icons

Ajouter la class `ui-li-icon` affiche les vignettes sous forme d'icons.

```html
<li>
    <a href="c4-julie.html"><img class="ui-li-icon" src="images/avatar-femme.jpg">Julie Lescot</a>
</li>
````

[Voir la démo](https://christophegueroult.github.io/jQueryMobile/CHAPITRE-04/c4-list-with-small-thumbnails.html)

## Liste à deux actions

L'attribut `data-split-icon` sur le `<ul>` permet d'ajouter une action sur une liste de liens. Pour ajouter un bouton contenant l'icon _delete_ il suffit d'ajouter un `<a>` dans chaque `<li>`. Le texte contenu dans le deuxième `<a>` sera remplacé par l'icon "delete" grâce à l'attribut `data-split-icon` sur le `<ul>`. Deux actions sont alors disponibles : le clic sur le lien et le clic sur le bouton "delete" (il faudra ensuite écrire une fonction jQuery pour supprimer l'item correspondant).

```html
<ul data-role="listview" data-inset="true" data-autodividers="true" data-split-icon="delete">
    <li>
        <a href="c4-julie.html"><img class="ui-li-icon" src="images/avatar-femme.jpg">Julie Lescot</a>
	<a href="#">Delete</a>
    </li>
</ul>
````

[Voir la démo](https://christophegueroult.github.io/jQueryMobile/CHAPITRE-04/c4-split-button-list.html)
