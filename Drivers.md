## Liste
Ci dessous, une liste de tous les drivers qui *pourraient* être pris en charge par Onitu, avec des détails sur leur protocole, des liens vers la doc, etc…

Les informations dont nous avons besoin sont :
* L'utilité du Driver
* Le(s) protocole(s)
* Range download : Est-ce qu'il est possible de télécharger seulement du byte X au byte Y d'un fichier.
* Range upload : Même chose, mais pour l'upload.
* Watching : Est-ce qu'il est possible d'être notifié, de quelque façon que ce soit, d'un changement dans les fichiers. Si la solution nécessite une mise en place particulière (exemple : récupérer le hash de tous les fichiers régulièrement), le préciser. Le but est détecter les changements en utilisant le moins de ressources possible.

#### Local storage
Driver indispensable.
* Range download : Oui
* Range upload : Oui
* Watching : [Oui](https://github.com/seb-m/pyinotify)

### Services tiers de stockage généralistes
#### Dropbox
Driver indispensable.
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : [Oui](https://www.dropbox.com/developers/core/docs#delta)

#### Amazon S3
Driver indispensable.
* [API HTTP](http://docs.aws.amazon.com/AmazonS3/latest/API/APIRest.html)
* Range download : [Oui](http://docs.aws.amazon.com/AmazonS3/latest/API/RESTObjectGET.html#ExampleGetRangeRequestHeaders)
* Range upload : [Oui](http://docs.aws.amazon.com/AmazonS3/latest/dev/mpuoverview.html)
* Watching : [Non](http://stackoverflow.com/questions/8674561/get-notified-when-user-uploads-to-an-s3-bucket

#### Google Drive
Driver indispensable.
* [API HTTP](https://developers.google.com/drive/v2/reference)
* Range download : [Oui](https://developers.google.com/drive/manage-downloads?hl=en#partial_download)
* Range upload : [Peut-être](https://developers.google.com/drive/manage-uploads) (à confirmer)
* Watching : [Oui](https://developers.google.com/drive/v2/reference/changes/watch)

#### Apple iCloud
Driver utile, mais impossible pour le moment.
* Pas d'API publique
* Range download : N/A
* Range upload : N/A
* Watching : N/A

#### Microsoft SkyDrive
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?

#### Box
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?

#### Bitcasa
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?

#### Spyderoak
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?

#### Mega
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?

#### Amazon Glacier
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?


### Services open-sources de stockage généralistes
#### UbuntuONE
TODO
* [API HTTP](http://google.com)
* Range download : ?
* Range upload : ?
* Watching : ?

#### OwnCloud
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?


#### CozyCloud
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?

#### SparkleShare
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?

### Services tiers de stockage spécifique
#### Flickr
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?

#### GrooveShark
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?

#### Google Music
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?

### Protocoles standards d'échanges de fichiers
#### SSH
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?

#### BitTorrent
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?

#### (S)FTP
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?

#### WebDAV
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?

#### Newsgroups
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?


#### Freenet
TODO
* [API HTTP](https://www.dropbox.com/developers/core/docs)
* Range download : [Oui](https://www.dropbox.com/developers/core/docs#files-GET)
* Range upload : [Peut-être](https://www.dropbox.com/developers/core/docs#chunked-upload) (à confirmer)
* Watching : ?

## Réflexions
* Comment faire en sorte que ces drivers soient configurables depuis la webui ? Un unique fichier de configuration ?
* Au niveau de la sécurité, tous les drivers seront lancés depuis le même user que le serveur ? Pas d'isolation ? Quid des risques ?
* Un process par drivers ?
* Comment déployer ces drivers ?
* Une sorte de dépôt pour les drivers ? Si oui, un template nécessaire.