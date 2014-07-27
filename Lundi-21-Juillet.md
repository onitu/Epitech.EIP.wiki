# Réunion hebdomadaire 21/07/20014
## Ordre du jour

* Point sur l'avancement des differentes taches
* Point sur le rendu forum EIP
* Preparation du suivi

## Compte rendu

* Alexandre :

Amazon s3: Peu d'avancement, ca marche. Beaucoup de tests.
Dropbox changement de philosophie. Creation d'une nouvelle appli (onitu-2) sur dropbox.
Changement sur les deltas (stock des deltas pour garder le curseur sur les changements)
	
Pour gerer l'effacement de fichiers sur les drivers, plan de mise en place d'une methode pour recuperer la liste des fichiers d'un dossier pour faire un diff entre la liste sauvegardee et la liste actuelle recuperee sur le service.

* Antoine:

Travail sur les clients.
Communication dans les deux sens entre les drivers et les clients.

* Maxime:

Quelques test qui ne passent pas, sur le delete de fichiers. Impossible de recuperer les info apres un delete. De temps en temps sur les tests, le dealer detecte des nouveaux fichiers sur GoogleDrive qui n'existent pas sur GoogleDrive. TEST_CRASH qui tourne en boucle sans arret, test qui attend que quelque chose se passe.

* Timothee:

Travail sur windows avance. Toujours quelques bugs. Probleme de detection de type de fichier (temporaire, Thumb...). Manque les deplacement et suppression de fichiers.

* Wapi:

Changements sur les regles (documentation des nouvelles regles). Va continuer a implementer les nouvelles regles et qu'elles soient toujours compatible avec les anciennes pour avoir un changement “smooth”.

* Yannick:

Merge move (ca marche) et travail sur les one shoot.

* Frank:

Travail sur l'interface web. Presentation du layout. Pas de communication avec onitu. Plan d'ajout des filtres aussi.

* Morgan:

Passage sur l'interface web.

### Suivi

Pas de rattrapage du TAF4, mais le prochain TA5 pesera dans la balance si il se passe sans encombre.

Penser a faire des tickets si des membres de groupes ne repondent pas.

Faire les deux langues pour le CDG. Review du ticket de changement, attention a la formulation.

## Répartition des taches

Changement de Morgan vers l'interface web

## Questions pour la prochaine réunion EIP

## Prochaine réunion

La prochaine reunion sera le mardi 21 juillet a 21h