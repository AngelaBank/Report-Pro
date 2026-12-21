# Où signaler — répertoire des canaux

Tous les endroits où signaler, par type de cible. Vérifier l'adresse du formulaire
le jour même : les formulaires déménagent. Consigner dans le registre le canal
exact utilisé, la date et la confirmation.

## 1. Plateforme qui héberge la page, la boutique ou le compte

Le canal le plus efficace : c'est lui qui peut supprimer la page.

- Page de liens : bouton « Report » de Linktree, lnk.bio, hoo.be, Beacons.
- Boutique hébergée : signalement fraude de la plateforme (Take.app, Shopify,
  Wix, Squarespace, WooCommerce/Automattic selon l'hébergeur réel).
- Hébergement statique : abuse de Netlify, Vercel, GitHub Pages (voir
  ETUDE-SITE-ET-CODE.md pour identifier l'hébergeur et un éventuel dépôt GitHub).
- Réseaux sociaux : signalement dans l'application, catégorie fraude/arnaque,
  sur la publication ET sur le compte (Facebook, Instagram, TikTok).
- Telegram : signalement dans l'application, courriel individuel à
  abuse@telegram.org avec preuves, @NoToScam pour l'usurpation d'identité.
- Discord : outil de signalement du message ou de l'utilisateur; pour un serveur
  entier voué à la fraude, formulaire Trust & Safety de Discord avec le lien
  d'invitation, les identifiants et des captures datées.

## 2. Registraire et hébergeur du domaine

- Registraire : adresse abuse publiée dans le WHOIS officiel (pour les .ca, le
  registre de l'ACEI/CIRA). Exemples déjà utilisés : Openprovider,
  DomainAbuse@service.aliyun.com, abuse@gkg.net.
- Hébergeur et CDN : adresse abuse de l'hébergeur identifié par les DNS et les
  en-têtes HTTP; Cloudflare a son formulaire d'abus dédié quand le site passe
  par son réseau.
- Joindre : URL exacte, captures datées, catégorie, demande précise de suspension
  ou de révision.

## 3. Navigateurs et fournisseurs de sécurité

Ils classent et bloquent; ils ne ferment pas le site, mais ils coupent le trafic.

- Google Safe Browsing : https://safebrowsing.google.com/safebrowsing/report_phish/
  (ne pas utiliser le formulaire « report_error », qui sert à contester un
  avertissement). État d'une URL : Transparency Report, Safe Browsing site status.
- Microsoft / SmartScreen :
  https://www.microsoft.com/en-us/wdsi/support/report-unsafe-site-guest
  (formulaire invité, pas de champ contact : un seul envoi par cible).
- Norton Safe Web : https://safeweb.norton.com/ — chercher le site, puis
  demander une réévaluation.
- FortiGuard : https://www.fortiguard.com/webfilter — vérifier la catégorie,
  puis « Request a Review », catégorie suggérée « Illegal or Unethical » quand
  c'est le cas.
- Bitdefender, ESET, Avast/AVG, Trend Micro, Malwarebytes, Palo Alto
  (urlfiltering.paloaltonetworks.com), Netcraft, CRDF Labs, VirusTotal, URLVoid :
  formulaire de soumission d'URL de chaque fournisseur; certains exigent un
  compte (ne jamais en créer un sans le demander à l'utilisateur).
- Réputation : ScamAdviser (compte exigé le 2026-12-20), Scam Detector, WOT.

## 4. Autorités et organismes

- Centre antifraude du Canada : signalement en ligne à
  reportcyberandfraud.canada.ca (victime ou témoin, anonyme possible),
  1-888-495-8501. Garder la référence donnée.
- Bureau de la concurrence du Canada : pratiques commerciales trompeuses.
- Police locale : seulement s'il y a une perte personnelle réelle.
- AMF : seulement si une plateforme d'investissement ou de crypto-trading est
  impliquée.
- APWG : reportphishing@apwg.org.
- BitcoinAbuse : seulement si le paiement était en bitcoin, avec l'adresse du
  portefeuille réellement utilisée.

## 5. Paiements et boutiques

- Plateforme de boutique ou de paiement identifiable (Take.app, Shopify, etc.) :
  signalement fraude avec l'URL de la boutique.
- Adresses crypto publiées par la cible : les consigner comme preuve et comme
  empreinte pour relier les sites entre eux; ne jamais envoyer d'argent ni
  contacter le vendeur pour « tester ».

## Choisir les canaux selon la cible

| Type de cible | Canaux en premier | Puis |
|---|---|---|
| Site de vente | plateforme/hébergeur, registraire | Google, Microsoft, Norton, FortiGuard, Centre antifraude, APWG |
| Page de liens | la plateforme de liens | Google, FortiGuard, Centre antifraude |
| Compte Telegram/Discord/social | l'application elle-même | Centre antifraude, APWG si URL liée |
| Clone/usurpation d'un site fermé | registraire, hébergeur, plateforme des comptes liés | navigateurs et sécurité, autorités |
| Contrefaçon « usage réel » | plateforme, registraire, autorités | sécurité et réputation |
