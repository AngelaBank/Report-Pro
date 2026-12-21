# Tableau de bord Report Pro

Compteurs au **2026-12-21**. À mettre à jour après chaque ronde, chaque résultat
reçu et chaque vérification d'état. Toujours définir l'unité comptée et garder
le même dénominateur d'une mise à jour à l'autre.

## État des cibles

| Compteur | Nombre | Détail |
|---|---:|---|
| Dossiers de compétiteurs constitués | 43 | Balayage du 2026-12-20 : 29 forts, 11 moyens, 3 à vérifier |
| Sites à afficher dans la liste malveillante | 38 | Préparation locale, publication en attente d'approbation |
| Comptes Telegram à afficher | 13 + 2 à vérifier | Aucun signalement Telegram envoyé pour l'instant |
| Signaler tout de suite, pas sur nos sites | 5 | setvault.ca, playmoviemoney.com, lnk.bio/notesexpressCA, topnotchbanknotes.com, propcanadianmoney.com |
| Dénoncer sur nos sites jusqu'à fermeture | 7 | topcounterfeitlab.com, propcanadianmoney.com, bradmoney.com, tigerbills.ca, cloncardnotes.com, topnotchbanknotes.com, propmoneyhub.com (2 recoupent la liste précédente) |
| Sites vérifiés en ligne le 2026-12-21 | 5 / 5 analysés | setvault.ca, canadianpropmoney.org, propcanadianmoney.com, topcounterfeitlab.com, tigerbills.ca |
| Fermés — ne pas signaler | 7 | OfficialProps.ca (site, depuis le 2026-12-17) + 6 fermés/stationnés/non enregistrés du 2026-12-20 |
| Bannis par la plateforme | 1 | lnk.bio/notesexpressCA, banni par Lnk.Bio le 2026-12-20 |
| Recatégorisés par un fournisseur de sécurité | 4 | FortiGuard : OfficialProps.ca en Phishing; playmoviemoney.com, lnk.bio/notesexpressCA et topnotchbanknotes.com en Illegal or Unethical |
| Bloqués par un antivirus | 1 | OfficialProps.ca, confirmé par Bitdefender (cas 01216553) |

## Rondes de signalement

| Ronde | Résultat |
|---|---|
| OfficialProps.ca, depuis le 2026-12-14 | 15+ canaux envoyés/confirmés; site hors ligne le 2026-12-17; reste Malwarebytes, Palo Alto, Hostinger, AbuseRadar, Telegram, Facebook |
| Trois cibles, 2026-12-20 | Google 6/6, Microsoft 3/3, FortiGuard 6/6, Norton 6/6, lnk.bio 2/2, Centre antifraude 6/6, courriels registraires/APWG 10/10 |
| Linktree OfficialProps, 2026-12-20 | Double signalement accepté, révision annoncée sous 24 h — résultat à vérifier |
| Bloqué | ScamAdviser 0/6, compte exigé, aucun compte créé |

## Efficacité des canaux (ce qui a réellement produit un résultat)

| Canal | Résultat observé | Leçon |
|---|---|---|
| Plateforme de liens (lnk.bio) | Bannissement en moins d'un jour | Toujours commencer par la plateforme qui héberge la page |
| FortiGuard | 4 recatégorisations confirmées par courriel | Rapide, répond aux deux adresses |
| Bitdefender | Blocage confirmé, cas numéroté | Bon pour le blocage antivirus |
| Registraire (Openprovider) | Rapports consignés, en révision; site fermé ensuite | Ne pas attribuer la fermeture sans confirmation |
| Centre antifraude | Références données pour chaque envoi | Utile pour la trace officielle |
| ScamAdviser | Bloqué, compte exigé | Ne pas créer de compte sans l'accord de l'utilisateur |
| Google / Microsoft / Norton | Acceptés, résultats non confirmés par courriel | Vérifier l'état dans leurs outils, pas seulement l'envoi |

## Prochaines actions

1. Vérifier le résultat du signalement Linktree OfficialProps.
2. setvault.ca : montrer les pages, approbation, ronde complète.
3. Telegram @canadianpropmoneyinc : texte exact à approuver, puis un par un.
4. Deuxième passe d'analyse de code (HTML brut, identifiants de suivi) sur les
   5 sites analysés le 2026-12-21.
5. Relances des cibles toujours en ligne après leur délai de révision, avec
   preuve nouvelle.


## Vue visuelle (2026-12-21)

```mermaid
pie title État des cibles suivies
    "En ligne à signaler" : 38
    "Fermées" : 7
    "Bannies" : 1
```

```mermaid
xychart-beta
    title "Signalements acceptés par canal (rondes récentes)"
    x-axis ["Google", "Microsoft", "Norton", "FortiGuard", "Centre antifraude", "Registraire", "Plateformes"]
    y-axis "Acceptés" 0 --> 12
    bar [9, 6, 9, 9, 9, 5, 4]
```

Résultats confirmés : 1 site fermé, 1 compte banni, 4 recatégorisations
FortiGuard, 1 blocage Bitdefender. Détail dans RESULTATS.md.

## Efficacité par canal (au 2026-12-21)

| Canal | Envoyés | Résultats confirmés | Délai observé | Verdict |
|---|---|---|---|---|
| Plateformes (lnk.bio, Linktree, Take App) | plusieurs | 1 bannissement (notesexpressCA), révisions en cours | moins de 24 h pour lnk.bio | Le plus rapide, toujours en premier |
| FortiGuard | 9+ | 4 recatégorisations | le jour même ou le lendemain | Très efficace pour classer |
| Bitdefender | 1 | 1 URL bloquée, cas 01216553 | le jour même | Efficace, demande un suivi par courriel |
| Google Safe Browsing, Microsoft, Norton | 13+ | acceptés, classification en attente | jours | À relancer à 7 jours si non classés |
| Registraires (Openprovider) | 3+ | en révision, références reçues | jours à semaines | Lent, mais peut fermer le domaine |
| Centre antifraude du Canada | 6+ | références reçues | dossier, pas de fermeture directe | Pour le dossier officiel |
| ScamAdviser | 0/6 | bloqué, compte exigé | — | Ne pas créer de compte sans le go de l'utilisateur |

Mettre ce tableau à jour après chaque ronde, à partir du registre.

## Scores de priorité (grille PLAN-ACTION.md, calculés le 2026-12-21)

Danger des promesses /30, activité réelle /25, niveau de preuve /20,
réseau /15, ancienneté et visibilité /10. 80+ attaquer tout de suite,
50-79 ronde suivante, moins de 50 surveiller.

| Cible | Danger | Activité | Preuve | Réseau | Visibilité | Total |
|---|---|---|---|---|---|---|
| topcounterfeitlab.com | 30 | 22 | 18 | 12 | 8 | **90** |
| setvault.ca | 26 | 24 | 19 | 10 | 6 | **85** |
| canadianpropmoney.org | 27 | 22 | 17 | 11 | 7 | **84** |
| tigerbills.ca | 28 | 20 | 16 | 9 | 7 | **80** |
| propcanadianmoney.com | 26 | 20 | 17 | 11 | 5 | **79** |

Ordre d'attaque suivant : topcounterfeitlab.com et tigerbills.ca (pages exactes
à montrer à l'utilisateur), relances des trois rondes déjà envoyées.
