# Plan de réalisation – Appli mobile de rappel SMS de RDV

19 décembre 2026

## Résumé et objectifs

Recommandation : une appli **Expo (React Native, TypeScript)** unique pour Android et iOS, authentifiée par un **Personal Access Token** au format GitHub. L’appli **planifie** les SMS auprès d’une passerelle SMS plutôt que de les envoyer depuis la SIM du téléphone. Un MVP est réalisable en **8 à 10 semaines** avec 1 à 2 développeurs.

Périmètre du MVP :

1. L’utilisateur colle ou scanne (QR code) le token fourni par le partenaire.
2. L’appli lit l’API du partenaire et récupère ses RDV : numéro, date, heure, lieu.
3. Une file de traitement crée un rappel par RDV, avec planification, reprise sur erreur et sans doublon.
4. Les SMS partent à l’heure prévue ; l’appli affiche leur statut (planifié, envoyé, échec).
5. Le statut d’envoi est renvoyé à l’API du partenaire (optionnel mais recommandé).

Hors MVP : réponses des destinataires (confirmation ou annulation par SMS), multi-langue, tableau de bord web.

## Technologie recommandée : Expo (React Native)

Expo donne un seul code TypeScript pour Android et iOS, des builds cloud sans Mac (EAS Build) et des mises à jour à chaud (EAS Update). Flutter est une alternative valable ; le natif double le coût pour un gain nul ici.

| Critère | Expo / React Native | Flutter | Natif (Kotlin + Swift) |
| --- | --- | --- | --- |
| Code partagé Android / iOS | \~95 % | \~95 % | 0 % |
| Langage | TypeScript | Dart | Kotlin + Swift |
| Build iOS sans Mac | Oui (EAS Build) | Non (Codemagic possible) | Non |
| Mises à jour sans passer par les stores | Oui (EAS Update) | Non (Shorebird, payant) | Non |
| Module natif SMS Android si besoin | Expo Module en Kotlin | Plugin Dart + Kotlin | Direct |
| Vivier de développeurs | Très large (web + mobile) | Large | Deux profils |
| Coût relatif | 1× | 1× | \~2× |

Briques retenues :

- **Expo SDK** (dernière version stable), **Expo Router** pour la navigation, **TypeScript** strict.
- **TanStack Query** pour les appels à l’API partenaire (cache, retry, pagination).
- **expo-secure-store** pour le token (Keychain iOS, Keystore Android).
- **expo-sqlite** pour la file de traitement locale, avec **Drizzle ORM** pour le schéma et les migrations.
- **expo-background-task** pour la synchronisation périodique, **expo-notifications** pour alerter en cas d’échec.
- **expo-camera** pour scanner le token en QR code.
- **Sentry** pour les erreurs, **EAS Build / Submit** pour la publication sur les stores.
- Côté serveur (voir plus bas) : un petit relais **Azure Functions** ou équivalent en Node.js / TypeScript, pour garder la clé de la passerelle SMS hors de l’appli.

## Architecture

```mermaid
flowchart LR
    API["API partenaire<br/>Émet les tokens PAT<br/>GET /v1/appointments<br/>Filtre par utilisateur"]
    subgraph APP["Appli mobile (Expo)"]
        TOK["Token PAT<br/>Keychain / Keystore"]
        SYNC["Synchro des RDV<br/>À l'ouverture + ~1 h"]
        Q["File SQLite<br/>1 rappel par RDV<br/>Retry et annulation"]
    end
    RELAIS["Relais serveur<br/>Vérifie le PAT<br/>Garde la clé SMS"]
    GW["Passerelle SMS<br/>Envoi planifié (send_at)<br/>Webhooks de statut"]
    DEST["Destinataires<br/>SMS de rappel à J-1"]
    API -- RDV --> APP
    APP -- rappels --> RELAIS
    RELAIS -- envoi --> GW
    GW -- statut --> RELAIS
    GW -- SMS --> DEST
    RELAIS -- statut des rappels --> API
```

*Les SMS partent d'une passerelle planifiée, pas du téléphone.*

L’appli lit les RDV avec son token, construit la file de rappels et la transmet au relais. Le relais planifie chaque SMS chez la passerelle, puis renvoie les statuts au partenaire.

## Point critique : envoyer des SMS depuis un mobile

iOS interdit à une appli d’envoyer un SMS sans action de l’utilisateur, et Google Play réserve la permission `SEND_SMS` aux applis SMS par défaut. L’envoi automatique depuis la SIM du téléphone n’est donc pas possible sur iOS et très contraint sur Android.

| Option | Android | iOS | Envoi en arrière-plan | Coût | Verdict |
| --- | --- | --- | --- | --- | --- |
| A. Passerelle SMS (Brevo, OVHcloud, Octopush, Twilio…) via un relais serveur | Oui | Oui | Oui, planifié côté passerelle | \~0,04 à 0,08 € / SMS en France (approximatif) | Recommandée |
| B. SIM du téléphone, envoi automatique | Oui, hors Play Store (MDM ou APK) | Impossible | Fiable seulement si l’appli tourne | Forfait SMS illimité | Android interne uniquement |
| C. SIM du téléphone, envoi assisté | Oui | Oui (fenêtre Messages pré-remplie, un tap par SMS) | Non | Forfait SMS | Secours pour petits volumes |

Choix proposé : **option A par défaut**, avec une interface `SmsSender` dans le code pour brancher B ou C plus tard sans toucher à la file. La clé de la passerelle ne doit jamais être embarquée dans l’appli : un relais serveur minimal (2 endpoints) la garde et vérifie le token de l’utilisateur.

Avec l’option A, l’appli envoie chaque rappel à la passerelle avec une date d’envoi (`send_at`). Le téléphone n’a plus besoin d’être allumé au moment de l’envoi, ce qui contourne les limites d’exécution en arrière-plan d’iOS et d’Android. L’expéditeur peut être un nom (« CABINET », 11 caractères max) plutôt qu’un numéro.

## Authentification : Personal Access Token à la GitHub

Le partenaire génère pour chaque utilisateur un token opaque, préfixé, avec des droits limités et une date d’expiration, comme les `ghp_…` de GitHub. Le serveur ne stocke que son empreinte SHA-256 et filtre chaque requête sur l’utilisateur rattaché.

### Format du token

```
rdv_pat_7Fq2kX9mN4pL8sR1tV6wY3zB5cD0eG2hJ4kM_3k9TqZ
└──┬───┘└─────────── 32 octets aléatoires (base62) ──────────┘└ CRC32 ┘
  préfixe
```

- **Préfixe** `rdv_pat_` : rend le token reconnaissable, et donc détectable s’il fuit (GitHub Secret Scanning, Gitleaks).
- **Corps** : 32 octets issus d’un générateur cryptographique (256 bits d’entropie).
- **Somme de contrôle** CRC32 : rejette une faute de frappe sans interroger la base.

### Cycle de vie

1. L’utilisateur (ou l’admin du partenaire) crée un token dans le portail du partenaire : nom, droits, expiration (90 jours par défaut, 1 an maximum).
2. Le token est affiché **une seule fois**, en texte et en QR code. Le serveur enregistre `sha256(token)`, l’utilisateur, les droits, l’expiration, la date de dernière utilisation.
3. Dans l’appli, l’utilisateur colle ou scanne le token. L’appli appelle `GET /v1/me` pour le valider, puis le stocke dans le Keychain (iOS) ou le Keystore (Android) via expo-secure-store.
4. Chaque appel envoie `Authorization: Bearer rdv_pat_…` en HTTPS. Le serveur hache le token reçu, le retrouve, contrôle expiration et droits, puis limite la requête aux données de cet utilisateur.
5. Révocation immédiate depuis le portail. Une réponse 401 dans l’appli efface le token local et renvoie vers l’écran de connexion.
6. Rotation : l’appli prévient 14 jours avant l’expiration ; l’utilisateur colle le nouveau token.

### Droits (scopes)

| Scope | Donne accès à |
| --- | --- |
| `appointments:read` | Lire ses RDV (numéro, date, heure, lieu) |
| `reminders:write` | Signaler le statut d’envoi d’un rappel |
| `sms:send` | Demander l’envoi de SMS via le relais (option A) |

### Isolation des données

Le filtre par utilisateur est appliqué côté serveur, jamais d’après un paramètre envoyé par l’appli : `WHERE owner_id = :user_id_du_token`. Une base PostgreSQL avec Row-Level Security l’impose même en cas d’oubli dans le code. Un RDV d’un autre utilisateur répond 404, pas 403, pour ne pas révéler son existence.

### Amélioration possible : échange contre un jeton court

Pour limiter l’exposition du token long, l’appli peut l’échanger contre un JWT de 15 minutes (`POST /v1/auth/token`) et n’utiliser que ce JWT pour les appels métier. C’est le principe des GitHub Apps. À prévoir en phase 2 si le partenaire le supporte.

### Pourquoi pas OAuth 2.0 ?

OAuth 2.0 avec PKCE reste la norme si le partenaire a déjà un fournisseur d’identité. Il impose une page de connexion et une gestion des refresh tokens. Le PAT est plus simple à mettre en place, correspond au besoin « token fourni par le partenaire » et peut cohabiter avec OAuth plus tard.

## Contrat d’API attendu du partenaire

Trois endpoints suffisent au MVP. Ce contrat est à valider avec le partenaire en phase 0.

| Méthode et chemin | Rôle | Scope |
| --- | --- | --- |
| `GET /v1/me` | Vérifier le token, afficher l’utilisateur et l’expiration | aucun |
| `GET /v1/appointments?from=&to=&updated_since=&cursor=` | Lister les RDV de l’utilisateur, paginés, avec synchro incrémentale | `appointments:read` |
| `PUT /v1/appointments/{id}/reminders/{type}` | Enregistrer le statut d’un rappel (idempotent) | `reminders:write` |

Exemple de RDV renvoyé :

```json
{
  "id": "apt_01JF8K2M",
  "phone": "+33612345678",
  "starts_at": "2027-01-14T09:30:00+01:00",
  "timezone": "Europe/Paris",
  "location": { "name": "Cabinet Dupont", "address": "12 rue de la Paix, 75002 Paris" },
  "status": "confirmed",
  "updated_at": "2026-12-18T16:02:11Z"
}
```

Règles : numéros au format international E.164 ; dates en ISO 8601 avec fuseau ; `status = cancelled` pour annuler un rappel déjà planifié ; codes 401 (token invalide), 404 (hors périmètre), 429 (trop de requêtes, avec `Retry-After`).

## File de traitement des SMS

La file vit dans une base SQLite locale : un rappel par couple (RDV, type de rappel), clé unique qui empêche tout doublon même après plusieurs synchronisations.

| Statut | Signification | Passe à |
| --- | --- | --- |
| `PENDING` | Créé à la synchro, pas encore transmis | `SCHEDULED`, `CANCELLED` |
| `SCHEDULED` | Accepté par la passerelle avec une date d’envoi | `SENT`, `FAILED`, `CANCELLED` |
| `SENT` | Remis à l’opérateur (accusé de réception si disponible) | `DELIVERED`, `FAILED` |
| `FAILED` | Erreur ; nouvel essai sauf erreur définitive (numéro invalide) | `PENDING` (retry), `DEAD` |
| `DEAD` | 3 essais ratés : alerte à l’utilisateur | — |
| `CANCELLED` | RDV annulé ou déplacé | — |

Règles de traitement :

- **Quand** : rappel à J-1, 18 h, heure locale du RDV (paramétrable : J-2, H-2). Jamais entre 21 h et 8 h, ni pour un RDV déjà passé.
- **Synchro** : à l’ouverture de l’appli, sur « tirer pour rafraîchir », et en tâche de fond environ toutes les heures (iOS ne garantit pas l’horaire exact).
- **RDV modifié** (`updated_at` plus récent) : annuler le rappel planifié chez la passerelle, en recréer un avec les nouvelles infos.
- **Retry** : délai exponentiel 1 min, 5 min, 30 min ; `Idempotency-Key` = id du rappel, pour que la passerelle ignore un second envoi.
- **Statuts** : récupérés par le relais via les webhooks de la passerelle, puis renvoyés au partenaire avec `PUT /v1/appointments/{id}/reminders/{type}`.
- **Modèle de SMS** (160 caractères, alphabet GSM-7, sinon le prix double) :

```
Rappel : RDV le jeu. 14/01 à 09h30, Cabinet Dupont, 12 rue de la Paix Paris 2e. Indisponible ? Appelez le 01 23 45 67 89. STOP au 36180
```

## Sécurité et RGPD

Les numéros de téléphone et les RDV sont des données personnelles ; selon l’activité (santé), ils peuvent être sensibles. Le principe : en garder le moins possible, le moins longtemps possible.

- **Transport** : HTTPS uniquement (TLS 1.2+), épinglage du certificat de l’API partenaire en option.
- **Sur le téléphone** : token dans le Keychain / Keystore ; base SQLite chiffrée (SQLCipher) ; verrouillage de l’appli par biométrie en option.
- **Purge** : un rappel envoyé est effacé du téléphone après 30 jours ; les RDV passés sont supprimés à chaque synchro.
- **Contenu du SMS** : date, heure, lieu, rien sur la nature du RDV (pas de « consultation de cardiologie »).
- **Relais serveur** : ne stocke pas les numéros, journalise sans données personnelles, limite le débit par token (ex. 60 requêtes / minute).
- **Base légale** : un rappel de RDV est un message de service, pas de la prospection ; pas de consentement marketing requis, mais information des personnes et lien ou mot-clé STOP recommandés.
- **Sous-traitance** : contrat RGPD (article 28) avec la passerelle SMS, hébergement des données dans l’UE ; registre des traitements tenu par le partenaire.
- **Si données de santé** : hébergeur certifié HDS obligatoire pour le relais et la passerelle ; à confirmer en phase 0.
- **Appli** : pas de journal contenant des numéros, Sentry configuré pour masquer les données personnelles, revue OWASP MASVS avant mise en production.

## Plan de réalisation

Six phases en séquence, soit environ 10 semaines jusqu’à la publication sur les stores. Les phases 2 et 3 peuvent se chevaucher avec deux développeurs.

| Phase | Semaines | Livrables | Critère de fin |
| --- | --- | --- | --- |
| 0. Cadrage | S1 | Contrat d’API validé, choix de la passerelle SMS, analyse RGPD / HDS, maquettes des 5 écrans | Contrat signé par le partenaire |
| 1. Socle | S2 | Projet Expo, CI (EAS Build), écran de saisie / scan du token, `GET /v1/me`, stockage sécurisé | Connexion OK sur un Android et un iPhone réels |
| 2. Synchro des RDV | S3-S4 | Client API, pagination, synchro incrémentale, base SQLite, liste des RDV | 500 RDV synchronisés sans doublon |
| 3. Relais + passerelle SMS | S3-S5 | Relais serveur (auth PAT, envoi planifié, webhooks), compte passerelle, expéditeur alphanumérique | SMS réel reçu à l’heure planifiée |
| 4. File de traitement | S5-S7 | Statuts, retry, annulation / report, tâche de fond, notifications d’échec, retour de statut au partenaire | Tests de bout en bout verts, cas d’annulation inclus |
| 5. Durcissement | S8-S9 | Chiffrement SQLite, Sentry, tests de charge du relais, revue sécurité MASVS, accessibilité | Zéro anomalie bloquante |
| 6. Pilote et stores | S10 | TestFlight + test fermé Google Play, pilote avec 2 ou 3 utilisateurs, fiches stores | Publication validée par Apple et Google |

Après le MVP : réponses des destinataires (« 1 pour confirmer, 2 pour annuler ») remontées au partenaire, échange PAT contre JWT court, modèles de SMS par utilisateur, tableau de bord web.

## Risques et questions ouvertes

| Risque | Impact | Parade |
| --- | --- | --- |
| Envoi depuis la SIM refusé par Apple / Google | Appli bloquée à la publication | Option A (passerelle) dès le MVP |
| Tâches de fond retardées par iOS ou Android | Rappels en retard | Planification côté passerelle (`send_at`) |
| Fuite d’un token | Accès aux RDV d’un utilisateur | Préfixe détectable, expiration, révocation, droits minimaux |
| Données de santé | Obligation HDS, coût d’hébergement | Qualifier en phase 0 |
| API partenaire sans `updated_since` | Synchro lente, doublons | L’exiger dans le contrat d’API |

Questions à trancher avec le partenaire :

- [ ] Volume attendu : combien de SMS par jour et par utilisateur ?
- [ ] Les RDV concernent-ils la santé (HDS) ?
- [ ] Le partenaire peut-il générer des tokens au format proposé, avec scopes et expiration ?
- [ ] Qui paie les SMS : l’utilisateur, le partenaire, nous ?
- [ ] Faut-il plusieurs rappels par RDV (J-2 et H-2) ?
- [ ] Le relais serveur peut-il être hébergé chez le partenaire, ou est-ce à nous ?
