Les technologies utilisées sont HTML5,CSS3 et JS.

Les fichiers suivants : index.html, base.css et index.css 
mettent en place l'interface principale et le rendu visible par le client.

Les actions demandées par l'utilisateurs ainsi que les modifications de rendu seront traitées via javascript de la manière suivante:

-base.js :

-app.js: fonction principale de création de nouvelle tâche, 
         utilisent les fonctions des fichiers store.js,model.js, template.js, view.js et controller.js 

-controller.js: gere le lien entre l'objet-tâche et son affichage.

-view.js: gere la vue client en fonction des commandes selectionnées (edit, remove, etc)

-template.js : gere le modèle général de la page principale après ajout d'une 1ere tâche (ajouts onglets "active", "completed", etc...

-model.js : gere l instanciation de nouveaux objets-tâches et leur stockage.Fait le lien entre actions demandées sur objet et stockage (actions edit, remove) 

-store.js :gere la collection d'objets, repercute les actions demandées sur la collection d'objet (add, remove, etc)

-helper.js: liste des fonctions crées pour gérer le DOM (query selector)