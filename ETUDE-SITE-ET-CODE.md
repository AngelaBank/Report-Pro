# Étudier un site et son code — en sortir le maximum d'informations

Méthode d'analyse publique (OSINT) pour chaque cible : comprendre qui est
derrière, relier les sites entre eux, trouver l'hébergeur, le registraire et,
quand il est public, le dépôt GitHub du site. Tout ce qui suit porte uniquement
sur des informations publiques que le site sert à n'importe quel visiteur.

## Limites strictes

- Aucun piratage, aucun contournement d'accès, aucun test de mot de passe,
  aucune exploitation de faille, aucun accès à un dépôt ou un compte privé.
- Si le code public contient par oubli un secret (clé API, mot de passe, jeton) :
  ne jamais l'utiliser ni le tester, ne pas le recopier dans ce répertoire.
  Consigner seulement « secret exposé dans [fichier public], le [date] » et le
  signaler à la plateforme ou à l'hébergeur concerné.
- Ne jamais contacter les vendeurs, ne jamais commander, ne jamais envoyer
  d'argent pour tester.
- Les informations personnelles trouvées (nom, courriel, téléphone publiés par
  la cible elle-même) servent uniquement aux signalements aux plateformes et
  aux autorités; elles ne sont pas publiées sur les sites d'avertissement sans
  décision de l'utilisateur.

## 1. Surface visible

- Pages : accueil, produits, paiement/checkout, FAQ, contact, conditions,
  pages cachées du sitemap. Noter prix, codes promo, promesses exactes, moyens
  de paiement, comptes Telegram/Discord/WhatsApp/Signal publiés.
- Captures datées avec la barre d'adresse visible; archiver la page
  (Wayback Machine) avant tout signalement, au cas où elle disparaît.
- Textes réutilisés : phrases uniques, avis clients identiques d'un site à
  l'autre (ex. même avis « Marcus T. »), fautes identiques = même opérateur
  probable.

## 2. Code public de la page

Lire le HTML, le CSS et le JavaScript servis au visiteur et y chercher ce que
les auteurs ont pu y oublier :

- Commentaires dans le code, noms de variables et de fichiers révélateurs,
  chemins de développement (localhost, staging, nom d'utilisateur dans un chemin).
- Balises meta : générateur (WordPress, Shopify, Wix, template nommé), auteur,
  Open Graph, identifiants de vérification Google/Bing/Facebook.
- Identifiants de suivi : Google Analytics (G-…), Google Tag Manager (GTM-…),
  pixel Meta, TikTok, Hotjar, etc. Un même identifiant sur deux sites = même
  opérateur, preuve très forte pour relier un réseau.
- Fichiers publics standards : /robots.txt, /sitemap.xml, /llms.txt,
  /.well-known/, favicon (son empreinte relie les sites qui partagent le même).
- Source maps JavaScript publiques (.map) : elles montrent la structure du
  projet et parfois des chemins ou des noms de dépôt.
- URLs d'images et de CDN : nom du bucket, compte d'hébergement d'images,
  métadonnées EXIF des photos quand elles sont présentes.
- Endpoints publics appelés par la page (API de boutique, Discord webhook
  affiché dans le code, adresses crypto dans le checkout) : les consigner comme
  empreintes, sans jamais les appeler pour autre chose que ce que la page fait
  déjà pour un visiteur normal.

## 3. Infrastructure

- DNS : enregistrements A/AAAA, CNAME (révèle souvent l'hébergeur : GitHub
  Pages, Netlify, Vercel, Shopify, Cloudflare), MX, TXT (vérifications Google,
  Facebook, etc.), nameservers (registraire ou hébergeur).
- WHOIS officiel du registre (ACEI/CIRA pour les .ca), vérifié à la source
  avant tout signalement au registraire ou à l'hébergeur : registraire, dates de
  création et d'expiration lues chiffre par chiffre, statut, adresse abuse.
  Un domaine très récent qui copie un site fermé = rebrand probable.
- Certificat TLS : autorité, dates, noms alternatifs (SAN) qui révèlent parfois
  les autres domaines du même opérateur.
- En-têtes HTTP : serveur, CDN, plateforme (x-powered-by, en-têtes Shopify/
  Netlify/Vercel/GitHub Pages).
- Historique : Wayback Machine (anciennes versions, anciens contacts), DNS
  passif public quand il est accessible sans compte.

## 4. Trouver le GitHub du site, quand il est public

Indices qu'un site est hébergé ou stocké sur GitHub :

- CNAME vers *.github.io, en-têtes GitHub Pages, domaine personnalisé branché
  sur GitHub Pages.
- Recherche de code publique GitHub : le nom de domaine exact, une phrase unique
  du site, un identifiant Analytics/GTM, un code promo unique, le nom d'un
  fichier image distinctif.
- Recherche web : « site:github.io [nom] », « github.com [domaine] », le nom de
  la boutique + github.
- Liens dans le code : pied de page du template, commentaires, source maps,
  chemins d'assets qui nomment un compte ou un dépôt.
- Si un dépôt public est trouvé : consigner l'URL, le compte, la date du dernier
  commit public et les empreintes qui relient le dépôt au site. Signaler le dépôt
  à GitHub via son formulaire d'abus si son contenu sert la fraude. Ne jamais
  tenter d'accéder à un dépôt privé ni de deviner des identifiants.

## 5. Relier le réseau (le vrai multiplicateur)

Tenir pour chaque cible une fiche d'empreintes (voir DOSSIER-CIBLE-MODELE.md) et
croiser : identifiants Analytics/GTM/pixel, favicon, template, textes et avis
identiques, adresses crypto, comptes Telegram/Discord/WhatsApp, registraire,
hébergeur, dates de création rapprochées, certificat partagé. Quand deux sites
partagent une empreinte rare, le signalement de l'un cite l'autre : les
plateformes ferment alors le réseau, pas seulement une page.

## 6. Produit de l'étude

Pour chaque cible étudiée : fiche d'empreintes remplie, captures datées,
registraire/hébergeur/plateforme identifiés avec leurs adresses abuse, comptes
liés listés, niveau de preuve, et la liste exacte des canaux à utiliser. C'est
cette fiche qui alimente le signalement et le registre.

## Liste de vérification du code source (décidée le 2026-12-21)

Pour chaque page d'accueil étudiée, relever dans le code public :

1. Identifiants de suivi : Analytics, GTM, pixel Meta, TikTok, Hotjar et autres.
2. Balises de vérification : Google, Bing, Facebook, Pinterest.
3. Commentaires et générateur : thème, outil de génération, nom d'auteur.
4. Source maps et fichiers publics notables.
5. Empreinte du favicon.
6. Certificat TLS : autorité, noms couverts (SAN), sous-domaines publics.
7. Enregistrements DNS publics : vérifications, service de courriel, hébergeur.
8. Archive du HTML datée dans PREUVES/, inscrite à PREUVES/INDEX.md.
9. Croisement entre cibles dans EMPREINTES.md : même identifiant = même réseau
   probable, à présenter comme indice, pas comme preuve définitive.

Limite inchangée : un secret trouvé dans du code public ne s'utilise jamais et
ne se recopie pas; on consigne seulement le fichier et la date, et on le
signale à la plateforme.
