# FAIT
## ROUTES REALISEES
* ARTICLES : Accueil > Route pour phrase ACCROCHE : TITRE + CONTENT (+ MAIN_PICTURE)  : GET / PUT > ARTICLE ID 1

## MODIFICATIONS TABLES EFFECTUEES
* ARTICLES : Ajout colonne main_picture
ALTER TABLE `article` ADD `main_picture` VARCHAR(100) CHARACTER SET utf8 COLLATE utf8_unicode_520_ci NULL AFTER `content`;
* FORM : table à créer avec id, mail, prénom
* COMMENT : modifier longueur saisie


# EN COURS
* ARTICLES : Accueil > Route qui récupère la CHARTE COURTE : TITLE + CONTENT : GET / PUT > ARTICLE ID 2
* ARTICLES : Accueil > Route qui récupère la CHARTE LONGUE : TITLE + CONTENT + PICTURE : GET / PUT > ARTICLE ID 3


# A FAIRE
## ROUTES
### FRONT
* ARTICLES : Accueil > Route qui récupère la NEWSLETTER : TITLE + CONTENT + PICTURE : GET / PUT > ARTICLE ID 4
* ARTICLES : Accueil > Route qui récupère les SERVICES : IMAGE + TITLE + CONTENT : GET / PUT > ARTICLE ID 5 / 6 / 7
* ARTICLES : Accueil > Route qui récupère les 3 articles favoris : IMAGE + TITLE + CONTENT + AUTEUR : GET / PUT 
* ARTICLES : Blog > Route qui récupère tous les articles sauf les art 1 à 7 + AUTEUR : GET
* ADMIN : Accueil > Route envoi du livre blanc PRENOM + EMAIL : POST
* ADMIN > 1 route GET MAIL + PASSWORD
* ADMIN : Accueil > Route qui récupère bio profil admin : PRENOM + NOM + AVATAR + CONTENT_COURT + CONTENT + MAIL + TWEET + LINKEDIN > GET / PUT / POST
* ADMIN : Accueil > Route NODEMAILER qui envoie un mail avec PRENOM + NOM + EMAIL + ENTREPRISE + MESSAGE
* COMMENTAIRES : Article > Récupérer tout les commentaires lié à un article CONTENT + PSEUDO + IDARTICLE: GET / POST
* COMMENTAIRES > 1 route qui affiche les commentaires en attente de validation avec TITRE ARTICLE correspondant > GET / PUT / DELETE
* COMMENTAIRES > 1 route qui affiche les commentaires validés avec TITRE ARTICLE correspondant > GET / PUT / DELETE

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







