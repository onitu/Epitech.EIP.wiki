# Réunion hebdomadaire 15/07/2014

# Ordre du jour
* Reprise des réunions
* Point sur l'avancement de chacun

# Compte rendu

Absents : Frank

## Reprise des réunions
* Après un an d'absence, et suite à l'échec de notre bilan final, nous avons décidé de réinstaurer les réunions hebdomadaires
* La majorité du groupe s'est mis d'accord pour choisir le **Mardi à 21h** comme créneau
* Il sera créé un thread de mails par réunion.
* Un rythme de présence d'au moins une fois sur deux est souhaité. En cas d'absence prévue, il faut prévenir sur le thread mail de la réunion en expliquant ce qu'on a fait, ce qu'on va faire et pourquoi on est pas là. Ce rythme sera un peu plus souple pendant les vacances

# Répartition des tâches

* Alexandre : a fini de migrer le driver S3 de boto vers tinys3. Driver fonctionnel mais ne passe plus tous les tests (des `TimeoutError` difficilement explicables). Il faut vérifier que le handler delete_file fonctionne. Si on arrive à fournir une démo fonctionnelle complète, le driver pourra être mergé après code review. Soulève le problème des dépendances des drivers.

* Antoine : "patauge" sur le client. Ça marche avec un seul client sans problème, essaye de gérer le multiclient, quelques problèmes au niveau des sockets, problème des requêtes du serveur vers le client. Problème de temps : travaille la journée dans la boîte où il fera son alternance.

* Louis : en train de regarder pour la supervision, avoir des infos sur les programmes qui tournent, lancer / stopper des driver. Doit reprendre le code de circus-ctl et l'adapter un peu. Part 10 jours en Turquie (retour le 29)

* Mathis : Driver pour Hubic. Tests sans Onitu, marche pas mal, sauf l'upload. Rencontre quelques difficultés d'intégration dans Onitu, à cause d'un code à générer depuis Onitu. Il faut essayer de s'inspirer de la solution pour google Drive.

* Maxime : A bossé sur Drive. Ça marche plutôt bien, a quelques petits problèmes sur les notifications serveur (a changé de système pour utiliser la nouvelle interface). Essaye de faire passer les tests. Si tout se passe bien on devrait avoir drive un peu après S3

* Morgan : Continue de travailler sur Dropbox. Les tests ne se lancent toujours pas. Va peut-être changer d'affectation

* Timothée : Tente de débroussailler la compilation de LevelDB sur Windows.

* Wannes : travaille sur l'implémentation de la mise à jour dynamique des règles. A besoin de feedback sur les nouvelles règles présentes sur [readthedocs](http://onitu.readthedocs.org/en/latest/configuration.html). Revenu lundi soir, mais a le temps de travailler sur le projet. Doit s'attaquer à OAuth.

* Yannick : A mergé l'API sur develop. Essaie de gérer le déplacement des fichiers et les upload avec un seul chunk (potentiels problèmes lorsqu'on mélange deux protocoles). À faire : virer la root car ce n'est pas pratique, pour gérer uniquement des dossiers sous forme de "points de montage"

# TODO

* Donner du feedback à Wannes sur les nouvelles règles sur [readthedocs](http://onitu.readthedocs.org/en/latest/configuration.html)

* Design des flyers : Magali et Yannick s'en occupent. Le slogan actuellement retenu en français est "Organisez vos données en toute simplicité". Il en faut un en anglais.

* Plan de com : Magali a également l'équivalent du plan de communication.

* Présentation Powerpoint : Il nous faut un Powerpoint d'environ 2 minutes à faire pour le Forum. Un ticket doit être ouvert pour faire le bilan de ce qu'on veut mettre dessus. Louis s'est proposé pour le faire (à confirmer)

# Questions / Remarques pour la prochaine réunion EIP

Les problèmes d'absence de Frank sont préoccupants. Nous en débattrons à la prochaine réunion et au prochain suivi. L'interface Web doit absolument commencer à connaître des avancements réguliers et significatifs.

# Prochaine réunion

Le Suivi Juillet étant Lundi prochain (Lundi 21 Juillet 22h15), **la prochaine réunion est exceptionnellement décalée ce même Lundi à 21h30**. Les prochaines réunions se tiendront normalement tous les Mardis à 21h.
