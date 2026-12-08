# TP10 - Bilan
Parcours mobile : React Native (Expo SDK 58)    Appareil : navigateur (localhost:8081)

## Contrat (etape 3)
POST /v1/predict, en-tete X-API-Key. Adresse du poste relevee : 10.22.40.94 (Wi-Fi), API joignable : 200 OK.
| Champ envoye | Type | Bornes |   | Champ renvoye | Type |
|--------------|------|--------|---|---------------|------|
| montant | float | > 0 et <= 1 000 000 | | fraude | bool |
| anciennete | int | 0 a 600 | | probabilite | float |
| freq_24h | int | 0 a 500 | | version_modele | str |
| nuit | int | 0 ou 1 | | id_requete | str |

Codes : 200 prediction reussie ; 401 cle d'API absente ou invalide ; 422 donnees hors bornes ou champ inconnu ; 429 plus de 60 requetes par minute et par cle.

## Flask et Django (etapes 4 a 9)
| Test | Flask v1 | Flask v2 | Django |
|---------------------------|----------|----------|--------|
| Mme Benali | Fraude probable, 0.8899 | Fraude probable, 0.8899 | Fraude probable, 0,8899 (ref 3ea2d9cd) |
| montant = -5 | Transaction normale, 0.0011 (absurde) | Valeur hors bornes : montant | Assurez-vous que cette valeur est superieure ou egale a 0.01. |
| API arretee | (sans objet) | (sans objet) | Service de prediction indisponible, reessayez plus tard. |

## Plan de tests (etape 17)
| # | Test | Message attendu | Obtenu | Capture |
|---|-----------------------|-----------------------------------------|--------|---------|
| 1 | Mme Benali | verdict, 0.8899, version, reference | Fraude probable, 0.8899, modele 1.0.0, ref 6db51f19 | oui |
| 2 | montant = -5 | Donnees saisies invalides. | Donnees saisies invalides. | oui |
| 3 | mauvaise cle | Application non autorisee. | Application non autorisee. | oui |
| 4 | conteneur arrete | Pas de connexion / Service indisponible | Pas de connexion au service. (mobile) ; Service de prediction indisponible, reessayez plus tard. (Django) | oui |
| 5 | API muette | Le service ne repond pas, reessayez. | Le service ne repond pas, reessayez. (apres environ 8 s, bouton grise) | oui |
| 6 | sans CORS (web) | Pas de connexion au service. | Pas de connexion au service. ; console : blocked by CORS policy | oui |
| 7 | Django, montant -5 | refuse, aucune ligne dans le journal | refuse par le formulaire, aucune ligne dans le journal | oui |
| 8 | mode avion (tel.) | Pas de connexion au service. | non realise (pas de telephone) | non |

Remarque test 6 : le journal du conteneur sans CORS affiche "origines web autorisees (CORS) : AUCUNE". La pre-verification OPTIONS (400) n'apparait pas dans ce journal car le navigateur avait mis la permission en cache ; le POST est arrive a l'API (200) mais le navigateur a refuse de transmettre la reponse a la page.

## Trace (etape 16)
Reference application : 6db51f19    Reference Django : 6f8728a1
Lignes du journal : "prediction id=6db51f19 version=1.0.0 proba=0.8899 duree_ms=71.7" et "prediction id=6f8728a1 version=1.0.0 proba=0.8899 duree_ms=76.5"
