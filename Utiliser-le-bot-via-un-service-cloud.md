## Utiliser via AWS
### Configuration initiale
1. Inscrivez vous sur AWS via [ici](https://portal.aws.amazon.com/billing/signup?refid=jackbaylissgithub)
2. Entrez les détails de votre carte bancaire et vérifiez votre compte (ne vous inquiétez pas, vous ne serez pas débité pour le serveur, nous allons utiliser la version gratuite, il est tout de même possible que vous soyez débité d'1USD afin de vérifier la validité de votre carte pour ensuite être remboursé)
3. Une fois que c'est terminé rendez vous sur [ce lien](https://console.aws.amazon.com)
4. Dans la recherche des services en haut a gauche, tapez `EC2` et cliquez dessus- ou si vous n'avez rien d'affiché `Lancer une machine virtuelle` ca fera la même chose
5. - Regardez en haut a droite si votre région est bien correcte
6. Dans la barre de recherche se situant en haut recherchez `Docker` et appuyez sur Entrée. Vous devriez voir quelque chose similaire à `Amazon Linux AMI 2018.03.0 (HVM` assurez vous que ce sois bien écrit `ELIGIBLE A L'OFFRE GRATUITE AWS` en bas pour être sûr que c'est gratuit. 
7. Cliquez sélectionner sur l'onglet a droite
8. Sélectionnez l'instance `Free tier éligible` pour moi c'est `t2.micro` Assurez vous que c'est bien sélectionné et cliquez sur `Lancez l'instance`
9. Cliquez sur Lancez
10. Cliquez sur  `Créer une paire de clés` - Entrez le nom que vous souhaitez et téléchargez le fichier **NE LE PERDEZ SURTOUT PAS**
11. Cliquez sur "Voir les instances"
12. Attendez environ 4 minutes que l'instance se lances

### Connexion a votre instance EC2
1. Imaginons que vous êtes sur la page de vos instances, Cliquez sur l'instance que vous venez de créer et cliquez sur "Se connecter" en haut
2. La chose la plus simple est de cliquer sur `EC2 Instance Connect (Connection SSH par le navigateur)` Cela vous connectera directement au serveur via votre navigateur-- L'alternative sinon est d'utiliser PuTTY (Si vous ne souhaitez pas utiliser PuTTY allez directement a l'étape 10) continuez ci dessous pour savoir comment utiliser PuTTY
3. Alors comme ça vous voulez utiliser PuTTY, la première chose a faire est de le télécharger est l'installer
4. Une fois installé ouvrez PuTTYgen, et cliquez sur `load` ensuite sélectionnez votre clé .pem que vous avez téléchargé tout a l'heure. Assurez vous de bien avoir sélectionné comme type de fichier `all`
5. Cliquez sur  `save private key` et sauvegardez là ou vous vous souviendrez...
6. Maintenant ouvrez PuTTY et sur la gauche allez dans "Connection" et ensuite "SSH" et ensuite "Auth"
7. Sous private key file cliquez sur browse, et sélectionnez le fichiez que vous venez de faire
8. Maintenant vous pouvez retourner sur Amazon, cliquez sur "Se connecter" et cette fois cliquez sur "Client SSH", vous devriez voir un nom similaire à `ec-23-23232332.compute.amazonaws.com`, copiez ce nom et retournez sur PuTTY et allez sur Session en haut a gauche. Collez le nom ici et cliquez sur connect
9. Une fenêtre noire va s'ouvrir avec marqué `login as:` (se connectez comme :)  tapez juste `ec2-user` et appuyez sur entrée
10. Vous êtes désormais sur votre machine
11. Tapez `sudo yum update -y` et appuyez sur entrée, ensuite tapez `sudo yum install docker -y`
12. Tapez `sudo service docker start` et laissez le finir, ensuite tapez `sudo usermod -a -G docker ec2-user`

### Installation du bot
1. Une fois que c'est tout bon tapez `sudo docker pull jjbayliss/mission-chief-v2`, Cela va paramètrer l'image pour le bot
 
2. Une fois que la configuration de l'image est finie lancez juste `sudo docker run -it -d jjbayliss/mission-chief-v2`. Ceci va creer l'image conteneur pour vous 

3. Lancez `sudo docker ps -a` et copiez le nom de votre conteneur, il devrais il y'en avoir qu'un seul, ensuite lancez `sudo docker exec -it [container name] bash` cela devrais vous mettre dans le conteneur dans un bash

4. Vous devez maintenant être dans le conteneur, tout ce que vous avez a faire maintenant est `cd Mission-Chief-Bot`

5. tapez `git checkout -f` suivi de  `git pull origin mac` cela mettra a jour le bot vers sa dernière version 

6. Ensuite faites `vim config.ini` Pressez la touche `I` pour éditer le document, ajoutez votre pseudo, votre mot de passe et votre region, une fois que c'est fini appuyez sur `ECHAP` et tapez `:wq` cela sauvegardera votre document

7. Tapez `python3.9 MissionChiefBot.py` pour lancer le bot et c'est fini !

8. Pour quitter le conteneur Docker appuyez sur  `CTRL + p + q`, et si vous voulez entrer dans le bot a nouveau, retournez a l'étape 4

## Utiliser le bot via Digital Ocean
### Inscription
1. Avant tout, je vous conseille d'utiliser un compte Digital Ocean, ou n'importe quel autre service de cloud qui vous permet d'utiliser Docker. Vous pouvez créer un compte Digital Ocean [ici](https://m.do.co/c/741cf5923606) (C'est un lien d'affiliation)

(Assurez vous d'avoir installé docker si vous ailleurs que DO)

2. Une fois que vous êtes inscrit sur Digital Ocean vous avez juste a créer une "droplet". Vous pouvez installer docker directement via la boutique donc je vous conseille de faire comme ça (Vous pouvez utiliser n'importe quelle droplet, Cela marchera très bien sur celle à $5 par mois)

### Installer le bot sur votre Droplet
3. Connectez vous a votre droplet, vous pouvez faire ça via votre interface d'administration ou bien par SSH sur votre droplet

4. Une fois que vous êtes connecté tapez `docker pull jjbayliss/mission-chief-v2`, cela va configurer l'image du bot
 
5. Une fois que la configuration de l'image est finie lancez juste `docker run -it -d jjbayliss/mission-chief-v2`. Ceci va creer l'image conteneur pour vous 

6. Lancez `docker ps -a` et copiez le nom de votre conteneur, il devrais il y'en avoir qu'un seul, ensuite lancez `docker exec -it [container name] bash` cela devrais vous mettre dans le conteneur dans un bash

7. Vous devez maintenant être dans le conteneur, tout ce que vous avez a faire maintenant est `cd Mission-Chief-Bot`


8. Tapez `git checkout -f` suivi de  `git pull origin mac` cela mettra a jour le bot vers sa dernière version


9. Ensuite faites `vim config.ini` Pressez la touche `I` pour éditer le document, ajoutez votre pseudo, votre mot de passe et votre région, une fois que c'est fini appuyez sur `ECHAP` et tapez `:wq` cela sauvegardera votre document

10. Tapez `python3.9 MissionChiefBot.py` pour lancer le bot et c'est fini !

11. Pour quitter le conteneur Docker appuyez sur `CTRL + D`, et si vous voulez entrer dans le bot a nouveau, retournez a l'étape 7