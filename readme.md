///////////////////////////////////////////////////////////////
Pour créer un nouveau projet ou dépôt:
git init
Pour ajouter des fichiers:
Pour ajouter un fichier dans la même branche:
git add nom_du_fichier
Pour ajouter plusieurs fichiers (Tous les fichiers):
git add .
Pour mettre un message ou commentaire:
git commit -m "Message ou commentaire"
Pour le premier projet, la branche principale est "main".
git branch -M main
Pour connecter le dépôt en local et en ligne:
git remote add origin url(https://github.com/user/dépôt.git)
Pour envoyer le dépôt local en ligne:
git push-origin main

////////////////////////////////////////////////////////////////
Pour créer une branche, on utilise la commande:
git checkout -b nom_de_la_branche
Pour ajouter un fichier dans la même branche:
git add nom_du_fichier
Pour ajouter plusieurs fichiers (Tous les fichiers):
git add .
Pour mettre un message ou commentaire:
git commit -m "(feat1):Message ou commentaire"
Pour envoyer une branche en ligne:
git push -u origin nom_de_la_branche

////////////////////////////////////////////////////////////////

Pour envoyer la branche dans main
On change d'abord de branche pour arriver dans main
git switch main
Puis on recupère la branche
git merge nom_de_la_branche
Enfin, pour envoyer le travail final:
git push-origin main

////////////////////////////////////////////////////////////////

Commandes utilitaires
Configurations
git config --global user.name "Douan Bleu"
git config --global user.email "bleudouan80@gmail.com"
Pour changer de branche:
git switch nom_de_la_branche
Pour vérifier les branches:
git branch
Pour vérifier les statuts de son travail
git status
Pour recupérer et fusionner le travail ou les nouveautés du projet sur github:
git pull
Pour retirer un fichier de la preparation:
git restore --stagd fichier

/////////////////////////////////////////////////////////////////////////////
Si une autre personne rejoint le projet:
Il doit doit d'abord cloner leprojet sur sa machine
git clone url
Pour qu'il recupère le travail des autres:
git pull

//////////////////////////////////////////////////////////////////////////
git fetch --all --prune 
récupère toutes les branches distantes (en ligne)

git branch -a 
affiche toutes les branches
Pour les branches en local en blanc et les branches distantes en rouge

git pull --rebase origin main
recupère les modifications de github en ligne

git merge --abort
annule les merges bloqués
Si une alerte d'erreur s'affiche on passe à la commande
it merge --quit

git pull origin feature04
permet de mettre une branche à jour

git fetch origin 
recupère la branche en ligne (github)