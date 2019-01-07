# FAIT
## ROUTES REALISEES
### NODE MYSQL
* ARTICLES : Accueil > Route pour phrase ACCROCHE : TITRE + CONTENT (+ MAIN_PICTURE)  : GET / PUT > ARTICLE ID 1
* ARTICLES : Accueil > Route qui récupère la CHARTE COURTE : TITLE + CONTENT : GET / PUT > ARTICLE ID 2
* ARTICLES : Accueil > Route qui récupère la CHARTE LONGUE : TITLE + CONTENT + PICTURE : GET / PUT > ARTICLE ID 3
* ARTICLES : Accueil > Route qui récupère la NEWSLETTER : TITLE + CONTENT + PICTURE : GET / PUT > ARTICLE ID 4
* ARTICLES : Accueil > Route qui récupère les SERVICES : IMAGE + TITLE + CONTENT : GET / PUT > ARTICLE ID 5 / 6 / 7
* ARTICLES : Blog > Route qui récupère tous les articles supérieurs à 9 (2 chiffres) + AUTEUR > GET + POST + PUT
* ADMIN : Accueil > Route bio admin : PRENOM + NOM + AVATAR + CONTENT_COURT + CONTENT + MAIL + TWEET + LINKEDIN > GET + PUT + POST
* COMMENTAIRES : Article > Récupérer tout les commentaires lié à un article CONTENT + PSEUDO + IDARTICLE: GET / POST


### REACT AXIOS / CLIENT
* ARTICLES : Accueil : Blog > les articles supérieurs à 9 (2 chiffres) FAVORIS : TITLE + CONTENT + IMAGE + AUTEUR + BLOG_STATUS + FRONT_PAGE_FAVORITE : GET

## TABLES MODIFIEES 
* ARTICLES : Ajout colonnes : main_picture, short_content
* ADMIN : Ajout colonnes : bio_content_short, linkedin, twitter 
* FORM : table à créer avec id, mail, prénom
* COMMENT : content longtext


# EN COURS


# A FAIRE
## ROUTES
### REACT AXIOS CLIENT
* ARTICLES : Accueil > phrase ACCROCHE : TITRE + CONTENT : GET > ARTICLE ID 1
* ARTICLES : Accueil > CHARTE COURTE : TITLE + SHORT_CONTENT : GET > ARTICLE ID 2
* ARTICLES : Accueil > CHARTE LONGUE : TITLE + CONTENT + PICTURE : GET > ARTICLE ID 3
* ARTICLES : Accueil > NEWSLETTER : TITLE + CONTENT + PICTURE : GET > ARTICLE ID 4
* ARTICLES : Accueil > SERVICES : IMAGE + TITLE + CONTENT : GET > ARTICLE ID 5 / 6 / 7
* ADMIN : Accueil > Route bio admin : PRENOM + NOM + AVATAR + CONTENT_COURT + CONTENT + MAIL + TWEET + LINKEDIN > GET
* FORM : Accueil > Route envoi du livre blanc PRENOM + EMAIL : POST
* ARTICLES : Blog > les articles PUBLIES supérieurs à 9 (2 chiffres) + AUTEUR > GET
* FORM : Accueil > NODEMAILER qui envoie un mail avec PRENOM + NOM + EMAIL + ENTREPRISE + MESSAGE
* COMMENTAIRES : Accueil > validés avec TITRE + ID_ARTICLE correspondant > GET
* COMMENTAIRES : Accueil > nouveau TITRE + ID_ARTICLE > POST

### REACT AXIOS BO
* ARTICLES : Accueil : Blog > les articles supérieurs à 9 (2 chiffres) FAVORIS : TITLE + CONTENT + IMAGE + AUTEUR + BLOG_STATUS + FRONT_PAGE_FAVORITE > GET / POST / PUT / DELETE
* ARTICLES : Accueil > phrase ACCROCHE : TITRE + CONTENT > ARTICLE ID 1 > GET / PUT 
* ARTICLES : Accueil > CHARTE COURTE : TITLE + SHORT_CONTENT > ARTICLE ID 2 > GET / PUT 
* ARTICLES : Accueil > CHARTE LONGUE : TITLE + CONTENT + PICTURE > ARTICLE ID 3 > GET / PUT 
* ARTICLES : Accueil > NEWSLETTER : TITLE + CONTENT + PICTURE > ARTICLE ID 4 > GET / PUT 
* ARTICLES : Accueil > SERVICES : IMAGE + TITLE + CONTENT > ARTICLE ID 5 / 6 / 7 > GET / PUT 
* ADMIN : Accueil > Route bio admin : PRENOM + NOM + AVATAR + CONTENT_COURT + CONTENT + MAIL + TWEET + LINKEDIN > GET / POST/ PUT 
* FORM : Accueil > Route envoi du livre blanc PRENOM + EMAIL : POST
* ARTICLES : Blog > les articles PUBLIES supérieurs à 9 (2 chiffres) + AUTEUR > GET + POST + PUT
* ARTICLES : Blog > les articles NON PUBLIES supérieurs à 9 (2 chiffres) + AUTEUR > GET + POST + PUT
* ARTICLES : Blog > les articles ARCHIVES supérieurs à 9 (2 chiffres) + AUTEUR > GET + POST + PUT
* ADMIN : LOGIN : MAIL + PASSWORD > GET 
* FORM : Accueil > Route NODEMAILER qui envoie un mail avec PRENOM + NOM + EMAIL + ENTREPRISE + MESSAGE
* COMMENTAIRES : Accueil > en attente de validation avec TITRE + ID_ARTICLE > GET / PUT / DELETE
* COMMENTAIRES : Accueil > validés avec TITRE + ID_ARTICLE correspondant > GET / PUT / DELETE

### NODE MYSQL
* ADMIN : LOGIN : MAIL + PASSWORD > GET 

* RECHERCHE : Bonus +

### MODIFICATIONS TABLES A FAIRE
* ADMIN : encodage password







