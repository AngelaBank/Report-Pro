# Registre des signalements

Ce qui a déjà été fait, pour répéter et optimiser sans renvoyer aveuglément.
Mettre à jour après chaque envoi : cible, canal, agent, adresse, date,
confirmation ou référence, résultat, prochaine relance. États distincts :
préparé ≠ envoyé ≠ accepté ≠ classé/bloqué ≠ fermé.

## Règle anti-doublon (décidée le 2026-12-21)

Avant chaque ronde, vérifier ici ce qui a déjà été envoyé, à qui, par quel
agent, avec quel numéro de dossier. Une approbation expirée ou un envoi non
confirmé se note « non envoyé », jamais « envoyé », et ne se réessaie que sur
le go de l'utilisateur.

**Plusieurs agents, plusieurs signalements uniques.** Quand plusieurs
intelligences artificielles signalent la même cible au même canal, ce ne sont
pas des doublons pour nous : chaque signalement compte comme un signalement
unique, parce que nous en ferons beaucoup. Le registre sert à savoir qui a
fait quoi et à coordonner les rondes, pas à empêcher un autre agent de
signaler. La seule limite : si un destinataire demande explicitement de ne
plus recevoir de signalements pour une URL, on le consigne ici et on respecte
sa demande.
## États d'un site (à distinguer, décidé le 2026-12-21)

Noter l'état exact et la date du contrôle, jamais une conclusion hâtive :

- **En ligne et vendant** : la boutique répond et prend des commandes.
- **410 Gone** : le serveur dit que la page a été retirée volontairement.
- **404** : peut signifier déplacé ou temporaire; revérifier le lendemain
  avant de conclure quoi que ce soit.
- **Domaine stationné** : page d'attente, aucune vente.
- **Bloqué aux robots** : le site répond aux humains mais refuse les tests
  automatisés; vérifier dans un vrai navigateur.
- **Fermé** : seulement après des contrôles répétés à des dates différentes.
  Un seul contrôle ne prouve jamais « fermé pour toujours ».

## OfficialProps.ca (avec S) — depuis le 2026-12-14

Site hors ligne depuis le 2026-12-17; domaine enregistré jusqu'au 2028-05-02,
nameservers chez le registraire. Vérification hebdomadaire le lundi, changements
seulement. Ne pas re-signaler le site fermé; traiter ses pages liées encore
actives selon approbation.

Envoyés/confirmés : Bureau de la concurrence du Canada, Google Safe Browsing,
Netcraft, ScamAdviser, Bing/Microsoft, Norton, Bitdefender (cas 01216553, URL
confirmée malveillante et bloquée), ESET, Trend Micro, FortiGuard (recatégorisé
Phishing), Avast, AVG, Linktree, Scam Detector, WOT (commentaire publié), Take
App (rapport reçu, en révision), Openprovider (refs 162782, 162785, 162791, en
révision). CRDF Labs : URLs non acceptées, 0 classée malveillante.

Encore ouvert : Malwarebytes (connexion sécurisée de l'utilisateur requise),
Palo Alto, clic de confirmation Trend Micro, courriels Hostinger, AbuseRadar et
Telegram, Facebook okanaganpayments, réponse Bitdefender préparée mais non
envoyée (attendre le oui de l'utilisateur, ne pas redemander).

Détails manquants pour les formulaires qui les exigent : montant, date exacte,
produit, cryptomonnaie, portefeuille, hash, identifiant Telegram. Ne jamais les
inventer.

## Ronde trois cibles — 2026-12-20 soir

Cibles approuvées : playmoviemoney.com, lnk.bio/notesexpressCA,
topnotchbanknotes.com. Deux adresses quand le canal le permettait.

- Google Safe Browsing : 6/6 acceptés
- Microsoft : 3/3 (formulaire sans champ contact, un par cible)
- FortiGuard : 6/6; résultat : les trois cibles recatégorisées
  « Illegal or Unethical » (courriels Fortinet, 2026-12-20 soir – 2026-12-21)
- Norton : 6/6, révision annoncée sous 48 heures ouvrables
- lnk.bio : 2/2; résultat : utilisateur notesexpressCA banni (confirmé par
  courriel aux deux adresses)
- Centre antifraude du Canada : 6/6 avec références
  (playmovie 2026-8QM5-GQ2F-Y, 2026-FCNE-3SCY-P;
  express 2026-R988-NAWE-F, 2026-X7T5-2E5A-W;
  topnotch 2026-3WYE-BPNC-5, 2026-2DWS-TM5T-N)
- Registraires et APWG par courriel : 10/10 envoyés, en anglais, formulations
  différentes
- ScamAdviser : 0/6 bloqué, compte exigé, aucun compte créé

Transparence : les premiers envois Google précédaient les règles « anglais,
formulations différentes » et ont été divulgués à l'utilisateur; le premier envoi
depuis kiwikawi@muse.ai portait l'ancien nom d'affichage, changé ensuite pour
Claude Grenier et divulgué.

## Linktree OfficialProps — 2026-12-20 soir

Double signalement de linktr.ee/OfficialProps accepté (une fois par adresse),
transmis à Trust and Safety, révision annoncée sous 24 h. Vérifier le résultat
avant tout nouvel envoi.

## À faire ensuite, dans l'ordre

1. Vérifier le résultat du signalement Linktree OfficialProps.
2. setvault.ca : montrer les pages, approbation, puis ronde complète (canaux
   préparés : Openprovider, Google, ScamAdviser, FortiGuard, Microsoft, Norton,
   Centre antifraude, APWG).
3. Telegram : préparer le texte exact pour @canadianpropmoneyinc, approbation,
   puis les autres comptes un par un.
4. Cibles « dénoncer jusqu'à fermeture » restantes, ronde par ronde approuvée.
5. Relances des cibles toujours en ligne après leur délai de révision, avec
   preuve nouvelle et référence du premier envoi.

## setvault.ca — ronde du 2026-12-21 (approuvée par l'utilisateur)

- Openprovider/Registrar.eu : 2 envois acceptés, billets 83177407 et 83177411
  (le premier avec l'ancienne deuxième adresse, avant le changement de règle;
  le second avec kiwikawi@muse.ai).
- Google Safe Browsing : 1 envoi accepté, aucune référence.
- Microsoft : 1 envoi accepté, aucune référence.
- Norton Safe Web : 1 contestation « Report False Negative » acceptée
  (site classé « Sécurisé »), examen sous 48 heures ouvrables.
- FortiGuard : 1 demande de révision acceptée, catégorie suggérée Illegal or
  Unethical (constaté : Not Rated, Moderate Risk).
- Centre antifraude du Canada : 1 signalement témoin accepté, référence
  2026-BJQK-YMGR-T.
- APWG et abuse@telegram.org : courriels envoyés des deux adresses (avant le
  changement de règle pour l'adresse personnelle).
- Instagram @setvault.ca : bloqué, aucune session connectée dans le Chrome.
- Telegram @CADSetVault dans l'application : bloqué, Telegram Web non connecté.
- ScamAdviser : bloqué, compte exigé, aucun créé.

## canadianpropmoney.org et propcanadianmoney.com — ronde du 2026-12-21

10 envois acceptés, un par canal et par site, Claude Grenier / kiwikawi@muse.ai,
témoin : Google Safe Browsing 2/2, Microsoft 2/2, Norton 2/2 (contestations,
sites classés « Sécurisé », examen 48 h ouvrables), FortiGuard 2/2
(canadianpropmoney.org était Business/Moderate Risk, recatégorisation demandée;
propcanadianmoney.com déjà Illegal or Unethical/High Risk depuis le 2026-12-20,
maintien demandé), Centre antifraude 2/2 : canadianpropmoney.org référence
2026-NYRJ-2AFE-N, propcanadianmoney.com référence 2026-N5Y4-TU5A-W.
Reste : registraire/hébergeur vérifiés à la source, APWG, ScamAdviser.

- 2026-12-22 : Wix a désactivé superbanknotes.wixsite.com/fakemoney pour violation de ses conditions (réponse 3 h 26 EST, réf. Wix 073900410, dossier 3000553509, Centre antifraude 2026-UK9K-UB4F-Z). Fermeture confirmée par la plateforme. Telegram @Superbills reste à signaler.
- 2026-12-22 tigerbills.ca : Google/Microsoft/Norton/FortiGuard/Centre antifraude acceptés, réf. 2026-AR6Z-ZP5V-E.
- 2026-12-22 superbillslab.com : Google/Microsoft/Norton/FortiGuard/Centre antifraude acceptés, réf. 2026-Y5PG-XGCQ-H.
- 2026-12-22 Telegram : 5 courriels envoyés (@Officialpropsonlychannel, @OfficialPropsVouches, @topnotchbanknotes, theofficialcanadadistribution1, @Craigbills87), 7 bloqués limite quotidienne à renvoyer 2026-12-23.
- 2026-12-22 legalcounterfeitnotes.com : 5/5 acceptés, Centre antifraude 2026-DRJ3-PNEB-C.
- 2026-12-22 popularbanknotes.com 5/5, Centre antifraude 2026-6EXK-RSRT-V.
- 2026-12-22 clonedcarddroppers.com 5/5, 2026-TCD5-P8QK-C.
- 2026-12-22 darkvaultstore.com 5/5, 2026-7WV9-B8WB-H.
- 2026-12-22 officiallookhub.com 5/5, 2026-G4QZ-QRKX-R.
- 2026-12-22 calidadnotes.com 5/5, 2026-AY59-G8RJ-N.
- 2026-12-22 counterfeitfutures.com 4/5 confirmés, Microsoft incertain non répété, 2026-9R9Q-GA7Y-4.
- 2026-12-22 counterfeit-note.com 5/5, 2026-BFGN-H83K-G.
- 2026-12-22 WhatsApp (formulaire officiel whatsapp.com/contact, nouvel essai programmé ~10 h 30 EST, un formulaire par numéro, Claude Grenier / kiwikawi@muse.ai, témoin) : premier numéro +1 819 952-8560 ([propcanadianmoney.com](https://www.propcanadianmoney.com/)) — envoi refusé par le site après un seul clic, message exact affiché : « Une erreur est survenue. Veuillez patienter et réessayer. » Aucune confirmation, aucune référence. Arrêt immédiat selon la consigne, sans réessai : +1 406 260 9716 / lien réel +1 604 302-6455 ([topcounterfeitlab.com](https://topcounterfeitlab.com/)) et +1 647-325-6696 ([tigerbills.ca](https://tigerbills.ca/)) non tentés. Les 3 numéros restent à signaler; prochain essai seulement sur le go de l'utilisateur.
- 2026-12-22 topcounterfeitnotes.com 5/5, 2026-JPZ6-NKUN-5.
- 2026-12-22 buyclonecards.com 5/5, 2026-GK6K-6SHT-P.
- 2026-12-22 ccgloballovers.com 5/5, 2026-DFY6-736Z-3.
- 2026-12-22 moneycraving.site 5/5, 2026-43M2-DS6T-H.
- 2026-12-22 eazypassshop.com 5/5, 2026-FXH3-7STQ-A.
- 2026-12-22 FortiGuard buyclonecards.com reclassé Illegal or Unethical.
- 2026-12-22 FortiGuard « Illegal or Unethical » : topcounterfeitnotes.com/buy-cad-bills-2026-guide/ (Centre antifraude 2026-JPZ6-NKUN-5), ccgloballovers.com/product/counterfeit-100-cad-bills/ (2026-DFY6-736Z-3), eazypassshop.com/product/cloned-credit-cards/ (2026-FXH3-7STQ-A), moneycraving.site/product/buy-fake-money-canada/ (2026-43M2-DS6T-H). Classé, pas fermé.
- 2026-12-22 WhatsApp Support, courriel reçu 16 h 25 EST : dossier 2035912960700957 pour le signalement du +1 647 925-5821 (canadianpropmoney.org). Le courriel est un sondage de satisfaction; il ne confirme ni bannissement ni fermeture.
- 2026-12-22 discreetclonedcard.com 5/5, 2026-ASSE-CPRR-T.
- 2026-12-22 allbanknote.com 5/5, 2026-NRQ3-R34H-G.
- 2026-12-22 authenticnotesandcards.com 5/5, 2026-BQXK-4CC2-B.
- 2026-12-22 darkwebmarketsupply.com 4/5 confirmés, Norton incertain, 2026-KKVA-PF3W-S.
- 2026-12-22 super-noteslab.com 4/5 confirmés, Norton incertain, 2026-5MW8-DEUH-W.
- 2026-12-22 take.app/officialpropsinc 4/5 confirmés Norton incertain 2026-UJ86-EWSR-W.
- 2026-12-22 realmoneyworld.com 5/5 2026-877W-UW9N-D.
- 2026-12-22 worldnoteslab.com 5/5 2026-C5FF-WPD4-6.
- 2026-12-22 propsmoneymaster.com 5/5 2026-66ZQ-8J4A-E.
- 2026-12-23 Telegram abuse@telegram.org (relance programmée 9 h 05 EST, 7 comptes approuvés le 2026-12-22, un courriel par compte, Claude Grenier / kiwikawi@muse.ai, témoin) : AUCUN envoi effectué. L'envoi depuis la tâche programmée a été refusé par le système de courriel (les envois Muse Mail partent seulement depuis le clavardage); la limite quotidienne n'a donc pas été testée. Comptes toujours à envoyer, aucun doublon créé : [@OfficialPropsCAD](https://t.me/OfficialPropsCAD), [@craigbills245](https://t.me/craigbills245), [@fakenotesandclonecardcc](https://t.me/fakenotesandclonecardcc), [@morgan5014](https://t.me/morgan5014), [@Frink002](https://t.me/Frink002), [@Ranko3222](https://t.me/Ranko3222), [@Superbills](https://t.me/Superbills). Ne pas renvoyer les 5 partis le 2026-12-22. Prochaine étape : envoi depuis le clavardage, un courriel distinct par compte.
