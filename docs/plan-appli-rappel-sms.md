# Plan de réalisation – Appli mobile de rappel SMS de RDV

19 décembre 2026

## Résumé et objectifs

Recommandation : une appli **Expo (React Native, TypeScript)** connectée à l’API du partenaire en **OAuth 2.0**. Elle envoie **deux SMS par RDV depuis la SIM du téléphone** : une confirmation le soir de la prise de RDV à 19 h, puis un rappel la veille du RDV à 8 h. L’envoi automatique depuis la SIM n’est possible que sur **Android** : l’appli est installée en APK, hors Play Store. Un MVP est réalisable en **8 à 9 semaines** avec 1 à 2 développeurs.

Périmètre du MVP :

1. L’utilisateur se connecte avec le compte fourni par le partenaire (OAuth 2.0).
2. L’appli lit l’API du partenaire et récupère ses RDV : numéro, date, heure, lieu, type de SMS (confirmation ou rappel).
3. Une file de traitement planifie chaque SMS à son heure : confirmation à 19 h le jour de la prise de RDV, rappel à 8 h la veille du RDV.
4. Les SMS partent de la SIM du téléphone ; l’appli affiche leur statut (planifié, envoyé, échec).

## Technologie recommandée : Expo (React Native)

Expo donne un seul code TypeScript pour Android et iOS, et produit l’APK Android dans le cloud (EAS Build). L’envoi des SMS passe par un petit module natif en Kotlin, intégré via l’API Expo Modules. Si iOS est définitivement écarté, une appli 100 % Kotlin est aussi un bon choix.

| Critère | Expo / React Native | Flutter | Natif Kotlin (Android seul) |
| --- | --- | --- | --- |
| Android et iOS avec un seul code | Oui (\~95 %) | Oui (\~95 %) | Non, Android seul |
| Langage | TypeScript | Dart | Kotlin |
| Module natif d’envoi SMS | Expo Module en Kotlin | Plugin Dart + Kotlin | Direct |
| Génération de l’APK | EAS Build (cloud) | Local ou Codemagic | Local ou CI |
| Mises à jour sans réinstaller l’APK | Oui (EAS Update) | Non (Shorebird, payant) | Non |
| Vivier de développeurs | Très large | Large | Large |

### Distribution : une appli installée, pas une appli hébergée

L’appli est installée sur le téléphone ; rien n’est hébergé de notre côté.

- **Android** : un APK signé, produit par EAS Build. Il est installé directement (lien de téléchargement, autoriser les sources inconnues) ou poussé par un MDM sur une flotte de téléphones. Le Play Store public n’est pas possible : Google y refuse la permission d’envoi de SMS (`SEND_SMS`) aux applis qui ne sont pas l’appli SMS par défaut.
- **iOS** : publication possible (TestFlight ou App Store) pour consulter les RDV, mais iOS ne permet pas l’envoi automatique de SMS (voir plus bas).
- **Mises à jour** : le code JavaScript se met à jour à distance (EAS Update) ; un changement du module natif demande un nouvel APK.

Briques retenues :

- **Expo SDK** (dernière version stable) en *development build*, **Expo Router**, **TypeScript** strict.
- **expo-auth-session** pour la connexion OAuth 2.0 avec PKCE.
- **expo-secure-store** pour les jetons (Keystore Android, Keychain iOS).
- **TanStack Query** pour les appels à l’API partenaire.
- **expo-sqlite** + **Drizzle ORM** pour la file de traitement locale.
- **Module natif Kotlin** : `SmsManager` pour l’envoi, `AlarmManager` (alarmes exactes) pour déclencher les envois à 19 h et 8 h, `WorkManager` pour la synchro périodique.
- **expo-notifications** pour alerter en cas d’échec, **Sentry** pour les erreurs.

## Architecture

```mermaid
flowchart LR
    API["API partenaire<br/>Serveur OAuth 2.0<br/>GET /v1/appointments<br/>Filtre par utilisateur"]
    subgraph TEL["Téléphone Android (APK)"]
        TOK["Jetons OAuth<br/>Keystore Android"]
        SYNC["Synchro des RDV<br/>WorkManager, ~1 h"]
        Q["File SQLite<br/>Confirmation : 19 h<br/>Rappel : 8 h la veille"]
        SMS["Module SMS natif<br/>AlarmManager + SmsManager"]
    end
    OP["Réseau opérateur<br/>Forfait SMS illimité"]
    DEST["Destinataires<br/>2 SMS par RDV"]
    API -- RDV --> TEL
    SMS -- SIM --> OP
    OP -- SMS --> DEST
```

*Les SMS partent de la SIM du téléphone Android.*

L’appli lit les RDV avec son jeton OAuth et construit la file des SMS. À 19 h et à 8 h, une alarme déclenche le module natif, qui envoie les SMS depuis la SIM du téléphone. Aucun serveur intermédiaire n’est nécessaire.

## Point critique : envoyer depuis la SIM du téléphone

L’envoi automatique depuis la SIM fonctionne sur Android, pas sur iOS. Le téléphone qui envoie les SMS doit donc être un Android, idéalement dédié à cet usage.

|  | Android | iOS |
| --- | --- | --- |
| Envoi sans action de l’utilisateur | Oui, avec la permission `SEND_SMS` | Non : fenêtre Messages pré-remplie, un tap par SMS |
| Envoi à heure fixe (19 h, 8 h) | Oui, alarme exacte (`AlarmManager`) | Non |
| Distribution | APK hors Play Store, ou MDM | App Store / TestFlight |
| Usage dans ce projet | Téléphone émetteur | Consultation des RDV uniquement |

Conditions à respecter sur le téléphone Android :

- **Allumé et couvert par le réseau** à 19 h et à 8 h ; sinon les SMS partent au retour du réseau, en retard.
- **Appli exclue de l’optimisation de batterie**, sinon certains fabricants (Xiaomi, Huawei, Samsung) bloquent les alarmes.
- **Permissions** : `SEND_SMS`, `SCHEDULE_EXACT_ALARM` (ou `USE_EXACT_ALARM`), `RECEIVE_BOOT_COMPLETED` pour reposer les alarmes après un redémarrage.
- **Limite Android** : au-delà d’environ 30 SMS en 30 minutes, Android demande une confirmation manuelle. Sur un téléphone dédié, ce seuil se relève par ADB ; sinon, il faut étaler les envois.
- **Forfait** : SMS illimités. Les forfaits grand public interdisent souvent l’envoi automatisé ou commercial ; vérifier les conditions de l’opérateur ou prendre une offre professionnelle.
- **SMS longs** : au-delà de 160 caractères, envoi en plusieurs parties (`sendMultipartTextMessage`).

## Authentification : OAuth 2.0 avec PKCE

L’appli se connecte au serveur d’autorisation du partenaire avec le flux *Authorization Code + PKCE*, la norme pour les applis mobiles. Elle obtient un jeton d’accès court et un jeton de rafraîchissement. L’API ne renvoie que les données de l’utilisateur identifié par le jeton.

### Ce que fournit le partenaire

- Un serveur d’autorisation OAuth 2.0 / OpenID Connect : le sien, ou un produit du marché (Keycloak, Auth0, Microsoft Entra ID).
- Un `client_id` pour l’appli (client public, sans secret) et l’URL de retour `rdvsms://auth`.
- Un compte par utilisateur (identifiant et mot de passe, ou SSO). C’est ce compte, et non un token à copier, que le partenaire remet à l’utilisateur.

### Déroulé de la connexion

1. L’utilisateur appuie sur « Se connecter » ; l’appli ouvre la page de connexion du partenaire dans le navigateur système.
2. Il saisit ses identifiants et accepte le scope `appointments:read`.
3. Le partenaire renvoie un code à l’appli, qui l’échange, avec la preuve PKCE, contre :
   - un **jeton d’accès** (JWT, 15 minutes) ;
   - un **jeton de rafraîchissement** (rotation à chaque usage, durée 90 jours par exemple).
4. Les deux jetons sont stockés dans le Keystore Android (expo-secure-store).
5. Chaque appel envoie `Authorization: Bearer <jeton d'accès>` en HTTPS. L’API vérifie la signature, l’expiration, l’audience et le scope.
6. Le jeton d’accès est renouvelé automatiquement, y compris lors des synchros en arrière-plan.
7. Si le jeton de rafraîchissement expire ou est révoqué, l’appli notifie l’utilisateur pour qu’il se reconnecte. Les SMS déjà planifiés partent quand même.

### Isolation des données

L’API filtre chaque requête sur l’utilisateur porté par le jeton (`sub`), jamais d’après un paramètre envoyé par l’appli : `WHERE owner_id = :sub`. Une base PostgreSQL avec Row-Level Security l’impose même en cas d’oubli dans le code. Un RDV d’un autre utilisateur répond 404, pas 403.

## Contrat d’API attendu du partenaire

Deux endpoints métier en lecture seule, plus les endpoints OAuth standard. L’appli ne renvoie rien au partenaire. Ce contrat est à valider avec lui en phase 0.

| Méthode et chemin | Rôle | Scope |
| --- | --- | --- |
| `GET /oauth/authorize`, `POST /oauth/token`, `POST /oauth/revoke` | Connexion, renouvellement et révocation des jetons | — |
| `GET /v1/me` | Afficher l’utilisateur connecté | `openid` |
| `GET /v1/appointments?from=&to=&updated_since=&cursor=` | Lister les SMS à envoyer pour les RDV de l’utilisateur, paginés, synchro incrémentale | `appointments:read` |

Exemple d’élément renvoyé :

```json
{
  "id": "apt_01JF8K2M",
  "type": "confirmation",
  "phone": "+33612345678",
  "starts_at": "2027-01-14T09:30:00+01:00",
  "booked_at": "2027-01-08T15:42:00+01:00",
  "timezone": "Europe/Paris",
  "location": { "name": "Cabinet Dupont", "address": "12 rue de la Paix, 75002 Paris" },
  "status": "confirmed",
  "updated_at": "2027-01-08T15:42:00Z"
}
```

Règles : `type` vaut `confirmation` ou `rappel` ; `booked_at` (date de prise du RDV) fixe le jour de la confirmation ; numéros au format E.164 ; dates en ISO 8601 avec fuseau ; `status = cancelled` annule les SMS pas encore partis ; codes 401 (jeton invalide), 404 (hors périmètre), 429 (trop de requêtes, avec `Retry-After`).

## File de traitement des SMS

Deux SMS par RDV : une **confirmation à 19 h le jour de la prise de RDV**, un **rappel à 8 h la veille du RDV**. La file vit dans une base SQLite locale, avec une clé unique (RDV, type) qui empêche tout doublon.

| SMS | Heure d’envoi | Cas particulier |
| --- | --- | --- |
| Confirmation | 19 h le jour de `booked_at` | RDV pris après 19 h : envoi immédiat jusqu’à 21 h, sinon le lendemain à 8 h (à valider) |
| Rappel | 8 h la veille de `starts_at` | RDV pris la veille ou le jour même : rappel supprimé, la confirmation suffit |

| Statut | Signification | Passe à |
| --- | --- | --- |
| `PENDING` | Créé à la synchro | `SCHEDULED`, `CANCELLED` |
| `SCHEDULED` | Alarme posée pour l’heure d’envoi | `SENDING`, `CANCELLED` |
| `SENDING` | Remis à `SmsManager` | `SENT`, `FAILED` |
| `SENT` | Accusé d’envoi Android ; `DELIVERED` si l’accusé de réception opérateur arrive | `DELIVERED` |
| `FAILED` | Pas de réseau, numéro invalide… | `SCHEDULED` (nouvel essai), `DEAD` |
| `DEAD` | 3 essais ratés : notification à l’utilisateur | — |
| `CANCELLED` | RDV annulé ou déplacé | — |

Règles de traitement :

- **Synchro** : à l’ouverture de l’appli, sur « tirer pour rafraîchir », et toutes les 30 à 60 minutes en arrière-plan (WorkManager), plus une synchro forcée à 18 h 45 et 7 h 45 juste avant les envois.
- **Envoi** : une alarme exacte réveille l’appli à 19 h et à 8 h ; le module natif envoie les SMS dus, espacés de quelques secondes.
- **RDV modifié** (`updated_at` plus récent) : SMS non envoyés annulés, puis recréés avec les nouvelles infos.
- **Retry** : nouvel essai à +5 min, +15 min, +30 min ; jamais après 21 h, ni pour un RDV déjà passé.
- **Redémarrage** du téléphone : les alarmes sont reposées au démarrage.

Modèles de SMS (160 caractères max, alphabet GSM-7 : é, è, à, ù passent ; ê, â, î, ô font passer le SMS à 70 caractères) :

```
Confirmation : votre RDV est pris le jeu. 14/01 à 09h30, Cabinet Dupont, 12 rue de la Paix Paris 2e. Indisponible ? Appelez le 01 23 45 67 89
```

```
Rappel : RDV demain jeu. 14/01 à 09h30, Cabinet Dupont, 12 rue de la Paix Paris 2e. Indisponible ? Appelez le 01 23 45 67 89
```

## Sécurité et RGPD

Les numéros de téléphone et les RDV sont des données personnelles ; selon l’activité (santé), ils peuvent être sensibles. Ici, elles ne quittent que le serveur du partenaire et le téléphone : le principe est d’en garder le moins possible, le moins longtemps possible.

- **Transport** : HTTPS uniquement (TLS 1.2+), épinglage du certificat de l’API partenaire en option.
- **Téléphone** : code de verrouillage obligatoire, chiffrement Android actif ; jetons dans le Keystore ; base SQLite chiffrée (SQLCipher) ; téléphone dédié géré par MDM de préférence (effacement à distance en cas de perte).
- **Purge** : un SMS envoyé est effacé de la file après 30 jours ; les RDV passés sont supprimés à chaque synchro. L’appli SMS du téléphone garde aussi une copie des messages envoyés : la vider régulièrement.
- **Contenu du SMS** : date, heure, lieu, rien sur la nature du RDV (pas de « consultation de cardiologie »).
- **Base légale** : une confirmation ou un rappel de RDV est un message de service, pas de la prospection ; pas de consentement marketing requis, mais information des personnes recommandée.
- **Si données de santé** : l’API du partenaire doit être hébergée chez un hébergeur certifié HDS ; à confirmer en phase 0.
- **Appli** : pas de journal contenant des numéros, Sentry configuré pour masquer les données personnelles, revue OWASP MASVS avant mise en production.

## Plan de réalisation

Six phases, soit environ 9 semaines jusqu’à la diffusion de l’APK. Les phases 2 et 3 peuvent se chevaucher avec deux développeurs.

| Phase | Semaines | Livrables | Critère de fin |
| --- | --- | --- | --- |
| 0. Cadrage | S1 | Contrat d’API et OAuth validés, choix du téléphone et du forfait, analyse RGPD / HDS, maquettes des 4 écrans | Contrat signé par le partenaire |
| 1. Socle et connexion | S2 | Projet Expo, EAS Build (APK), connexion OAuth 2.0 + PKCE, stockage des jetons | Connexion OK sur le téléphone Android cible |
| 2. Synchro des RDV | S3-S4 | Client API, pagination, synchro incrémentale, base SQLite, liste des RDV et des SMS prévus | 500 RDV synchronisés sans doublon |
| 3. Module SMS natif | S3-S5 | Module Kotlin : `SmsManager`, accusés d’envoi et de réception, alarmes exactes, reprise après redémarrage | SMS réel reçu à l’heure prévue, téléphone en veille |
| 4. File de traitement | S5-S7 | Règles 19 h / 8 h, cas particuliers, retry, annulation et report, notifications d’échec | Tests de bout en bout verts, cas d’annulation inclus |
| 5. Durcissement et pilote | S8-S9 | Chiffrement SQLite, Sentry, revue sécurité MASVS, test de 2 semaines sur le téléphone réel, diffusion de l’APK (lien ou MDM) | Zéro SMS manqué pendant le pilote |

## Risques et questions ouvertes

| Risque | Impact | Parade |
| --- | --- | --- |
| Téléphone éteint, sans réseau ou perdu | SMS en retard ou non envoyés | Téléphone dédié sur secteur, alerte si aucune synchro depuis 2 h, téléphone de secours |
| Optimisation de batterie du fabricant | Alarmes de 19 h / 8 h ignorées | Exclusion de l’optimisation, modèle de téléphone validé en pilote |
| Plafond Android de \~30 SMS en 30 min | Envois bloqués en attente de confirmation | Seuil relevé par ADB sur le téléphone dédié, ou envois étalés |
| Conditions du forfait opérateur | Ligne suspendue pour usage automatisé | Offre professionnelle, volume vérifié en phase 0 |
| Jeton de rafraîchissement expiré | Plus de synchro, nouveaux RDV non traités | Notification de reconnexion, durée de vie adaptée |
| Données de santé | Obligation HDS côté partenaire | Qualifier en phase 0 |

Questions à trancher :

- [ ] Volume attendu : combien de SMS par jour au pic de 19 h et de 8 h ?
- [ ] Un seul téléphone émetteur, ou un par utilisateur ?
- [ ] Faut-il une version iOS, même sans envoi automatique ?
- [ ] Le partenaire dispose-t-il déjà d’un serveur OAuth 2.0 / OpenID Connect ?
- [ ] RDV pris après 19 h : confirmation immédiate jusqu’à 21 h, ou le lendemain matin ?
- [ ] Les RDV concernent-ils la santé (HDS) ?
