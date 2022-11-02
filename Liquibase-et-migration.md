# Prérequis 
 - Avoir fait un docker-compose up -d pour lancer postgresql .

 - Avoir installer JPA buddy dans intellij . 

 - En cas de première utilisation il est préférable de faire liquibase:dropAll afin d'éviter des conflits entre ce qui avait été crée habituellement via 
   le fichier main et ce qui vas l'être par la migration initiale que j'ai mis en place .
   pour ce faire cliquer sur l'onglet Maven tout à droite de intellij ,  cliquer sur le bouton execute maven goal : 

  ![step_12](https://user-images.githubusercontent.com/49430562/199615782-a6548483-2af0-4189-ab34-29246f7ec533.png)

   Puis executé un mvn liquibase:dropAll comme ci-dessous :  
  
   ![step_11](https://user-images.githubusercontent.com/49430562/199615884-9ba25528-b4d0-4f64-8b14-36a0eb1b4a25.png)

   en commençant à taper dans "Run Anything"  le debut la commande soit :  "mvn l" vous devriez voir la commande apparaître il suffit juste de cliquer et 
   confirmer l'action .


  - La dernière condition est d'avoir compilé l'application avec réussite une première fois afin que votre postgresql local soit à jours des migrations 
    présente dans le dossier migrations , à chaque compilation liquibase vérifie le dossier et compare avec ce qui est en base de donnée pour savoir si 
    une migration a déjà été exécuter ou non  .





# Etape 1

Faire une modification dans vos entités
 
![step_1](https://user-images.githubusercontent.com/49430562/199612880-7476ff50-74a8-4b15-8d99-1577a5dff93b.png)

# Etape 2 

Faite un clique droit sur le dossier migration afin d'ouvrir le menu contextuel => Glisser sur New => puis cliquer sur : Liquibase Diff Changelog

![step_2](https://user-images.githubusercontent.com/49430562/199613264-c2cca1c7-5d92-4218-a0ba-aecf93e06d57.png)

# Etape 3

Une fois le menu ouvert reproduire la configuration ci dessous : 

![step_3](https://user-images.githubusercontent.com/49430562/199613688-749fc05c-a3a1-434f-9f1c-6bf43a41f10f.png)


si vous n'avez pas de base de donnée local présente pour la partie target URL cliqué sur le bouton + de la partie de droite en dessous de "Select DB connections" et reproduire la configuration ci-dessous : 

![step_4](https://user-images.githubusercontent.com/49430562/199613966-f0f23092-8eea-4a6e-a725-b2c9fdb553d1.png)

# Etape 4 
Il faut configuré l'Ide pour produire des fichiers de migrations préformatter au niveau du nommage du fichier pour ce faire il faut cliquer sur la roue denté de la fenêtre du menu liquibase comme l'image ci-dessous: 

![step_5](https://user-images.githubusercontent.com/49430562/199614185-a476c746-57f8-41c4-9591-4e7c93f4cad5.png)


il faudra ensuite reproduire la configuration ci-dessous , en prenant soin de mettre vos initiales dans le nommage du fichier dans la configuration présenté le fichier commence par "migration_pk" , cela évitera d'avoir des doublons si on fait des migrations au même moment .


![step_6](https://user-images.githubusercontent.com/49430562/199614550-387a5a6c-9a02-4186-9e24-05d0c7647ad1.png)

# Etape 5 

Après avoir appuyé sur ok vous devriez voir la fenêtre suivante apparaître : 

![step_7](https://user-images.githubusercontent.com/49430562/199614736-0b0dc518-f1b7-4324-b467-36a7f2c4032e.png)

Après avoir appuyer sur ok vous devriez avoir un fichier de migration de crée dans le dossier migrations : 

![step_8](https://user-images.githubusercontent.com/49430562/199614807-9c2e4e62-5ba6-4a09-83af-2b782531b798.png)

le contenu devrais comporter divers informations tel que dans l'exemple ci-dessous : 

![step_9](https://user-images.githubusercontent.com/49430562/199614912-ee9026da-92f8-4654-b38f-68ef48ef840c.png)

En cas de tentative de création avec aucune modification vous devriez avoir une fenêtre tel que ci-dessous s'afficher : 

![step_10](https://user-images.githubusercontent.com/49430562/199614988-086416ca-9227-44be-bc19-1a37d7001f6c.png)


# Conclusion

Une fois vos migration crée et déployé via le CI/CD , elles seront ensuite exécuté côté kubernetes lors du rebuild et du lancement du fichier .jar.
Il n'y a rien à faire de plus une fois que votre développement en local est fait et que vous êtes sûre que vos migrations fonctionnent , il suffit juste de mergé et déclencher le CI/CD Staging ou Prod pour l'API .