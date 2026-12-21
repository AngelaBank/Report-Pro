# Deuxième passe d'analyse — 2026-12-21

Passe faite dans le Chrome de l'utilisateur, 14 h 56–15 h 08 EST, lecture seule.
Limite majeure : l'affichage du code source n'était pas accessible dans cet
environnement (ni raccourcis, ni clic droit, ni inspecteur). Les identifiants
Analytics/GTM/pixel, balises de vérification, commentaires HTML, source maps et
mentions GitHub dans le source restent **non vérifiés** pour les cinq sites.
À la place : robots.txt, sitemaps, index d'API publique et flux WordPress,
destinations réelles des liens, chemins d'images. Aucun secret vu, aucun chemin
interdit visité.

## [setvault.ca](https://setvault.ca/)
- WordPress 7.2 + WooCommerce, auteur public « SVAdmin » (slug svadmin),
  article par défaut « Hello world! » du 2026-12-20 conservé, fuseau vide.
- Espaces d'API publics : LiteSpeed, WooCommerce, Jetpack, ai1wm, npwc.
- Image produit nommée « Gemini_Generated_Image5.jpeg » : photos générées par IA.
- Liens réels : WhatsApp 16132090024 (différent du numéro affiché à la première
  passe), Telegram [@CADSetVault](https://t.me/CADSetVault), Signal, version /us/.

## [canadianpropmoney.org](https://canadianpropmoney.org/)
- Next.js confirmé; sitemap figé au 2026-07-11 (date de build).
- Lien public « Live Catalog Scraper » vers /admin/scraper, non visité.
- Sociétés nommées : « Canadian Prop Money Systems Ltd. » et
  « Cinema Reproduction Ltd. »; WhatsApp +1 647 925-5821.

## [propcanadianmoney.com](https://www.propcanadianmoney.com/)
- Next.js; actif sous assets/aistudio; sitemap dynamique.
- Politique de témoins : analytique optionnelle sans fournisseur nommé.
- « Prop Canadian Money Supply Ltd. », 480 Evans Ave Suite 210, Toronto,
  WhatsApp +1 819 952-8560.

## [topcounterfeitlab.com](https://topcounterfeitlab.com/)
- robots.txt géré par Cloudflare (robots d'IA interdits), actifs sous public/,
  structure qui évoque PHP/Laravel; sitemap daté du 2026-03-24.
- WhatsApp 16043026455 (différent de la première passe),
  Telegram [@topcounterfeitlab](https://t.me/topcounterfeitlab).

## [tigerbills.ca](https://tigerbills.ca/)
- WordPress 7.2 + WooCommerce + Elementor, auteur « RN-Admin », contenu de démo
  Royal Elementor Addons importé tel quel.
- Téléphone +1 647-325-6696, adresse 1000 Finch Ave W Suite 210, Toronto —
  différente de l'adresse d'Ottawa relevée à la première passe : adresses
  incohérentes, indice de fausse identité.

## Empreintes partagées
- Aucun identifiant de suivi comparable, faute de source : volet toujours ouvert.
- canadianpropmoney.org et propcanadianmoney.com : même pile Next.js, même style
  de robots et de sitemap, même sélecteur de devises — gabarit ou développeur
  commun possible, pas une preuve d'opérateur commun.
- setvault.ca et tigerbills.ca : même WordPress 7.2, WooCommerce, LiteSpeed,
  Jetpack et mêmes réglages par défaut, mais auteurs et téléphones différents —
  installations indépendantes probables.
- Coïncidence notée sans conclusion : « Suite 210 » à Toronto chez
  propcanadianmoney.com et tigerbills.ca.
- Aucun GitHub dans les documents lus.

## Pour fermer le volet source
Ouvrir manuellement l'affichage du code source dans Chrome sur chaque page
d'accueil, ou fournir le HTML des pages, puis chercher : G-, GTM-, pixel,
vérifications de propriété, commentaires, github.com.
