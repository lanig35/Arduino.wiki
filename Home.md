### AWS Dynamodb local
* **lancement**: java -Djava.library.path=./DynamoDBLocal_lib -jar DynamoDBLocal.jar -sharedDb
* **vérification**: aws dynamodb list-tables --endpoint-url http://localhost:8000
> option _-port_ pour changer le port d'écoute  
> option _-sharedDb_ les données sont écrites dans **shared-local-instance.db**  
> option _-inMemory_ les données sont conservées en mémoire et perdues d'un lancement à l'autre
***
### Arduino CLI
`$ arduino-cli core update-index` - permet de mettre à jour la base des cartes  

`$ arduino-cli board list` - Liste les cartes et permet de récupérer le **FQBN**(arduino:avr:uno)  

`$ arduino-cli core install arduino:avr:uno` - installe les "drivers" de carte  
`$ arduino-cli core list`  

`$ arduino-cli sketch new blink` - création d'un croquis  
`$ arduino-cli compile --fqbn arduino:avr:uno blink` - compilation d'un croquis  
`$ arduino-cli upload -p COM3 --fqbn arduino:avr:uno blink`- téléchargement d'un croquis  

`$ arduino-cli lib search|install` - gestion des librairies  
***
### JQ
* supprimer les guillemets: `jq -r`
* sélectionner des items dans un tableau: jq -C '.[].fields | select (.country=="France")'