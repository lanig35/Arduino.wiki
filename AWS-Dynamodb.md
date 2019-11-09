### AWS Dynamodb local
* **lancement**: java -Djava.library.path=./DynamoDBLocal_lib -jar DynamoDBLocal.jar -sharedDb
* **vérification**: aws dynamodb list-tables --endpoint-url http://localhost:8000
> option _-port_ pour changer le port d'écoute  
> option _-sharedDb_ les données sont écrites dans **shared-local-instance.db**  
> option _-inMemory_ les données sont conservées en mémoire et perdues d'un lancement à l'autre
***
