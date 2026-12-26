# Report-Pro — documentation du projet

Dernière mise à jour de cette version : 2026-12-25.

## Présentation

Report-Pro est un projet de documentation et de signalement concernant des
sites qui offrent des billets de banque canadiens contrefaits ou des cartes
clonées. Ce répertoire rassemble l'état connu des dossiers : sites observés,
statut constaté, registraire et hébergeur identifiés, et prochaine action
prévue par la coordination du projet.

Ce document est descriptif. Il présente des faits et l'état du travail en
cours. Les décisions d'action appartiennent aux personnes responsables du
projet et, pour chaque collaborateur, à la personne qui l'autorise.

## Priorités actuelles

L'ordre ci-dessous reflète les priorités établies par la coordination le
2026-12-25. Le statut est celui constaté à cette date ; chaque dossier fait
l'objet d'une revérification avant toute nouvelle démarche.

| # | Site | Statut constaté | Registraire / hébergeur identifiés | Prochaine action prévue |
|---|------|-----------------|------------------------------------|-------------------------|
| 1 | propcanadianmoney.com | En ligne le 2026-12-25 ; dossier préparé, brouillon en attente d'approbation | Cloudflare (IANA 1910) / Vercel | Suivi des dossiers ouverts auprès du registraire et de l'hébergeur |
| 2 | canadianpropmoney.org | En ligne le 2026-12-25 ; dossier préparé, brouillon en attente d'approbation | Cloudflare (IANA 1910) / Vercel | Suivi des dossiers ouverts auprès du registraire et de l'hébergeur |
| 3 | supercounterfeitlab.com | En ligne ; relance envoyée au registraire le 2026-12-25 avec preuves | GKG.Net (IANA 93) | Attente de réponse du registraire ; dossiers complémentaires des collaborateurs |
| 4 | faussemonnaie.com | En ligne ; signalement confirmé envoyé le 2026-12-24 | Hello (IANA 1924) | Attente de réponse ; canaux de réputation restants |
| 5 | billsccnotes.com | **Désactivé le 2026-12-25** par NameSilo (ticket #33198702) ; aucune réponse revérifiée le 2026-12-25 soir | NameSilo (IANA 1479) | **Surveillance retour 48 h seulement** ; aucun nouvel envoi sans retour vivant revérifié |
| 6 | bradmoney.com | En ligne ; signalement confirmé envoyé le 2026-12-24 | Shinjiru (IANA 1741) | Attente de réponse ; canaux de réputation restants |
| 7 | setvault.ca | Revenu en ligne le 2026-12-24 après une période hors ligne | CentralNic Canada / UltaHost (à reconfirmer en double source) | Ronde coordonnée de signalements ; suivi du formulaire CleanDNS déjà soumis |
| 8 | topgradebanknotes.com | En ligne ; plainte ICANN 01713604 ouverte le 2026-12-23 | WebNic.cc (IANA 460) / HostPapa | Réponse au registraire préparée, en attente de confirmation d'envoi |
| 9 | cloncardnotes.com | En ligne (www) ; plainte ICANN 01713486 ouverte le 2026-12-23 | WebNic.cc (IANA 460) / origine derrière Cloudflare | Réponse au registraire préparée, en attente de confirmation d'envoi |

## Sites hors périmètre

Les sites suivants sont exclus du périmètre de signalement du projet. Cette
liste est une donnée de référence de la coordination :

- officialprop.ca
- canadaprop.com
- propcanada.com
- propcanada.ca

Le site officialprops.ca (avec un « s ») est un site distinct, observé comme
clone, et figure dans le registre des cibles.

## Sites fermés sous surveillance

Des sites anciennement actifs sont revérifiés toutes les 48 heures. Parmi les
fermetures constatées : counterfeitbanknotes.com (suspendu par son registraire
le 2026-12-23), propmoneyhub.com, counterfeitprintlab.com,
superbanknotes.wixsite.com/fakemoney, hoo.be/mymebills et billsccnotes.com (désactivé par NameSilo le 2026-12-25, ticket #33198702, surveillance retour 48 h). Le site
getvault.ca, dont le nom ne se résolvait pas le 2026-12-24, est aussi sous
surveillance. Le site realcounterfeitnotes.com n'est plus surveillé, sur
décision de la coordination.

## Organisation de la documentation

- `README.md` — ce document : présentation, priorités, périmètre.
- `METHODE.md` — description du processus de vérification et de documentation
  utilisé par le projet.
- `ETAT-2026-12-25.md` — état détaillé des dossiers et des collaborateurs à
  cette date.
- `DOCUMENTATION-COMPLETE.md` — documentation de chaque envoi, message exact
  inclus, fiche par site, carte des infrastructures, inventaire des
  captures, délais de relance (ajout du 2026-12-25).
- `REGISTRE-ENVOIS.csv` — registre des envois, une ligne par envoi, en ajout
  seulement.

Les preuves (captures datées) sont conservées par la coordination et
référencées par dossier. Leur publication dans ce répertoire est en cours.
