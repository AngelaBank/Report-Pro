# Première analyse de code — 2026-12-21

Analyse publique en lecture seule, 14 h 51–14 h 55 EST. Aucun formulaire soumis,
aucun vendeur contacté, aucun compte créé. Limite de cette passe : le contenu
rendu, les liens et certaines URL d'images étaient visibles, pas le HTML brut du
head. Les identifiants Analytics/GTM/pixel, commentaires HTML et secrets
éventuels dans le source complet restent donc **non vérifiés** — ce n'est pas
une preuve d'absence. Aucun secret observé. Aucun lien github.com/github.io
observé dans les pages, et une recherche web ciblée le même jour n'a trouvé
aucun dépôt GitHub public pour ces cinq domaines.

## [setvault.ca](https://setvault.ca/)
- En ligne. WordPress/WooCommerce (wp-admin, wp-content/uploads, panier,
  sitemap type Yoast). Favicon dans wp-content/uploads/2026/12/.
- Piles de 100 billets à 195 $ CA, bundle 427,50 $ CA, codes XMASBUNDLE50 et
  XMASB2G1. Paiement non nommé sur l'accueil.
- Contacts publiés : WhatsApp +1 (672) 800-2139, Telegram
  [t.me/setvault](https://t.me/setvault) (à recouper avec @CADSetVault déjà au
  registre), Signal, support@setvault.ca. Aucun Discord observé.

## [canadianpropmoney.org](https://canadianpropmoney.org/)
- En ligne. Indices Next.js (/_next/image, 404 Next.js). robots.txt interdit
  /admin/, /api/, /checkout/. Pied de page : lien « Live Catalog Scraper » vers
  /admin/scraper, non visité (interdit par robots.txt).
- Produits intitulés « Buy Counterfeit … Canadian Bills », 200 $ par pile,
  commande par constructeur intégré puis WhatsApp +1 647 925-5821,
  sales@canadianpropmoney.org. Aucun Telegram/Discord observé.
- Hébergeur exact non vérifié.

## [propcanadianmoney.com](https://www.propcanadianmoney.com/)
- En ligne. Next.js; un actif contient « assets/aistudio » (indice possible
  Google AI Studio, sans preuve d'hébergement). robots.txt quasi identique à
  canadianpropmoney.org.
- « From CA$150 », paiement Interac, crypto, PayPal Goods & Services,
  WhatsApp +1 819 952-8560, info@propcanadianmoney.com, adresse publiée à
  Toronto. Aucun Telegram/Discord observé.

## [topcounterfeitlab.com](https://topcounterfeitlab.com/)
- En ligne. robots.txt avec bloc Cloudflare Managed, chemins /storage/,
  /vendor/, /node_modules/ (évoque PHP/Laravel ou script PHP), images sous
  public/front-asset/, favicon en 404 LiteSpeed. Indice fort Cloudflare +
  LiteSpeed, plateforme exacte non confirmée.
- Promesses explicites d'usage réel (magasins, distributeurs, casinos),
  cartes clonées, faux documents; paiement crypto seulement.
  Telegram [t.me/topcounterfeitlab](https://t.me/topcounterfeitlab),
  WhatsApp +1 (406) 260 9716, sales@topcounterfeitlab.com.

## [tigerbills.ca](https://tigerbills.ca/)
- En ligne. WordPress/WooCommerce, sitemap wp-sitemap.xml, favicon 404
  LiteSpeed. Prix boutique 99 $ à 13 233 $.
- Promesses explicites d'usage réel et cartes clonées pour distributeurs et
  terminaux. info@tigerbills.ca, adresse publiée à Ottawa. Aucun
  WhatsApp/Telegram/Discord observé.

## Liens entre sites
- Aucun compte de contact partagé, aucun lien croisé direct observé.
- setvault.ca, canadianpropmoney.org et propcanadianmoney.com partagent le même
  gabarit de promesses marketing : empreinte de texte/template, pas une preuve
  d'exploitant commun.
- Rapprochement le plus net : canadianpropmoney.org et propcanadianmoney.com
  (Next.js, robots.txt quasi identique, mêmes titres de produits, commande
  WhatsApp).
- topcounterfeitlab.com et tigerbills.ca : même positionnement explicitement
  illicite et 404 LiteSpeed des deux côtés, sans prouver même hébergeur.

## Prochaine passe
- Lire le HTML brut public (head, identifiants de suivi, commentaires) avec le
  navigateur Chrome de l'utilisateur pour vérifier GA/GTM/pixel et croiser les
  empreintes entre les cinq sites.
- WHOIS officiel, DNS/CNAME et certificat TLS de chaque domaine pour identifier
  registraire, hébergeur et adresses abuse exactes.
