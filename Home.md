Welcome to the paris-js-0918-groupe8-node wiki!

## LISTING DES ROUTES DE l'API



### POUR LES COMMENTAIRES
1. GET /commentaires -> Lister tous les comments 
2. POST /commentaires -> Ajouter un new comment 

3. GET /commentaires/:id -> Afficher le comment numéro :id
4. PUT /commentaires/:id -> Modifier le comment numéro :id
5. DELETE /commentaires/:id -> Supprimer le comment numéro :id: 


## EXAMPLES DE REQUETES SQL
### GET
`SELECT * FROM table`
### POST
`INSERT INTO table (champ1, champ2, champ3) VALUES (?, ?, ?)`
### PUT
`UPDATE table SET champs1 = ?, champs2 = ? WHERE id = ?;`
### DELETE
A trouver...

## REELLES REQUETES SQL POUR FAIRE DES TRUCS DANS NOTRE BDD > Dans PHPMyAdmin

### Ajouter un article dans conteurDigitalDB
INSERT INTO `article`(`id_article`, `create_date`, `update_date`, `title`, `content`, `blog_status`, `front_page_favorite`) VALUES (null,now(),now(),'Titre article','Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed non risus. Suspendisse lectus tortor, dignissim sit amet, adipiscing nec, ultricies sed, dolor. Cras elementum ultrices diam. Maecenas ligula massa, varius a, semper congue, euismod non, mi. Proin porttitor, orci nec nonummy molestie, enim est eleifend mi, non fermentum diam nisl sit amet erat.','published', 1)

### Ajouter un commentaire
INSERT INTO `comment`(`id_comment`, `create_date`, `update_date`, `content`, `pseudo_anominous`, `mail`, `article_id_article`) VALUES (null,now(),now(),'ceci est mon commentaire','pseudo_xxx','mail@monmail.com',4)