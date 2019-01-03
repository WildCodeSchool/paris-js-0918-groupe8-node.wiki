ROUTE A FAIRE

## FRONT
* ARTICLES : Accueil > Route pour phrase accroche accueil TITRE + CONTENT (+ MAIN_PICTURE)  : GET / PUT > ARTICLE ID 1
* ARTICLES : Accueil > Route qui récupère les 3 articles favoris : IMAGE + TITLE + CONTENT + AUTEUR : GET / PUT 
* ARTICLES : Accueil > Route qui récupère la charte courte TITLE + CONTENT : GET / PUT > ARTICLE ID 3
* ARTICLES : Chartes > Route qui récupère la charte longue TITLE + CONTENT + PICTURE : GET / PUT > ARTICLE ID 4
* ADMIN : Accueil > Route envoi du livre blanc PRENOM + EMAIL : POST
* ARTICLES : Accueil > Route qui récupère les services IMAGE + TITLE + CONTENT : GET / PUT > ARTICLE ID 5 / 6 / 7
* ADMIN : Accueil > Route qui récupère bio profil admin : PRENOM + NOM + AVATAR + CONTENT_COURT + CONTENT + MAIL + TWEET + LINKEDIN > GET / PUT / POST
* ADMIN : Accueil > Route NODEMAILER qui envoie un mail avec PRENOM + NOM + EMAIL + ENTREPRISE + MESSAGE
* ARTICLES : Blog > Route qui récupère tous les articles sauf les art 1 à 7 + AUTEUR : GET
* COMMENTAIRES : Article > Récupérer tout les commentaires lié à un article CONTENT + PSEUDO + IDARTICLE: GET / POST
* COMMENTAIRES > 1 route qui affiche les commentaires en attente de validation avec TITRE ARTICLE correspondant > GET / PUT / DELETE
* COMMENTAIRES > 1 route qui affiche les commentaires validés avec TITRE ARTICLE correspondant > GET / PUT / DELETE
* ADMIN > 1 route GET MAIL + PASSWORD



## BACKOFFICE
### ACCUEIL : 
* Commentaires en attente de validation
* Articles non publiés
* Articles favoris (même route que front)
### Articles :
* 1 route qui récupére tout les articles publiés
* 1 route qui recupère tout les articles brouillons
* 1 route POST un nouvel article (tout les champs de la table) + l'AUTEUR

* RECHERCHE : Bonus +









