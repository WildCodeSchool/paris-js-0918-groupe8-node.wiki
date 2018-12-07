Welcome to the paris-js-0918-groupe8-node wiki!

## LISTING DES ROUTES DE l'API

### POUR LES COMMENTAIRES
1. GET /commentaires 
* -> Lister tous les commentaires <br>
** Accessible sur la route : http://localhost:3001/api/commentaires/
* -> Afficher 1 commentaire <br>
** Accessible sur la route : http://localhost:3001/api/commentaires/1
* Format de l'objet renvoyé : 
```json
[
  {
    "id_comment": 1,
    "create_date": "2018-12-06T15:49:46.000Z",
    "update_date": "2018-12-05T23:00:00.000Z",
    "content": "ceci est mon commentaire",
    "pseudo_anominous": "pseudo_xxx",
    "mail": "mail@monmail.com",
    "article_id_article": 4
  }
]
```

2. POST /commentaires -> Ajouter un new comment 
* Accessible sur la route : http://localhost:3001/api/commentaires/
* A besoin des champs suivants : content, pseudo_anominous, mail, article_id_article

3. GET /commentaires/:id -> Afficher le comment numéro :id
* Accessible sur la route : http://localhost:3001/api/commentaires/1
* Format de l'objet renvoyé : 
```json
[
  {
    "id_comment": 1,
    "create_date": "2018-12-06T15:49:46.000Z",
    "update_date": "2018-12-05T23:00:00.000Z",
    "content": "ceci est mon commentaire",
    "pseudo_anominous": "pseudo_xxx",
    "mail": "mail@monmail.com",
    "article_id_article": 4
  }
]
```

4. PUT /commentaires/:id -> Modifier le comment numéro :id
* Accessible sur la route : http://localhost:3001/api/commentaires/:id
* A besoin des champs suivants : 
content, 
id_comment(a insérer dans la route) 


5. DELETE /commentaires/:id -> Supprimer le comment numéro :id: 
* Accessible sur la route : http://localhost:3001/api/commentaires/:id
* Format de l'objet renvoyé : 


## EXAMPLES DE REQUETES SQL
### GET
`SELECT * FROM table`
### POST
`INSERT INTO table (champ1, champ2, champ3) VALUES (?, ?, ?)`
### PUT
`UPDATE table SET champs1 = ?, champs2 = ? WHERE id = ?;`
### DELETE
`DELETE FROM table WHERE champs1 = ?;`

## REELLES REQUETES SQL POUR FAIRE DES TRUCS DANS NOTRE BDD > Dans PHPMyAdmin

### Ajouter un article dans conteurDigitalDB
INSERT INTO `article`(`id_article`, `create_date`, `update_date`, `title`, `content`, `blog_status`, `front_page_favorite`) VALUES (null,now(),now(),'Titre article','Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed non risus. Suspendisse lectus tortor, dignissim sit amet, adipiscing nec, ultricies sed, dolor. Cras elementum ultrices diam. Maecenas ligula massa, varius a, semper congue, euismod non, mi. Proin porttitor, orci nec nonummy molestie, enim est eleifend mi, non fermentum diam nisl sit amet erat.','published', 1)

### Ajouter un commentaire
INSERT INTO `comment`(`id_comment`, `create_date`, `update_date`, `content`, `pseudo_anominous`, `mail`, `article_id_article`) VALUES (null,now(),now(),'ceci est mon commentaire','pseudo_xxx','mail@monmail.com',4)

### Modifier admin - PUT >>> il faut augmenter à 100 la longueur des champs "avatar" + "bio_picture"
UPDATE admin SET firstname = 'Melanie', lastname = 'DDDDD', mail = 'Melanie@gmail.com', update_date = now(), avatar = 'https://gravatar.com/avatar/30a3ea66aa4cd63712462d3ac08aafb7?s=400&d=robohash&r=x', bio_title = 'Bio de Melanie', bio_content = 'Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.', bio_picture = 'https://unsplash.com/photos/NbPJ8HM-w8c' WHERE id_user = 1;

### Ajouter admin - POST
INSERT INTO admin (id_user, firstname, lastname, mail, create_date, update_date, password, avatar, user_right, bio_title, bio_content, bio_picture) VALUES (null,'Anaïs','LICORNE','anais@gmail.com',now(),now(),'123undeuxtrois','https://gravatar.com/avatar/30a3ea66aa4cd63712462d3ac08aafb7?s=400&d=robohash&r=x','admin','titre article','Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.', 'https://unsplash.com/photos/NbPJ8HM-w8c');