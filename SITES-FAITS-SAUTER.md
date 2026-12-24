# Report-Pro — Sites faits sauter / fermés / suspendus

Mise à jour : 2026-12-24. Sources : registre-local.md, ETAT-CONSOLIDE-2026-12-23.md, ~/memory/topics/report-pro.md, MEMORY.md, LISTES-AGENTS.md.

**Important : ne pas confondre**
- **Fermé/suspendu/retiré** = le site/page ne répond plus, domaine en hold, service suspendu par l'hébergeur/plateforme.
- **Recatégorisé** (ex. FortiGuard « Illegal or Unethical », Norton Warning) = étiquette de réputation seulement, le site peut rester vivant. Les 26 recatégorisations FortiGuard du 2026-12-21 ne sont donc PAS comptées comme fermetures ci-dessous.
- **Confirmé** = réponse écrite du gestionnaire ou vérification DNS/RDAP/HTTP consignée avec date. **Probable** = constat rapporté sans preuve gestionnaire complète, ou cause non prouvée.

## Confirmés — action d'un gestionnaire prouvée

| Site | Date | Qui a agi | Preuve | Statut / surveillance |
|---|---|---|---|---|
| counterfeitbanknotes.com | 2026-12-23 23 h 45 EST | WebNIC (registraire, IANA 460) | Courriel WebNIC ticket 3002629 « domaine suspendu »; ICANN 01713607; DNS NXDOMAIN vérifié 2026-12-24 04 h 10, clientHold | Suspendu, surveillance retour seulement, ne pas re-signaler sans retour vérifié |
| propmoneyhub.com | 2026-12-22 20 h 26 EST | Hostinger Abuse (hébergeur) | Courriel Hostinger, services listés suspendus, dossier WMQ-BXHPT-604 (autre série rapportée XRP-VTSGF-223, à réconcilier) | Suspendu, ne pas re-signaler sans revérification |
| counterfeitprintlab.com | 2026-12-22 21 h 00 EST | Hostinger Abuse (hébergeur/registraire) | Courriel Hostinger, services listés suspendus, dossier NSJ-CHPZR-277 (autre série QNJ-VZGLT-590) | Suspendu, ne pas re-signaler sans revérification |
| superbanknotes.wixsite.com/fakemoney | 2026-12-22 03 h 26 EST | Wix (plateforme) | Désactivé par Wix, réf. 073900410, dossier 3000553509; 404 ensuite | Désactivé, surveillance |
| hoo.be/mymebills | rapporté 2026-12-23 | hoo.be (plateforme) | Page retirée, ticket 125598 (Cutie) | Retiré, rien à refaire sans revérification |

## Confirmés morts/hors ligne — cause exacte non prouvée

| Site | Date constat | Qui a agi | Preuve | Statut / surveillance |
|---|---|---|---|---|
| buymoneybills.com | 2026-12-23 matin, revérifié 15 h 01-15 h 04 | WebNIC (registraire) probable | NXDOMAIN apex+www, RDAP clientHold seul statut, ICANN+Verisign concordants, ticket WebNIC 3002592 | Mort/hold, pas de plainte ICANN, surveillance |
| propmoneysets.com | 2026-12-23 matin | Inconnu (Hostinger demandait preuves 2026-12-22 21 h 27) | DNS non résolu | Non résolu, ne pas re-signaler sans revérification |
| setvault.ca | 2026-12-23 matin, confirmé tombé par Mango | Inconnu | DNS non résolu, NS dns-parking | Tombé, surveillance, Norton pas tant que down |
| official-props.company.site | 2026-12-22 / 23 | Plateforme company.site probable | 404 répété | 404, surveillance |
| fakenotesandcards.com | 2026-12-22 | Inconnu | NXDOMAIN apex+www (Proton Kill) | Fermé, surveillance, ne pas signaler |
| bradmoney.com | 2026-12-22 ~02 h 13 EST | Inconnu | Constaté fermé par Mango en direct; ILOVEWWW n'avait pas fermé | Fermé, surveillance réapparition |
| counterfeitbanknotebills.com | 2026-12-22 | Inconnu | Rapporté fermé (Cutie) | Fermé, surveillance |
| buy-clone-cards (domaine abrégé au registre) | 2026-12-22 | Inconnu | Ne résout pas (Cutie) | Surveillance, ne pas étendre le nom sans source |

## Probables / à revérifier — ne pas annoncer comme fermetures définitives

| Site | Date | État rapporté | Preuve / limite | Statut |
|---|---|---|---|---|
| popularbanknotes.com | 2026-12-22 | Maintenance / suspendu-maintenance | Page maintenance seulement, écarté des envois; aucune réponse gestionnaire de suspension consignée | Probable, surveillance, revérifier avant tout envoi |
| officialprops.ca (avec s, clone) | 2026-12-22/23 | Parking, puis timeout | Parking à recherches associées, timeout ≠ NXDOMAIN prouvé | Probable hors boutique, surveillance. Ne pas confondre avec officialprop.ca protégé |
| officialprops.com / official-props.com / officialprops.company.site | 2026-12-22 | Ne charge pas / ne résout pas / indisponible | Test navigateur rapporté | Probable, surveillance |
| royalcounterfeitbanknotes.com | 2026-12-22 | Stationné vers /lander | Parking, pas une fermeture prouvée | Surveillance, ne pas signaler |
| vilan.life, lnk.bio, propmoneycanada-site.netlify.app | 2026-12-22 | Listés fermés au TABLEAU-ETAT GitHub | Détail/preuve gestionnaire non consignés ici | Probable, revérifier avant de les compter |

## Pas fermés malgré pression (pour éviter les doublons de bilan)
- cloncardnotes.com : vivant DNS Cloudflare au 2026-12-24, WebNIC redemande police/capture, ICANN 01713486. Cloudflare restreint rapporté, à confirmer — pas une fermeture.
- topgradebanknotes.com : vivant IP 192.210.173.226 HostPapa au 2026-12-24, WebNIC demande URL/documentation, ICANN 01713604.
- take.app/officialpropsinc : vivant au 2026-12-23.

## Résumé honnête
- **5 fermetures/suspensions avec action gestionnaire prouvée** : counterfeitbanknotes, propmoneyhub, counterfeitprintlab, superbanknotes (Wix), hoo.be/mymebills.
- **+ 8 morts/hors ligne constatés** sans cause gestionnaire prouvée : buymoneybills, propmoneysets, setvault, official-props.company.site, fakenotesandcards, bradmoney, counterfeitbanknotebills, buy-clone-cards.
- Le reste ci-dessus = probable/surveillance seulement.

## Correction 2026-12-24 — setvault.ca retour vivant
setvault.ca, listé mort ci-dessus (constat 2026-12-23), est REVENU VIVANT le 2026-12-24
(Ultahost 192.142.45.102, registraire CENTRALNIC CANADA INC abuse@key-systems.net).
Signalé le 2026-12-24 : Muse → u-abuse@ultahost.com + abuse@key-systems.net ;
Alicia → relance abuse@key-systems.net ~15 h 08 EST. take.app/officialpropsinc vivant,
signalé par Alicia via formulaire Take App. Surveillance des autres sites fermés aux 48 h,
prochaine vérification 2026-12-26 après-midi.
