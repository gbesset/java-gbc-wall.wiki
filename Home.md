# Java-gbc-wall

Some informations about the versions and the evolution of the project..

## API
### Welcome
* /         => gbcreation - wall backend - Welcome
TODO?

### Home
* /home   => Welcome page 
* /home/carousel   => images a afficher dans le carousel + path

### Wall
**Comptage**

* /api/wall/count

**Recuperation item ou comment**

* /api/wall/item/{id}
* /api/wall/items
* /api/wall/pictures
* /api/wall/videos
* /api/wall/comments
* /api/wall/comment/{id}
* /api/wall/comments/item/{id}           (commentaires de l'item qui a id)

**Recherche item ou comment**

* /api/wall/search/item/title/{title}
* /api/wall/search/item/description/{description}
* /api/wall/search/item/comment/{comment}
* /api/wall/search/item/author/{author}
* /api/wall/search/comment/comment/{comment}
* /api/wall/search/comment/author/{author}
(* /search/item/comment/{id}             (recupere l'item a partir du comment) not yet)

**Ajout comment**

* /api/wall/item/{itemId}/comment/add

### Admin (en cours v0.2)
* /api/admin/item/add
* /api/admin/item/update
* /api/admin/item/delete/{id}
* /item/{itemId}/comment/add
* /comment/update
* /comment/delete/{id}

### Actuator
* /health
* /info


## Release
* [v0.2](v0.2)
* [v0.1](v0.1)
