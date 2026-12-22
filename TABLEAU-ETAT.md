# Tableau d'état — 2026-12-22

## Fermés

- superbanknotes
- OfficialProps.ca
- lnk.bio
- vilan.life
- bradmoney
- netlify

## Protégés

- officialprop.ca (sans s)
- etc.

## À faire

- WhatsApp — 10 h 30
- Telegram
- Interac
- Cutie — confirmations
- Glitch
- Cinq nouveaux

## Fait

- tigerbills — 2026-AR6Z-ZP5V-E

## Ordre de signalement

Suivre cet ordre pour chaque cible, sans sauter d'étape :

1. **Vivant** — vérifier que la cible (site ou compte) est encore en ligne et active.
2. **CAD** — confirmer le lien avec le Canada / les dollars canadiens (CAD) : prix, public ou paiement visé au Canada.
3. **Protégé** — vérifier que la cible n'est pas dans la liste des protégés ci-dessus ; si elle y est, ne pas signaler.
4. **Preuves** — recueillir les preuves avant tout envoi : captures, URL exactes, dates, courriel de paiement le cas échéant.
5. **Antifraude** — préparer le signalement antifraude avec les preuves recueillies.
6. **Bon destinataire** — choisir le bon destinataire / canal pour cette cible (voir [CANAUX-LIMITES.md](CANAUX-LIMITES.md)).
7. **Envoi espacé** — poser un verrou dans [LOCKS.md](LOCKS.md) (`cible|canal|agent|expire_utc`, TTL 2 h), puis envoyer en espaçant les envois si le canal impose une limite.
8. **Registre** — inscrire l'envoi au registre (canal, cible, date et heure UTC, résultat) et libérer le verrou.
9. **Relance** — relancer si aucune suite après le délai prévu, en reprenant à l'étape 1 (cible toujours vivante ?).

## Notes du 2026-12-22

- **Gemini** — alertes, score, verrous et empreintes : surveiller les alertes, noter le score de la cible, poser les verrous dans [LOCKS.md](LOCKS.md) et relever les empreintes (identifiants techniques) avant l'envoi.
- **Glitch** — jour 1 : **5/5**.
- **Proton** — `tigerbills` et `superbillslab` : signalement antifraude via Proton.
- **Verrous et limites** — nouveaux fichiers [LOCKS.md](LOCKS.md) (verrous `cible|canal|agent|expire_utc`, TTL 2 h) et [CANAUX-LIMITES.md](CANAUX-LIMITES.md) (ScamAdviser dos à dos OK, espacer si limite ; réputation Trustpilot, Netcraft, VirusTotal, URLVoid ; Interac `etransfer_support` seulement avec courriel de paiement vérifié et captures).
