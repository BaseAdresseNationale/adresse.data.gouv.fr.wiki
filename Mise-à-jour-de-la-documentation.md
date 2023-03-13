### Upload de la doc sur le serveur "ban-1"
- Récupérer le fichier PDF à uploader
- Le renommer suivant la convention de nommage. Exemple : guide-mes-adresses-{version}.pdf
- Uploader le PDF sur le serveur ban-1:/mnt/data1/adresse-data/docs
- Mettre à jour le lien symbolique, le faire pointer vers ce nouveau fichier `ln -sf guide-mes-adresses-{version}.pdf guide-mes-adresses.pdf`

### Mettre à jour le front
- Mettre à jour la page "Ressource"