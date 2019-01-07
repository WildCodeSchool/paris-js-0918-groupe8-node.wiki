# FAIT
## ROUTES REALISEES
### NODE MYSQL
* ARTICLES : Accueil > Route pour phrase ACCROCHE : TITRE + CONTENT (+ MAIN_PICTURE)  : GET / PUT > ARTICLE ID 1
* ARTICLES : Accueil > Route qui récupère la CHARTE COURTE : TITLE + CONTENT : GET / PUT > ARTICLE ID 2
* ARTICLES : Accueil > Route qui récupère la CHARTE LONGUE : TITLE + CONTENT + PICTURE : GET / PUT > ARTICLE ID 3
* ARTICLES : Accueil > Route qui récupère la NEWSLETTER : TITLE + CONTENT + PICTURE : GET / PUT > ARTICLE ID 4
* ARTICLES : Accueil > Route qui récupère les SERVICES : IMAGE + TITLE + CONTENT : GET / PUT > ARTICLE ID 5 / 6 / 7
* ARTICLES : Blog > Route qui récupère tous les articles supérieurs à 9 (2 chiffres) + AUTEUR > GET + PUT
* ADMIN : Accueil > Route bio admin : PRENOM + NOM + AVATAR + CONTENT_COURT + CONTENT + MAIL + TWEET + LINKEDIN > GET + PUT + POST

### REACT
* ARTICLES : Accueil > Route qui récupère les 3 articles favoris : IMAGE + TITLE + CONTENT + AUTEUR + BLOG_STATUS + FRONT_PAGE_FAVORITE

## TABLES MODIFIEES 
* ARTICLES : Ajout colonnes : main_picture, short_content
* ADMIN : Ajout colonnes : bio_content_short, linkedin, twitter 
* FORM : table à créer avec id, mail, prénom
* COMMENT : content longtext


# EN COURS


# A FAIRE
## ROUTES
### FRONT
* ADMIN LOGIN > 1 route GET MAIL + PASSWORD
* ADMIN : Accueil > Route bio admin : PRENOM + NOM + AVATAR + CONTENT_COURT + CONTENT + MAIL + TWEET + LINKEDIN > GET / PUT / POST
* FORM : Accueil > Route envoi du livre blanc PRENOM + EMAIL : POST
* FORM : Accueil > Route NODEMAILER qui envoie un mail avec PRENOM + NOM + EMAIL + ENTREPRISE + MESSAGE
* COMMENTAIRES : Article > Récupérer tout les commentaires lié à un article CONTENT + PSEUDO + IDARTICLE: GET / POST
* COMMENTAIRES > route commentaires en attente de validation avec TITRE ARTICLE correspondant > GET / PUT / DELETE
* COMMENTAIRES > route commentaires validés avec TITRE ARTICLE correspondant > GET / PUT / DELETE

### BACKOFFICE
 ACCUEIL : 
* Commentaires en attente de validation
* Articles non publiés
* Articles favoris (même route que front)
### Articles :
* 1 route qui récupére tout les articles publiés
* 1 route qui recupère tout les articles brouillons
* 1 route POST un nouvel article (tout les champs de la table) + l'AUTEUR

* RECHERCHE : Bonus +

### MODIFICATIONS TABLES A FAIRE
* ADMIN : encodage password







