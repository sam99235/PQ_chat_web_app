# Secureline : messagerie chiffrée de bout en bout, hybride classique et post-quantique
 
Secureline est une application web de messagerie chiffrée de bout en bout. Elle combine la cryptographie classique et la cryptographie post-quantique à chaque établissement de session et à chaque renouvellement de clés. Le serveur relaie et stocke les messages, sans jamais pouvoir les lire.
 
Projet réalisé dans le cadre du module ECC du Master Cryptographie et Sécurité de l'Information (Faculté des Sciences de Rabat).
 
> **Projet pédagogique, non audité.** Ne l'utilisez pas pour protéger des communications réelles sans audit indépendant.
 
---
 
## Sommaire
 
- [Points forts](#points-forts)
- [Pile cryptographique](#pile-cryptographique)
- [Architecture](#architecture)
- [Protocoles](#protocoles)
- [Démarrage rapide](#démarrage-rapide)
- [Tester avec deux utilisateurs](#tester-avec-deux-utilisateurs)
- [Tests](#tests)
- [Structure du dépôt](#structure-du-dépôt)
- [Sécurité : ce qui est protégé, ce qui ne l'est pas](#sécurité--ce-qui-est-protégé-ce-qui-ne-lest-pas)
- [Comparaison avec Signal](#comparaison-avec-signal)
- [Documentation](#documentation)
 
---
 
## Points forts
 
- **Échange de clés hybride X25519 + ML-KEM-768.** Le secret de session reste sûr tant qu'**au moins un** des deux algorithmes n'est pas cassé : la protection contre l'ordinateur quantique n'enlève rien à la sécurité classique.
- **Rotation hybride des clés.** Les clés sont renouvelées périodiquement (300 s ou 100 messages par défaut, réglable) avec un **nouvel** échange X25519 + ML-KEM-768, et pas seulement à l'ouverture de la session.
- **Jetons d'accès post-quantiques (PQ-JWT).** Le serveur signe les jetons d'authentification en **ML-DSA-65** (FIPS 204), avec un algorithme fixé pour éviter la confusion d'algorithme.
- **Connexion sans mot de passe.** L'utilisateur prouve qu'il détient sa clé privée Ed25519 en signant un défi aléatoire à usage unique.
- **Ratchet symétrique.** Une clé différente par message, l'ancienne clé de chaîne est effacée ; les messages hors ordre et les rejeux sont gérés.
- **Messages hors ligne.** Un premier message peut être envoyé à un contact absent ; il le lit à sa reconnexion.
- **Vérification des contacts.** Numéro de sécurité de 60 chiffres, épinglage TOFU des clés, alerte si une clé change.
- **Déploiement réaliste.** Docker Compose, HTTPS automatique avec Caddy, deux instances du serveur en haute disponibilité derrière un répartiteur de charge, PostgreSQL avec un rôle applicatif à moindres privilèges.
 
---
 
## Pile cryptographique
 
| Usage | Algorithme | Bibliothèque | Référence |
|---|---|---|---|
| Échange de clés post-quantique | ML-KEM-768 | `@noble/post-quantum` | NIST FIPS 203 |
| Échange de clés classique | X25519 | `@noble/curves` | RFC 7748 |
| Combinaison et dérivation des clés | HKDF-SHA-256 | `@noble/hashes` | RFC 5869 |
| Chiffrement des messages | XChaCha20-Poly1305 (nonce 24 octets) | `@noble/ciphers` | RFC 8439 (variante X) |
| Identité, signatures du handshake | Ed25519 | `@noble/curves` | RFC 8032 |
| Jetons d'accès du serveur (PQ-JWT) | ML-DSA-65 | `@pq-jwt/core` | NIST FIPS 204 |
| Confirmation de clé | HMAC-SHA-256 | `@noble/hashes` | RFC 2104 |
| Stockage local (IndexedDB) | AES-GCM, clé non extractible | WebCrypto | NIST SP 800-38D |
 
Toutes les dérivations utilisent des étiquettes distinctes (`secure-messenger/v1/root`, `…/chain-A->B`, `…/msg`, `…/rekey`…) : une même clé ne sert jamais à deux usages.
 
---
 
## Architecture
 
```mermaid
flowchart LR
  A["Navigateur d'Alice<br/>React · clés privées locales"] -- "HTTPS / WSS" --> C
  B["Navigateur de Bob<br/>React · clés privées locales"] -- "HTTPS / WSS" --> C
  C["Caddy (ecc_client)<br/>TLS · répartition de charge"] --> S1["Serveur 1 (ecc_server)<br/>Express + WebSocket"]
  C --> S2["Serveur 2 (ecc_server_2)<br/>Express + WebSocket"]
  S1 --> R[("Redis<br/>présence · relais · débits")]
  S2 --> R
  S1 --> P[("PostgreSQL<br/>annuaire de clés publiques · boîtes aux lettres")]
  S2 --> P
```
 
| Conteneur | Rôle |
|---|---|
| `ecc_client` | Caddy : sert le client React compilé, termine TLS, répartit `/auth`, `/users`, `/messages` et `/ws` entre les instances |
| `ecc_server`, `ecc_server_2` | API Express + passerelle WebSocket ; deux instances interchangeables |
| `ecc_redis` | Redis 7 sans persistance : état partagé entre les instances |
| `ecc_db` | PostgreSQL 16 : utilisateurs, clés publiques, messages chiffrés, jetons de rafraîchissement |
 
Seul `ecc_client` est exposé (ports 80 et 443). La base, Redis et l'API ne sont pas joignables depuis l'extérieur.
 
**Le serveur ne voit jamais** les clés privées, les secrets de session ni le contenu des messages. Il voit en revanche les métadonnées : qui écrit à qui, quand, et la taille des messages.
 
---
 
## Protocoles
 
### Handshake interactif (les deux utilisateurs en ligne)
 
```mermaid
sequenceDiagram
  participant A as Alice
  participant S as Serveur (relais)
  participant B as Bob
  A->>S: hs_hello : X25519 éphémère, signature Ed25519
  S->>B: relais
  B->>S: hs_response : X25519 éphémère + clé ML-KEM éphémère, signature
  S->>A: relais
  A->>S: hs_finish : chiffré ML-KEM, signature
  S->>B: relais
  B->>S: hs_confirm : HMAC de confirmation
  S->>A: relais
  Note over A,B: racine = HKDF(ss_ML-KEM ‖ ss_X25519, sel = SHA-256(transcript))
```
 
Chaque trame est signée et liée à toutes les précédentes (transcript). Alice n'envoie aucun message avant d'avoir vérifié le HMAC de confirmation de Bob. Les secrets intermédiaires sont écrasés (`.fill(0)`) dès que la racine est dérivée.
 
### Après le handshake
 
1. **Chaînes de messages.** La racine donne deux chaînes, une par sens. Chaque message a sa propre clé ; la chaîne avance et l'ancienne valeur est effacée.
2. **Rotation hybride.** Un nouvel échange X25519 + ML-KEM-768 en trois trames produit une nouvelle racine, mélangée à l'ancienne.
3. **Contact hors ligne.** Le premier message utilise les clés publiques long terme du destinataire, signées dans l'annuaire, avec le même schéma hybride.
 
### Authentification
 
1. Le client demande un défi : le serveur renvoie un nonce aléatoire valable 60 s.
2. Le client signe ce nonce en Ed25519 avec sa clé privée.
3. Le serveur vérifie la signature et consomme le nonce de façon atomique (usage unique).
4. Il renvoie un **jeton d'accès PQ-JWT** signé en ML-DSA-65 (15 minutes, gardé en mémoire uniquement) et un jeton de rafraîchissement dans un cookie `HttpOnly`, `Secure`, `SameSite=Strict`. Ce dernier est à usage unique et renouvelé à chaque utilisation ; sa réutilisation révoque toute la session.
 
---
 
## Démarrage rapide
 
### Prérequis
 
- Node.js 22 ou plus récent et npm
- Docker Desktop avec Docker Compose
 
### 1. Configurer l'environnement
 
```bash
cp .env.example .env            # PowerShell : Copy-Item .env.example .env
```
 
Renseignez dans `.env` les mots de passe PostgreSQL et Redis, ainsi que `OTP_PEPPER` (32 caractères aléatoires au moins) :
 
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"
```
 
### 2. Générer les clés PQ-JWT (ML-DSA-65)
 
```bash
cd server/src
npm ci
npm run gen-keys                # affiche PQ_JWT_PUBLIC_KEY=… et PQ_JWT_SECRET_KEY=…
```
 
Copiez les deux lignes dans `.env`. Sans ces clés, le serveur refuse de démarrer en production ; en développement, il génère des clés temporaires (les jetons ne survivent pas à un redémarrage).
 
> Ne publiez jamais `.env` ni les clés : ils sont exclus par `.gitignore`.
 
### 3. Lancer
 
```bash
docker compose up -d --build
```
 
Ouvrez **https://localhost**.
 
Sous Windows, pour que le navigateur fasse confiance au certificat local de Caddy (une seule fois, en administrateur) :
 
```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\trust-caddy-ca.ps1
```
 
### Variantes
 
| Besoin | Commande ou réglage |
|---|---|
| Une seule instance du serveur | `docker compose up -d --build db redis server client` |
| Production avec Let's Encrypt | `CADDY_MODE=prod`, `DOMAIN=…`, `ACME_EMAIL=…`, `NODE_ENV=production` dans `.env` |
| Port 443 déjà occupé | `HTTPS_PORT=8443`, puis https://localhost:8443 |
| Base existante à mettre à niveau | `powershell -ExecutionPolicy Bypass -File .\server\src\fix-db.ps1` |
| Client en mode développement (Vite) | `cd client && npm ci && npm run dev` |
 
---
 
## Tester avec deux utilisateurs
 
1. Ouvrez l'application dans **deux profils de navigateur différents** (les clés privées sont propres à chaque navigateur).
2. Créez `alice` dans l'un et `bob` dans l'autre, puis connectez-vous.
3. Chez Alice, ouvrez la conversation avec Bob et cliquez sur **Connecter** ; Bob accepte la demande.
4. Échangez des messages, puis cliquez sur **Renouveler les clés** pour observer une rotation.
5. Comparez les **numéros de sécurité** affichés chez les deux utilisateurs : ils doivent être identiques.
 
---
 
## Tests
 
```bash
# Client
cd client && npm ci && npm test && npm run lint && npm run build
 
# Serveur (les tests d'intégration sont ignorés sans base ni Redis)
cd server/src && npm ci && npm test
```
 
Avec une base et un Redis de test (`TEST_DATABASE_URL`, `TEST_APP_DATABASE_URL`, `TEST_REDIS_URL`), la suite ajoute les scénarios multi-instances : relais entre instances, panne d'une instance, perte des données Redis.
 
Les tests couvrent notamment :
 
- les quatre trames du handshake et sa confirmation, les signatures invalides et les transcripts falsifiés ;
- le ratchet : messages hors ordre, rejeux, trous trop grands ;
- la rotation des clés et la livraison différée ;
- l'interopérabilité XChaCha20-Poly1305 avec libsodium, dans les deux sens ;
- des scénarios d'attaque (`client/test/attacks.test.js`) ;
- un banc de performance des primitives (`npm run bench` dans `client/`).
 
---
 
## Structure du dépôt
 
```
.
├── client/                 # Interface React + Vite
│   ├── src/crypto/         # handshake, hybrid, kem, ratchet, rotation, aead, padding, signatures…
│   ├── src/services/       # API REST, WebSocket résilient, stockage, contacts, historique
│   ├── src/components/     # fenêtre de conversation, panneau de sécurité
│   ├── test/               # tests unitaires et d'attaque (node --test)
│   └── bench/              # mesures de performance
├── server/src/             # API Express + passerelle WebSocket
│   ├── middleware/jwt.js   # PQ-JWT ML-DSA-65 et jetons de rafraîchissement
│   ├── routes/             # /auth, /users, /messages
│   ├── ws/                 # relais WebSocket et haute disponibilité
│   ├── db/                 # schéma, migrations, rôle à moindres privilèges
│   └── jwt/gen_key.js      # génération des clés ML-DSA-65
├── caddy/                  # configuration HTTPS (dev et prod)
├── scripts/                # installation de la CA locale sous Windows
├── docker-compose.yml
├── .env.example
└── report_app.md           # guide technique complet
```
 
---
 
## Sécurité : ce qui est protégé, ce qui ne l'est pas
 
**Protégé**
 
- Le contenu des messages contre le serveur et contre un attaquant réseau.
- Les échanges enregistrés aujourd'hui contre un futur ordinateur quantique (« Harvest Now, Decrypt Later »), grâce à ML-KEM-768.
- Les jetons d'accès contre la falsification, y compris par un adversaire quantique (ML-DSA-65).
- Les anciens messages après le vol d'une clé de session (confidentialité persistante par message et par rotation).
 
**Limites connues**
 
1. **Signatures d'identité Ed25519 non post-quantiques.** Un futur adversaire quantique pourrait usurper une identité, sans pouvoir déchiffrer les échanges passés.
2. **Premier message hors ligne.** Sans prékey à usage unique, sa confidentialité persistante dépend des clés long terme du destinataire, jusqu'à la première rotation.
3. **Guérison après compromission** seulement à la rotation suivante, pas à chaque réponse comme le Double Ratchet de Signal.
4. **Métadonnées visibles** par le serveur (qui, quand, taille) ; pas de « sealed sender ».
5. **Effacement mémoire au mieux.** `.fill(0)` efface les buffers accessibles, mais le moteur JavaScript peut garder des copies internes.
6. **Jetons d'accès non révocables** pendant leurs 15 minutes de validité.
7. **Aucun audit externe** ; bibliothèques post-quantiques récentes.
 
---
 
## Comparaison avec Signal
 
| Aspect | Signal | Secureline |
|---|---|---|
| Post-quantique | PQXDH à l'établissement de session | X25519 + ML-KEM-768 à l'établissement **et à chaque rotation** |
| Ratchet | Double Ratchet (DH à chaque aller-retour) | Chaînes symétriques + rotation hybride périodique |
| Session asynchrone | Prékeys à usage unique | Clés long terme pour le premier message hors ligne |
| Authentification au serveur | Propre à Signal | Défi Ed25519 + PQ-JWT ML-DSA-65 |
| Métadonnées | Sealed sender | Visibles par le serveur |
| Maturité | Vérifié formellement, très audité | Projet pédagogique, non audité |
 
---
 
## Documentation
 
- [`report_app.md`](report_app.md) : guide technique complet (serveur, client, base de données, modèle de menace, diagrammes de séquence, arbre HKDF, limites).
- Références : NIST FIPS 203 (ML-KEM), NIST FIPS 204 (ML-DSA), RFC 5869 (HKDF), RFC 7748 (X25519), RFC 8032 (Ed25519).
 
## Auteurs
 
- [Prénom Nom] · [lien GitHub]
- [Prénom Nom] · [lien GitHub]
 
Encadrement : [nom de l'enseignant], module ECC, Master Cryptographie et Sécurité de l'Information, FS Rabat.
 
