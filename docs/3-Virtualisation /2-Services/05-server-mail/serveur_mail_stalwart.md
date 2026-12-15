# Déploiement et sécurisation du serveur de messagerie Stalwart

Ce document détaille l'installation, la configuration réseau, la sécurisation TLS par intégration d'une PKI interne ainsi que la protection anti-usurpation (SPF) du serveur de messagerie **Stalwart** pour le site de Tours (`tours.sportludique.fr`).

---

## 1. Architecture et plan d'adressage

Le serveur de messagerie (`serv-mail`) repose sur une segmentation réseau séparant les flux d'administration des flux de messagerie destinés aux clients.

| Paramètre | Valeur |
| :--- | :--- |
| **Système d'exploitation** | Debian 13 (`serv-mail`) |
| **Logiciel MTA / MDA** | Stalwart Mail Server (stockage SQLite, annuaire interne) |
| **Domaine de messagerie** | `tours.sportludique.fr` |
| **Nom d'hôte (FQDN)** | `mail.tours.sportludique.fr` |
| **IP Administration / PKI** | / |
| **IP Réseau de service** | `192.168.233.3` (exposition des services messagerie aux clients) |
| **Chaîne de confiance PKI** | Racine `SportLudique` $\rightarrow$ Intermédiaire `CA-intermédiaire` |


### Matrice des flux réseau en production (après durcissement)

| Port / Protocole | Service | État | Mode de sécurité | Périmètre d'accès |
| :--- | :--- | :--- | :--- | :--- |
| `25/TCP` | SMTP (MTA) | **Ouvert** | STARTTLS opportuniste | Acheminement inter-serveurs (ex. inter-sites SportLudique) |
| `465/TCP` | SMTPS | **Ouvert** | TLS implicite | Soumission de courriels depuis les clients (Thunderbird) |
| `993/TCP` | IMAPS | **Ouvert** | TLS implicite | Consultation des boîtes aux lettres (Thunderbird) |
| `443/TCP` | HTTPS  | **Ouvert** | TLS implicite | Interface  Web |
| `22/TCP` | SSH | **Ouvert** | Chiffré (clé/mot de passe) | Administration système (restreint à l'interface d'admin) |
| `8080/TCP` | HTTP (Bootstrap) | **Fermé** | — | Accessible que en local pour les test |
| `143/TCP` | IMAP (STARTTLS) | **Fermé** | — | Remplacé par IMAPS (`993`) en TLS implicite |
| `587/TCP` | SMTP Submission | **Fermé** | — | Remplacé par SMTPS (`465`) en TLS implicite |
| `995/TCP` | POP3S | **Fermé** | — | Protocole non utilisé dans l'infrastructure |
| `4190/TCP` | ManageSieve | **Fermé** | — | Service non utilisé (réduction de la surface d'attaque) |

---

## 2. Préparation DNS (Enregistrements A et MX)

Sur le serveur DNS autoritaire de la zone `tours.sportludique.fr`, les enregistrements suivants sont publiés afin de permettre le routage des courriels vers le serveur :
### vue interne
```
; Enregistrement MX pointant vers le FQDN du serveur 
@       IN MX 10 mail.tours.sportludique.fr.

; Enregistrement A associant le FQDN à l'adresse IP du serveur de messagerie
mail    IN A     192.168.233.3
```
### vue externe
```
@       IN MX 10 mail.tours.sportludique.fr.

mail    IN A     221.87.137.1
```
!! Ne pas oublier de faire la redirection de port sur les routeurs

Après incrémentation du numéro de série (`Serial`) dans le `SOA` et rechargement de la zone DNS, la résolution est validée :

```
dig A mail.tours.sportludique.fr +short
dig MX tours.sportludique.fr +short
```

---

## 3. Installation et initialisation de Stalwart

### 3.1 Installation via le script officiel

Contrairement aux paquets installés via `apt`, Stalwart utilise un script officiel qui déploie le binaire et configure son unité `systemd` :

```
sudo apt update && sudo apt install -y curl
sudo curl --proto '=https' --tlsv1.2 -sSf [https://get.stalw.art/install.sh](https://get.stalw.art/install.sh) -o install.sh
sudo sh install.sh
```

Vérification de l'état du service, du compte système d'exécution et des ports en écoute :

```
sudo systemctl status stalwart
sudo systemctl show stalwart --property=User,Group,ExecStart
sudo ss -lntp
```

### 3.2 Initialisation (Bootstrap) et administration Web

1. Lors du premier lancement, Stalwart démarre en mode **bootstrap** sur le port `8080/TCP` (le mot de passe temporaire est consultable dans `/etc/stalwart/stalwart.env` ou via `journalctl -u stalwart`).
2. L'assistant d'initialisation est complété avec :
   * **Nom du serveur :** `mail.tours.sportludique.fr`
   * **Domaine :** `tours.sportludique.fr`
   * **Stockage :** SQLite local
   * **Annuaire :** Interne
   * **Gestion DNS :** Manuelle (*Manual DNS management*)
   * **Compte administrateur permanent :** `admin@tours.sportludique.fr`

  Et pour des questions de traçabilités ce compte ne sera utiliser que pour faire les configurations de bases 

3. Le service est redémarré pour quitter le mode bootstrap et activer l'interface HTTPS sur le port `443/TCP` :

```
sudo systemctl restart stalwart
```

!!!"Port d'initialisation 8080"
    Le listener HTTP sur le port `8080` reste actif après l'initialisation. Son accès doit être strictement bloqué par le pare-feu depuis les réseaux utilisateurs et services (a la fin il ne sera accessible que en local).

### 3.3 Configuration du domaine et des comptes utilisateurs

Dans l'interface d'administration Web (`https://mail.tours.sportludique.fr`) :

1. **Vérification du domaine (`Management › Domains › Domains`) :**
   * Le domaine `tours.sportludique.fr` est activé (`Enabled`).
   * L'option **Allow Relaying** reste impérativement désactivée afin d'empêcher tout relais ouvert (*Open Relay*).
2. **Création des boîtes aux lettres (`Management › Directory › Accounts`) :**
   * Comptes créés avec le rôle standard et des comptes admins pour les administrateurs exemple `User` : `alice@tours.sportludique.fr`, `bob@tours.sportludique.fr`

---

## 4. Phase d'audit : Échanges en clair et capture Wireshark

Avant d'activer TLS, une configuration volontairement non chiffrée est testée en laboratoire pour démontrer la vulnérabilité des échanges en clair :

1. **Création des listeners sans TLS (`Settings › Network › Listeners`) :**
   * `submission` (`SMTP`) sur `192.168.233.3:587` avec `useTls` et `implicitTls` désactivés.
   * `imap` (`IMAP4`) sur `192.168.233.3:143` avec `useTls` et `implicitTls` désactivés.
2. **Autorisation temporaire de l'authentification en clair :**
   * `Settings › Network › IMAP › Authentication settings` : activation de `Allow plain text authentication` (`true`).
   * `Settings › SMTP › AUTH Stage` : passage de `Must match sender` à `false`.
   * Redémarrage : `sudo systemctl restart stalwart`.

### Observations Wireshark (`stalwart-socle.pcapng`)

Lors d'un échange de courriel entre Alice et Bob sur Thunderbird (ports `143` et `587`, sécurité *Aucune*), le filtre `tcp.port == 587 || tcp.port == 143` (*Suivre le flux TCP*) révèle :

* **Identifiants compromis :** La commande `AUTH PLAIN` transmet `\0identifiant\0mot_de_passe` encodé en **Base64**. Le Base64 étant un encodage réversible et non un chiffrement, les mots de passe sont lisibles en clair.
* **Contenu exposé :** L'ensemble des commandes (`MAIL FROM`, `RCPT TO`, `DATA`, `LOGIN`, `FETCH`) ainsi que le corps du message circulent en texte clair sur le réseau.

---

## 5. Sécurisation TLS : STARTTLS vs TLS implicite

Deux modes de chiffrement sont configurés sur Stalwart (`Settings › Network › Listeners`) :

=== "STARTTLS (TLS explicite)"

    * **Listeners :** `submission` (`192.168.233.3:587`) et `imap` (`192.168.233.3:143`).
    * **Paramètres :** `Enable TLS = true`, `Implicit TLS = false`.
    * **Fonctionnement :** La connexion TCP démarre en clair (`EHLO` / `CAPABILITY`), puis le client émet la commande `STARTTLS` pour basculer dans un tunnel chiffré avant toute authentification.
    * **Wireshark :** Les en-têtes initiaux et la commande `STARTTLS` sont visibles en clair, suivis uniquement de trames `Application Data` chiffrées.

=== "TLS implicite (SSL/TLS)"

    * **Listeners :** `submissions` (`[::]:465`) et `imaps` (`[::]:993`).
    * **Paramètres :** `Enable TLS = true`, `Implicit TLS = true`.
    * **Fonctionnement :** La négociation TLS (*Client Hello / Server Hello*) débute immédiatement après l'établissement de la session TCP.
    * **Wireshark :** Aucune commande applicative n'est visible en clair ; l'intégralité du dialogue applicatif est encapsulée dans TLS dès le premier paquet.

---

## 6. Intégration de la PKI interne et remplacement du certificat

Afin de remplacer le certificat autosigné par un certificat reconnu par les postes clients, une demande de certificat est générée sur le serveur mail puis signée par l'autorité intermédiaire `CA-intermediaire`.

### 6.1 Génération de la clé privée et de la CSR (Serveur mail)

Sur `serv-mail` (`user@serv-mail`), création de l'arborescence de travail et génération d'une clé privée RSA 4096 bits chiffrée en AES-256-CBC :

```
mkdir -p ~/serveur/{cles,demandes,certificats}
cd ~/serveur
```

#### Génération de la clé privée RSA 4096 bits
```
sudo openssl genpkey -algorithm RSA -aes-256-cbc \
    -pkeyopt rsa_keygen_bits:4096 \
    -out cles/mail.key
```
#### Vérification de l'intégrité de la clé
```
sudo openssl pkey -in cles/mail.key -noout -check
```

Génération de la demande de signature (`mail.csr`) incluant impérativement l'extension **Subject Alternative Name (SAN)** :

```
sudo openssl req -new -sha256 \
    -key cles/mail.key \
    -out demandes/mail.csr \
    -subj "/C=FR/ST=Centre-Val de Loire/L=Tours/O=SportLudique/CN=mail.tours.sportludique.fr" \
    -addext "subjectAltName=DNS:mail.tours.sportludique.fr"
```
#### Contrôle du contenu et du SAN de la CSR
```
openssl req -in demandes/mail.csr -noout -text
```

- Transfert de la CSR vers la machine hébergeant la PKI ( dans notre cas c'est le serveur Web donc a ne pas reproduit dans une vrai infrastructure car le PKI est très sensible) :

```
scp demandes/mail.csr user@IP_serv_PKI:~/pki-group/serveur/demandes/
```

### 6.2 Signature par la CA intermédiaire (Machine PKI)

Sur la machine PKI (`user@IP_serv_PKI:~/pki-group`), signature de la demande avec la CA intermédiaire (`-copy_extensions copy` permet de conserver le SAN) :

```
sudo openssl x509 -req -days 365 -sha256 \
    -in serveur/demandes/mail.csr \
    -CA autorite/certificats/ca-intermediair.crt \
    -CAkey autorite/cles/ca-tours.key \
    -CAserial autorite/ca.srl \
    -out serveur/certificats/mail.crt \
    -copy_extensions copy
```

Vérification des champs `Subject`, `Issuer`, des dates de validité et du SAN :

```
openssl x509 \
    -in serveur/certificats/mail.crt \
    -noout \
    -subject \
    -issuer \
    -dates \
    -ext subjectAltName
```

Résultat obtenu :

```
subject=C=FR, ST=Centre-Val de Loire, L=Tours, O=SportLudique, CN=mail.tours.sportludique.fr
issuer=C=FR, O=SportLudique, CN=CA tours SportLudique
notBefore=Nov 17 10:19:53 2026 GMT
notAfter=Nov 17 10:19:53 2027 GMT
X509v3 Subject Alternative Name: 
    DNS:mail.tours.sportludique.fr
```

Validation cryptographique de la chaîne complète jusqu'à la racine `SportLudique` :

```
openssl verify \
    -CAfile ~/sportludique-root.crt.pem \
    -untrusted autorite/certificats/ca-intermediaire.crt \
    serveur/certificats/mail.crt
```
- Résultat attendu : serveur/certificats/mail.crt: OK


Transfert des certificats publics vers le serveur de messagerie :

```
scp serveur/certificats/mail.crt user@IP_DU_SERV_MAIL:~/serveur/certificats/
scp autorite/certificats/ca-intermediaire.crt user@IP_DU_SERV_MAIL:~/serveur/certificats/
scp autorite/certificats/sportludique-root.crt.pem user@IP_DU_SERV_MAIL:~/serveur/certificats/
```

### 6.3 Construction du `fullchain` et préparation de la clé privée

De retour sur `serv-mail` (`~/serveur`), assemblage de la chaîne de certificats :

```
cd ~/serveur/certificats
cat mail.crt ca-intermediaire.crt > mail-fullchain.crt.pem
```
- Validation locale de la chaîne

```
openssl verify \
    -CAfile sportludique-root.crt.pem \
    -untrusted ca-intermediaire.crt \
    mail.crt
```

!!! info "Ordre de concaténation et exclusion du certificat racine"
    1. Le certificat du serveur (`mail.crt`) doit figurer **en premier**, suivi du certificat de l'autorité intermédiaire (`ca-intermediaire.crt`) qui l'a signé.
    2. Le certificat racine (`sportludique-root.crt.pem`) n'est **pas** inclus dans `mail-fullchain.crt.pem` : par principe PKI, une racine de confiance n'est reconnue que si elle est préalablement installée dans le magasin d'autorités du poste client.

Stalwart nécessitant une clé privée non chiffrée par phrase secrète pour démarrer de façon autonome, une version déchiffrée est extraite puis vérifiée par comparaison d'empreinte SHA-256 avec le certificat :

```
cd ~/serveur
sudo openssl pkey -in cles/mail.key -out cles/mail-stalwart.key
sudo chmod 600 cles/mail-stalwart.key
```

- Vérification que le certificat et la clé privée correspondent (empreintes identiques)
```
openssl x509 -in certificats/mail.crt -pubkey -noout | openssl pkey -pubin -outform DER | sha256sum
sudo openssl pkey -in cles/mail-stalwart.key -pubout -outform DER | sha256sum
```

### 6.4 Importation dans l'interface Web de Stalwart

1. **Ajout du certificat (`Settings › TLS › Certificates › Create`) :**
   * **`Certificate` (Text value) :** Coller l'intégralité du contenu de `certificats/mail-fullchain.crt.pem` (les deux blocs `-----BEGIN CERTIFICATE-----` à la suite).
   * **`Private Key` (Secret value) :** Coller l'intégralité du contenu de `cles/mail-stalwart.key` (`-----BEGIN PRIVATE KEY----- ...`).
   * Enregistrer avec **`Save`**.
2. **Définition comme certificat par défaut (`Settings › Network › General`) :**
   * **`Default Hostname` :** `mail.tours.sportludique.fr`
   * **`Default Domain` :** `tours.sportludique.fr`
   * **`Default Certificate` :** sélectionner `mail.tours.sportludique.fr`
   * Enregistrer avec **`Save`**, puis redémarrer le service :

```
sudo systemctl restart stalwart
```

### 6.5 Confiance client (Thunderbird) et durcissement de l'authentification

1. **Importation de la CA racine sur Thunderbird :**
   * *Paramètres › Vie privée et sécurité › Certificats › Gérer les certificats › Autorités › Importer* $\rightarrow$ importer `sportludique-root.crt.pem` en autorisant l'identification des serveurs TLS.
   * Supprimer les anciennes exceptions liées au certificat autosigné.
2. **Interdiction définitive de l'authentification en clair sur Stalwart :**
   * `Settings › Network › IMAP › Authentication settings` : `Allow plain text authentication` = **`false`**.
   * `Settings › SMTP › AUTH Stage › Require Authentication` = `local_port != 25`.
   * `Settings › SMTP › AUTH Stage › Must match sender` = **`true`**.
   * `Settings › SMTP › AUTH Stage › Allowed Mechanisms` : `plain`, `login`, `oauthbearer`, `xoauth2` uniquement si `local_port != 25 && is_tls` (défaut : `false`).
   * Redémarrer le service : `sudo systemctl restart stalwart`.
3. **Tests de validation TLS en ligne de commande :**

- Test TLS implicite (IMAPS 993 et SMTPS 465)
```
openssl s_client -connect mail.tours.sportludique.fr:993 -servername mail.tours.sportludique.fr -showcerts
openssl s_client -connect mail.tours.sportludique.fr:465 -servername mail.tours.sportludique.fr -showcerts
```
- Test STARTTLS (SMTP 25 / 587)
```
openssl s_client -connect mail.tours.sportludique.fr:25 -starttls smtp -servername mail.tours.sportludique.fr -showcerts
```

---

## 7. Protection contre l'usurpation : SPF, DKIM et DMARC

### 7.1 Rôle des trois mécanismes dans la chaîne de confiance

Bien que seul **SPF** soit déployé dans cette phase, il s'inscrit dans une architecture globale à trois niveaux complémentaires :

* **SPF (*Sender Policy Framework*) — Authentification de l'émetteur réseau :**
  Publie via un enregistrement DNS `TXT` la liste des serveurs/adresses IP autorisés à émettre des courriels au nom du domaine `tours.sportludique.fr`. Il protège l'enveloppe technique SMTP (`MAIL FROM`), mais pas l'en-tête visible `From:`.
* **DKIM (*DomainKeys Identified Mail*) — Intégrité et signature cryptographique :**
  Ajoute une signature asymétrique dans les en-têtes de chaque message sortant (générée avec la clé privée du serveur mail et vérifiée par le destinataire via la clé publique publiée dans le DNS sous `_domainkey`). Garantit l'authenticité du domaine expéditeur et l'absence d'altération du contenu en transit.
* **DMARC (*Domain-based Message Authentication, Reporting and Conformance*) — Alignement et politique :**
  Vérifie la cohérence (**alignement**) entre le domaine de l'adresse visible par l'utilisateur (`From:`) et les domaines validés par SPF et/ou DKIM. Publié sous `_dmarc.tours.sportludique.fr`, il indique au serveur destinataire l'action à appliquer en cas d'échec (`p=none`, `p=quarantine`, `p=reject`) et active l'envoi de rapports de conformité (`rua`).

### 7.2 Configuration SPF et rôle du serveur DNS autoritaire

Dans la zone DNS de `tours.sportludique.fr`, l'enregistrement `TXT` suivant est publié :

```
; Autorise uniquement le serveur désigné par le champ MX (ou son IP) et rejette les autres (-all)
tours.sportludique.fr.   IN TXT   "v=spf1 mx ip4:192.168.233.3 -all"
```

* `v=spf1` : version du protocole SPF.
* `mx` / `ip4:192.168.233.3` : autorise explicitement le serveur de messagerie du domaine.
* `-all` (*HardFail*) : rejette tout serveur tiers non listé qui tenterait d'usurper le domaine.

!!! tip "Pourquoi publier SPF dans le serveur DNS autoritaire ?"
    1. **Source de vérité officielle :** Le serveur DNS autoritaire est le seul détenteur légitime des enregistrements de la zone `tours.sportludique.fr`. Tout serveur de messagerie distant qui reçoit un courriel provenant de `@tours.sportludique.fr` interroge la hiérarchie DNS jusqu'à atteindre ce serveur autoritaire pour vérifier la légitimité de l'expéditeur.
    2. **Visibilité globale et cohérence :** Un enregistrement placé uniquement sur un résolveur interne ou un cache local serait invisible pour les autres domaines. La publication dans la zone autoritaire garantit que l'ensemble des serveurs destinataires applique la même politique de sécurité.
    3. **Prévention de l'usurpation et du classement en spam :** Sans enregistrement SPF autoritaire, un serveur distant ne peut pas distinguer `mail.tours.sportludique.fr` d'un serveur usurpateur, ce qui expose le domaine au phishing et entraîne le rejet ou le marquage en indésirable des courriels légitimes.