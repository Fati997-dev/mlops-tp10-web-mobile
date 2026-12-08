# TP10 - Projet fraude : modele + API REST + applications web et mobile

## API (dossier api/, port 8000)
    cd api
    uvicorn api.main:app --host 0.0.0.0 --port 8000 --env-file .env
ou dans un conteneur :
    docker build -t fraude-api:tp10 api
    docker run -d --name fraude-tp10 -p 8000:8000 --env-file api/.env fraude-api:tp10
Le modele api/models/model.pkl n'est pas dans le depot : le copier depuis tp9-api/models
(foret 300/12 du TP02, Mme Benali -> 0.8899).
Le fichier api/.env (non commite) contient API_KEY et ORIGINES_WEB : les pages web
autorisees a appeler l'API, separees par des virgules (8081 Expo, 8082 Flutter web).
Apres toute modification de .env : redemarrer l'API. Verification : python verifier_cors.py

## Applications web (depuis ce dossier)
    Flask (modele dans le site) : flask --app web_flask/app run --port 5001
    Django (appelle l'API)      : cd web_django ; python manage.py migrate
                                  python manage.py runserver 8080
    Historique Django           : http://localhost:8080/admin/ (python manage.py createsuperuser)

## Application mobile
Parcours choisi : React Native (app_mobile/)
Adresse et cle de l'API : src/config.js
    React Native : cd app_mobile ; npm install ; npm run web (port 8081, ou npx expo start + Expo Go)

## Contrat
POST /v1/predict, en-tete X-API-Key
envoi   : {montant, anciennete, freq_24h, nuit}
reponse : {fraude, probabilite, version_modele, id_requete}
Test : Mme Benali (1800, 30, 4, 1) -> probabilite 0.8899

## Ports
8000 API   5001 Flask   8080 Django   8081 Expo web   8082 Flutter web   8998 serveur muet
