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

### Admin 
* /api/admin/item/add
* /api/admin/item/update
* /api/admin/item/delete/{id}
* /api/admin/item/{itemId}/comment/add
* /api/admin/comment/update
* /api/admin/comment/delete/{id}

## Gestion resources
* /api/resources/post
* /api/resources/delete?id={id}
* /api/resources/rotate?id={id}&angle={left|right}
* /api/resources/get/{path}?fileName={fileName}

### Actuator
* /health
* /info


## Release
* [v0.3](v0.3)
* [v0.2](v0.2)
* [v0.1](v0.1)
