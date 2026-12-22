# Canaux de signalement et limites (CANAUX-LIMITES)

> Règles d'envoi par canal : cadence, limites connues et conditions préalables.
> Avant tout envoi, poser un verrou dans [LOCKS.md](LOCKS.md) (`cible|canal|agent|expire_utc`, TTL 2 h).
>
> Dernière mise à jour : 2026-12-22

## Règle générale

- **Espacer les envois** dès qu'un canal affiche une limite (message de limite, CAPTCHA répété, refus temporaire) : arrêter, noter l'heure et le message dans le registre, puis reprendre plus tard plutôt que forcer.
- Ne jamais contourner une limite par des comptes ou des identités multiples.
- Un seul agent par couple `cible|canal` à la fois (voir [LOCKS.md](LOCKS.md)).

## ScamAdviser

- **Envois dos à dos (« back à back ») acceptés** : plusieurs signalements à la suite sont OK sur ce canal.
- **Espacer si une limite apparaît** : si ScamAdviser affiche une limite ou un blocage, espacer les envois suivants et noter la limite rencontrée (heure UTC, message) dans le registre.

## Canaux de réputation

Signaler la cible sur les services de réputation suivants, avec les preuves recueillies (captures, URL exactes, dates) :

| Canal | Rôle |
|---|---|
| **Trustpilot** | Avis / réputation de l'entreprise ou du domaine |
| **Netcraft** | Signalement d'hameçonnage / site frauduleux |
| **VirusTotal** | Réputation du domaine et des URL (détections des moteurs) |
| **URLVoid** | Réputation du domaine (listes noires, score de confiance) |

- Vérifier le score et l'état actuel avant d'envoyer, pour ne pas dupliquer un signalement déjà pris en compte.
- Espacer les envois si l'un de ces services impose une limite de taux.

## Interac — `etransfer_support`

- **Condition stricte** : n'écrire à `etransfer_support` (Interac) **que si le courriel de paiement de la cible est vérifié** (adresse confirmée par les preuves, pas une supposition).
- **Joindre les captures** : inclure les captures d'écran prouvant l'adresse de paiement et le contexte frauduleux (annonce, conversation, demande de virement).
- Sans courriel de paiement vérifié **et** captures, ne pas envoyer : compléter d'abord les preuves.

## À noter au registre après chaque envoi

- Canal, cible, date et heure (UTC), résultat (accepté, limite atteinte, refusé), et toute limite rencontrée pour ajuster la cadence.
