### Installer le bot avec Docker

1. Tapez `sudo yum update -y` appuyez sur Entrée, et `sudo yum install docker -y`

2. Tapez `sudo service docker start` attendez la fin et tapez `sudo usermod -a -G docker ec2-user`

3. Une fois que c'est fini tapez `sudo docker pull jjbayliss/mission-chief-v2`, cela va configurer l'image du bot
 
4. Une fois que la configuration de l'image est finie lancez juste `sudo docker run -it -d jjbayliss/mission-chief-v2`. Ceci va creer l'image conteneur pour vous 

5. Lancez `sudo docker ps -a` et copiez le nom de votre conteneur, il devrais il y'en avoir qu'un seul, ensuite lancez `sudo docker exec -it [container name] bash` cela devrais vous mettre dans le conteneur dans un bash

6. Vous devez maintenant être dans le conteneur, tout ce que vous avez a faire maintenant est `cd Mission-Chief-Bot`

7. tapez `git checkout -f` suivi de  `git pull origin mac` cela mettra a jour le bot vers sa dernière version 

8. Ensuite faites `vim config.ini` Pressez la touche `I` pour éditer le document, ajoutez votre pseudo, votre mot de passe et votre region, une fois que c'est fini appuyez sur `ECHAP` et tapez `:wq` cela sauvegardera votre document

9. Tapez `python3.9 MissionChiefBot.py` pour lancer le bot et c'est fini !

Erreurs fréquentes:
* No module named `googletrans`, Lancez la commande `python3.9 -m pip install googletrans`
* No module named `discord_webhook`, Lancez la commande `python3.9 -m pip install discord_webhook`

10. Pour quitter le conteneur Docker appuyez sur `CTRL + D`, et si vous voulez entrer dans le bot a nouveau, retournez a l'étape 6

### Installation du bot Linux sans docker via yum ou apt

1. Installez python 3.9 et Pip3 et definissez les variables systèmes pour le Path - Les instructions dépendront de votre distribution Linux

2. Téléchargez le bot via curl, wget, ou git.
    
**Méthode wget**

* lancez `yum update -y` ou `apt update`

* tapez `yum install wget unzip -y` ou `apt install wget unzip`

* wget https://github.com/jackbayliss/Mission-Chief-Bot/releases/download/X.X.X/Mission-Chief-Bot-mac.linux.zip (Remplacez le lien vers une version différente via l'onglet Releases)

3. Deplacez `Mission-Chief-Bot-mac.linux.zip` a l'endroit ou vous souhaitez installer le bot.

4. Tapez `unzip Mission-Chief-Bot-mac.linux.zip`

5. Déplacez vous dans le dossier du bot `cd Mission-Chief-Bot-mac`

6. Tapez `pip3 install -r requirements.txt` pour installer toutes les dépendances requises via pip

7. Ensuite faites `vim config.ini` Pressez la touche `I` pour éditer le document, ajoutez votre pseudo, votre mot de passe et votre region, une fois que c'est fini appuyez sur `ECHAP` et tapez `:wq` cela sauvegardera votre document

8. Lancez `python3.9 MissionChiefBot.py` pour lancer le bot et c'est tout bon !