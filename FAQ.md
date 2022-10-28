# F.A.Q
**Q:** Le bot se ferme parfois sans raisons 

**R:** Si vous avez des caractères spéciaux ou inhabituels dans vos identifiants, essayez de changer en quelque chose de plus simple.

**Q:** Comment trouver l'id d'une mission ?

**A:** Sur Opérateur112, ouvrez une mission active dans l'onglet se situant sur la droite et placez votre souris sur le bouton "Conditions a remplir pour cette mission". Ne cliquez pas sur les conditions, maintenez juste votre souris dessus, habituellement dans votre navigateur vous devriez voir un lien apparaitre similaire a celui ci : 'https://www.operateur112.fr/einsaetze/236?mission_id=XXXXXX' l'id pour cette mission est donc 236.

**Q:** Comment trouver l'id d'un vehicule ?

**A:** Ajoutez a l'url de votre région /api/vehicles. Par exemple, la région française doit aller sur 'https://www.operateur112.fr/api/vehicles'. Cherchez le type de véhicule ("vehicle_type") et ce sera votre id.

**Q:** Comment je fais pour demander a mon bot d'ignorer un véhicule si je ne l'ai pas ?

**A:** Allez sur votre fichier json et ouvrez `vehicleignorelist.json` et ajoutez simplement votre véhicule entre des crochets comme ceci : 

`["fire engines"]`  ensuite, sauvegardez le fichier et relancez le bot.