# Verrous de signalement (LOCKS)

> Objectif : éviter que deux agents signalent la même cible sur le même canal en même temps (doublons, limites de taux, messages contradictoires).
>
> Dernière mise à jour : 2026-12-22

## Règles

1. **Avant tout envoi**, vérifier ce fichier : s'il existe un verrou actif pour le couple `cible|canal`, ne pas envoyer ; choisir une autre cible ou un autre canal, ou attendre l'expiration.
2. **Poser le verrou avant de préparer l'envoi** : ajouter une ligne au tableau ci-dessous et la committer sur `main` avant de soumettre le signalement.
3. **Durée de vie (TTL) : 2 heures.** `expire_utc` = heure de pose du verrou + 2 h, en UTC, au format `AAAA-MM-JJTHH:MMZ` (ex. `2026-12-22T13:30Z`).
4. **Renouvellement** : si le travail dépasse le TTL, prolonger `expire_utc` de 2 h et committer avant l'expiration.
5. **Libération** : après l'envoi et l'inscription au registre, retirer la ligne (ou passer le statut à `libéré`) et committer. Ne jamais laisser un verrou orphelin.
6. **Verrou expiré** : un verrou dont `expire_utc` est dépassé est considéré comme libre ; le nouvel agent le remplace par le sien et le signale dans sa note.
7. **Un verrou = un couple `cible|canal`.** La même cible peut être verrouillée en parallèle sur des canaux différents par des agents différents.
8. Ne pas modifier ni supprimer le verrou actif d'un autre agent.

## Format

`cible|canal|agent|expire_utc` — une ligne du tableau par verrou.

- `cible` : domaine ou compte visé (ex. `exemple-frauduleux.ca`).
- `canal` : canal de signalement (ex. `ScamAdviser`, `Trustpilot`, `Netcraft`, `VirusTotal`, `URLVoid`, `Interac`, `Proton`, `Glitch`, `Gemini`).
- `agent` : identifiant de l'agent qui détient le verrou.
- `expire_utc` : expiration du verrou, TTL 2 h, en UTC.

## Verrous actifs

| cible | canal | agent | expire_utc | statut | note |
|---|---|---|---|---|---|
| _(aucun verrou actif)_ | | | | | |

## Historique

- 2026-12-22 : création du fichier ; TTL fixé à 2 h.
