# mini-api

TP Docker - Mini API Flask

C'est quoi ce TP

Le but c'était de créer un Dockerfile pour faire tourner une petite API Flask dans un conteneur Docker, et de faire tout le cycle : construire l'image, la lancer, tester que ça marche, aller voir dedans, et tout nettoyer à la fin.

Mes fichiers:
mini-api/
├── app.py
├── requirements.txt
└── Dockerfile

Mon Dockerfile:
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]

Petite explication:
- je pars de l'image python:3.12-slim, c'est une version light de Python
- je me place dans /app avec WORKDIR
- je copie d'abord requirements.txt toute seule, AVANT le reste du code, parce que c'est ce qui est demandé pour profiter du cache (j'ai compris pourquoi à l'étape 7, voir plus bas ça vaut le coup)
- j'installe les dépendances (donc Flask)
- ensuite je copie tout le reste du code
- j'expose le port 5000
- et au démarrage ça lance python app.py

Ce que j'ai fait, étape par étape:
1. Build de l'image: Ça a mis 29 secondes, je pense que c'est surtout à cause du téléchargement de l'image de base et de l'install de Flask.
2. Lancer le conteneur:
PS> docker run -d -p 5000:5000 --name api mini-api:1.0
97e384948500bb42f3160717420fb77e771afb28d1a2b3f8149c022c4cdc4a09
Ça m'a renvoyé un gros ID, c'est l'identifiant du conteneur qui vient d'être créé. Le -d c'est pour que ça tourne en arrière-plan (sinon ça bloque le terminal).

3. Vérifier que ça tourne:
   PS> docker ps
CONTAINER ID   IMAGE          COMMAND           STATUS          PORTS                    NAMES
97e384948500   mini-api:1.0   "python app.py"   Up 23 seconds   0.0.0.0:5000->5000/tcp   api

Mon conteneur api est bien là avec le statut "Up", donc ça veut dire qu'il tourne et qu'il a pas crash direct.

4. Tester l'API avec curl :Ça a marché, code 200 et j'ai bien reçu mon petit JSON. Ce qui est intéressant c'est que le "hostname" qu'on voit c'est pas le nom de mon PC, c'est l'ID du conteneur (97e384948500, pareil que dans le docker ps juste au-dessus). Ça montre bien que le code tourne dans un truc à part, isolé de ma machine. 

5. Regarder les logs: On voit que le serveur Flask a bien démarré, et on voit aussi ma requête curl de tout à l'heure qui apparaît dans les logs avec le code 200.

   
6.Aller voir dans le conteneur: 
PS> docker exec -it api bash
root@97e384948500:/app# ls /app
Dockerfile  app.py  requirements.txt
Là je suis rentrée "dedans" le conteneur, et avec ls /app je vois bien mes fichiers, ils sont là.
*Par contre là j'ai fait une bêtise, j'ai tapé docker build alors que j'étais encore dans le conteneur :
root@97e384948500:/app# docker build -t mini-api:1.0 .
bash: docker: command not found

7. Modifier le code et rebuild: J'ai changé un truc dans app.py, et j'ai relancé le build, cette fois bien depuis PowerShell :
   PS> docker build -t mini-api:1.0 .
[+] Building 1.7s (10/10) FINISHED
 => CACHED [2/5] WORKDIR /app
 => CACHED [3/5] COPY requirements.txt .
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt
 => [5/5] COPY . .

--> Ce que j'ai remarqué (c'est le truc important du TP je pense) : le premier build avait pris 29 secondes, et là ça a mis 1,7 seconde, genre super rapide. En regardant de plus près je vois que Docker a marqué "CACHED" sur le WORKDIR, le COPY requirements.txt et le pip install. Ça veut dire qu'il a pas eu besoin de refaire ces étapes parce que je n'ai pas touché à requirements.txt. Seule la dernière étape (COPY . .) a été refaite, parce que c'est là que se trouve le fichier que j'ai modifié (app.py).
Du coup je comprends maintenant pourquoi dans le Dockerfile on nous demandait de mettre COPY requirements.txt AVANT le reste : si on avait tout copié d'un coup, à chaque fois que je change une ligne dans mon code, Docker aurait dû réinstaller Flask à chaque fois, alors que là il le fait qu'une seule fois et garde ça en mémoire.

8. Nettoyer:
   PS> docker stop api
api
PS> docker rm api
PS> docker rmi mini-api:1.0

 J'ai arrêté le conteneur, je l'ai supprimé, et j'ai aussi supprimé l'image. Après ça si je fais docker ps -a ou docker images y'a plus rien, tout est propre comme si j'avais rien fait.
