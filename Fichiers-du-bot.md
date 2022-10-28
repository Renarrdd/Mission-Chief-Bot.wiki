## Fichiers principaux

### Les fichiers principaux du bot
1. MissionChiefBot - C'est le fichier principal du bot, c'est celui-ci qui déploiera vos unités pour vos missions.
2. Restarter - C'est une protection pour MissionChiefBot- Si jamais le bot venais a planter, le bot redémarrera de lui même. Il est utile pour les personnes voulant laisser tourner le bot pendant la nuit ou qu'ils sont absents. 
3. PoiGenerator - C'est un outil qui permets de générer des points d'intérêts par rapport a ce que vous aurez entré préalablement dans le fichier poiconfig.ini.
4. AutoBuild - C'est un outil qui permets d'ajouter des unités automatiquement a tout les bâtiments qui seront spécifiés par l'id de déploiement des unités, il servira aussi a augmenter le niveau de vos bâtiments.

### Fichier de configuration
Le fichier de configuration est le fichier config.ini, toutes les modifications que vous pourrez faire seront ici.
Le fichier de configuration est là pour modifier la façon dont le bot va fonctionner, vous trouverez ci-dessous tout les paramètres modifiables et leur utilité.

`server` - Votre région actuelle, toutes les régions disponibles peuvent être trouvées dans le fichier server.ini.

`username` - Le pseudo de votre compte.

`password` - Le mot de passe de votre compte (Ne vous inquiétez pas, rien n'est sauvegardé de notre côté).

`show_own` - Si vous mettez cette option sur "true" le bot va prendre en compte uniquement les missions crées par vous, "false" prendra en compte l'entièreté des missions disponibles.

`just_alliance` - Si vous mettez cette option sur "true" le bot n'exécutera que les missions crées par votre alliance.

`min_missions_per_run` - Le minimum de missions que le bot fera par boucle.

`max_missions_per_run` - Le maximum de missions que le bot fera par boucle.

`hire_staff` - Le nombre d'employés par jours que le bot cherchera a recruter (1,2,3).

`hire_staff_days` - Le nombre de jours que le bot attendra pour recruter a nouveau des employés.

`earning_limit` - Le bot se fermera quand vous aurez gagné cette somme d'argent (Mettez 0 pour ignorer).

`ambulancesreal` - Si vous mettez cette option sur "true" le bot enverra une ambulance par patients peu importe la quantité que demande la mission.

`enable_logging` - Si vous mettez cette option sur "true", le bot enregistrera vos statistiques sur le site internet missionchiefbot.com, assurez vous d'être bien connecté sinon ça ne fonctionnera pas :).

`handle_planned_missions` - Si vous mettez cette option sur "true" le bot fera les missions marquées comme "Prévue dans...".

`time_before_handle_planned` - Définissez cette valeur pour dire avant combien de minutes la mission sera prise en compte.

`credit_sort` - Si vous mettez cette option sur "true" le bot prendra en priorité les missions rapportant le plus de crédits.

`alliance_sort` - Si vous mettez cette option sur "true" le bot prendra en priorité les missions d'alliance.

`transport_only_player` - Si vous mettez cette options sur "true" le bot transportera en priorité vos patients/prisonniers vers vos bâtiments plutôt que ceux de votre alliance.

`max_dispatch_km` - Cette option n'est plus utile.

`max_mission_km` - Cette valeur définis le nombre de kilomètres maximum entre votre bâtiment et une mission pour qu'elle soit déployée (0 = Illimité).

`min_despatch_credit` - Cette valeur définis le nombre minimum de crédits que vous gagnerez pour que votre mission soit déployée.

`max_despatch_credit`  - Cette valeur définis le nombre maximum de crédits que vous gagnerez pour que votre mission soit déployée.

`allow_threading`  - Cette option permets de rendre le déploiement des missions plus rapide mais aussi plus détectable, si jamais vous avez des soucis de plantage (freeze) désactivez la.

`auto_despatch_missing`  - Si vous mettez cette option sur "true", le bot enverra toutes les unités que vous avez pour une mission même si il vous en manque au lieu de rien envoyer du tout.

`auto_transport_patients` -Si vous mettez cette option sur "true", le bot transportera les prisonniers ainsi que les patients automatiquement.

`auto_release_patients`  - Si vous mettez cette option sur "true", le bot relâchera les patients et les prisonniers au lieu de les transporter.

`dual_units` - Si vous mettez cette option sur "true", le bot essayera d'envoyer un seul véhicule si le véhicule a plusieurs usages au lieu d'en envoyer plusieurs pour chaque.

`translation` - Cette option n'est plus utile.


`anti_stuck` - Cette option vous permettra d'annuler l'envoi de tout vos véhicules de toutes les missions, par rapport au temps que vous avez précisé si vous avez mis cette option sur "true".

`enable_messages` - Cette option vous permettra d'afficher les messages du bot dans les notes d'incident.

`enable_to_alliance_chat` - Si vous mettez cette option sur "true" le bot enverra des messages dans le tchat d'alliance.



`min_sleep_interval` - Cette valeur définis le nombre minimum d'attente après la réalisation d'une mission.

`max_sleep_interval` - Cette valeur définis le nombre maximum d'attente après la réalisation d'une mission.

**(Attention a bien choisir une valeur qui parait réaliste, par exemple 6-10 secondes) ou le serveur risque de vous détecter comme une attaque DDOS et vous bannir)**

`min_sleep_per_batch `   Cette valeur définis le nombre minimum d'attente après la réalisation d'une boucle de mission.

`max_sleep_per_batch ` Cette valeur définis le nombre maximum d'attente après la réalisation d'une boucle de mission.

**(Attention a bien être raisonnable ici aussi)**

`min_sleep_per_select ` Cette valeur définis le nombre minimum d'attente après avoir choisi un véhicule.

`max_sleep_per_select `  Cette valeur définis le nombre maximum d'attente après avoir choisi un véhicule.

`shutdown_after_seconds ` - Cette valeur définis le nombre de secondes avant que le bot s'éteigne (0 ignorera le paramètre).

`min_transport_check_interval ` - Cette valeur définis le nombre minumum de secondes avant de regarder a nouveau si il y'a un patient ou un prisonnier a transporter.

`max_transport_check_interval ` - Comme au dessus, sauf que c'est le nombre maximum de secondes.

`anti_stuck_seconds ` - Cette valeur définis le nombre de secondes ou le bot n'a déployé aucune unité pour qu'il décides de rappeler toutes les unités.

`messages_occurance_min ` - Cette valeur définis le minimum de temps avant que le bot envoie un message.

`messages_occurance_max `  - Cette valeur définis le maximum de temps avant que le bot envoie un message.

`auto_share_missing ` - Mettre cette option sur "true" dira au bot de partager toutes les missions avec votre alliance lorsque il vous manque des unités

`share_all ` - Mettre cette option sur "true" dira au bot de partager toutes les missions a votre alliance, c'est toujours mieux de partager non ?
.
`min_share_credit ` - Cette valeur définis la somme minimum de crédits pour que la mission sois partagée.

`max_share_credit `  - Cette valeur définis la somme maximum de crédits pour que la mission sois partagée.

`overwrite_alliance_despatch` - Mettez cette option sur "true" si vous voulez que le bot déploies qu'une seule unité pour les missions d'alliance (l'id du véhicule et la quantité dans les options en dessous).

`alliance_default_vehicle_id ` - L'id du véhicule que vous souhaitez déployer (les id doivent être entre crochets et séparé par des virgules).

`alliance_default_vehicle_amount ` - Cette valeur définis la quantité de véhicule que vous souhaitez déployer a chaque mission d'alliance.

`share_own_send_1 ` - Mettez cette option sur "true" si vous souhaitez que vos missions sois partagées et envoyées avec un seul véhicule.

`share_own_min_credits `- Cette valeur définis la quantité minimum de crédits que vous voudrez partager avec votre alliance.

`share_own_max_credits ` - Cette valeur définis la quantité maximum de crédits que vous voulez partager avec votre alliance.

`share_own_despatch_ambulances `- Mettez cette option sur "true" si vous souhaitez déployer des ambulances et partager la mission avec votre alliance.

`additional_units_enabled ` - Mettez cette option sur "true" si vous souhaitez envoyer plus d'unités si la quantité de patients est plus grande que spécifié en dessous.

`additional_unit_on_qty ` - Cette valeur définis la quantité de patients requise pour que vous ayez besoin d'envoyer des unités supplémentaires.

`addtional_unit_id ` - Cette valeur définis l'id des unités que vous voulez déployer (les id doivent être entre crochets et séparé par des virgules).

`elapsed_time_send_despatch ` = Cette valeur définis le nombre de secondes qui doivent avoir été passées après avoir partagé la mission.

`socket_port ` - Ceci est le port par lequel le contrôle par serveur enverra un paquet afin de contrôler votre bot a distance via le site internet.

`enable_scheduler` - Mettez cette valeur sur "true" si vous voulez que le bot s'allume ou s'éteigne a des heures précises selon l'heure définie par votre système.

`on_time ` - Définissez ici l'heure à laquelle vous voulez que votre bot s'allume, Le format doit être en 24h (ex : 09:00).

`off_time ` - Définissez ici l'heure à laquelle vous voulez que votre bot s'éteigne, Le format doit être en 24h (ex : 21:00).

`webhook_url` - Entrez ici l'url de votre webhook Discord afin que le bot envoie automatiquement des alertes a propos de ses opérations (Missions déployées, unités manquantes etc.).

`auto_update_missions ` - Mettez cette option sur "true" si vous voulez que le bot ajoute automatiquement les nouvelles missions au fichier json.

`auto_update_link_files ` - Mettez cette option sur "true" si vous voulez que le bot ajoute automatiquement les nouveaux véhicules a votre fichier .links/missing, sans rien supprimer.

`auto_update_bot ` - Mettez cette option sur "true" si vous voulez que le bot se mettes a jour automatiquement quand une nouvelle version est publiée.

### Structure des fichiers
Le bot suis une structure des fichiers plutôt simple, Les fichiers principaux du bot seront toujours a la racine. Tout ce qui aura un rapport en terme d'opérations pourra être trouvé dans le fichier `json`.

### Missions
Vous pourrez trouver les missions dans le fichier json, elles sont classées par régions et ensuite dans le fichier missions correspondant a votre région. Les missions sont entièrement configurables par le joueur. Le bot suivra a la lettre n'importe quelle mission éditée.