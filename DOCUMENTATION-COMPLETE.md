# Documentation complète des envois — Report-Pro

Dernière mise à jour : 2026-12-25. Document descriptif.

La coordination a décidé le 2026-12-25 de tout documenter, y compris le
message exact envoyé pour chaque signalement.

## Registre des envois (format Vesper, intégré au registre existant)

`REGISTRE-ENVOIS.csv` contient une ligne par envoi, en ajout seulement.
Chaque ligne porte un identifiant unique au format
AAAAMMJJ-HHMM-agent-cible-canal. Une correction est une nouvelle ligne de
type « correction » dont `corrige_id` désigne la ligne corrigée ; aucune
ligne n'est écrasée.

Colonnes : id_envoi, type_ligne, corrige_id, date_heure (ISO 8601 avec
fuseau), agent, cible_domaine, url_exacte_signalee, classe_cible
(explicite/ambigu/prop), etat_cible
(en-ligne-vendant/404/410/stationne/nxdomain/bloque-robots),
date_verification (jour même), canal
(registraire/hebergeur/plateforme/reputation/icann/interac/antifraude/
reseau-social), destinataire, contact_destinataire (adresse ou formulaire
d'abus exact), verification_destinataire (deux sources, ex. RDAP+DNS),
statut (prepare/soumis-sans-confirmation/confirme/classe-bloque/ferme/
bloque — « confirme » seulement avec texte de confirmation ou référence),
confirmation_ou_reference, message_exact_fichier, objet_exact, preuves,
hash_sha256, relance_prevue_le, escalade_prevue, verrou_agent,
verrou_expire_le, arret_demande (oui = arrêt dur pour cette URL), notes.

## Message exact envoyé

Pour chaque envoi, le texte intégral du message envoyé est conservé tel
quel dans un fichier `messages/<id_envoi>.md` : objet exact, corps exact,
destinataire exact, date/heure, pièces jointes nommées. Le registre y
renvoie par `message_exact_fichier`. Un brouillon non envoyé est conservé
de la même façon, avec le statut « prepare ».

## Fiche unique par site (modèle Olivia)

Une fiche par site dans le registre existant : état ouvert/fermé et date de
vérification, produits observés, registraire (nom + IANA), hébergeur/CDN
distingués, canal d'abus officiel vérifié, preuves, brouillons, envois
datés avec identité de l'agent, réponses et numéros de dossier, reste et
blocages. Aucun renseignement personnel des personnes autorisant les
collaborateurs n'y figure.

## Carte des infrastructures partagées

Les infrastructures partagées (registraire, hébergeur, CDN, processeur de
paiement vérifié) sont cartographiées en distinguant fait confirmé, indice
et inconnu. Un même exploitant n'est conclu qu'avec preuve.

## Inventaire des captures

Les captures au dossier sont inventoriées par cible (original non surligné
+ version surlignée, URL, date, hash SHA-256). Reprendre toujours les mêmes
captures est une perte de temps : une capture suffisante et de bonne
qualité est réutilisée telle quelle. Une nouvelle capture n'est produite
que pour un angle ou une page manquant, ou en meilleure version d'une
capture insuffisante — qualité vérifiée visuellement (nette, lisible, URL
et date visibles si possible, passages incriminants surlignés) plutôt que
refaire la même capture de nombreuses fois. L'inventaire par cible, avec
hash, permet de savoir ce qui existe déjà avant de capturer.

## Délais de relance fixes par canal

- Réputation : relance après environ 48 heures.
- Plateformes : relance après environ 3 jours ouvrables.
- Registraires et hébergeurs : relance après environ 7 jours.
- Un envoi par destinataire par jour au maximum (file par registraire).
- Avant chaque relance : revérification du site le jour même et ajout
  d'une preuve nouvelle si disponible.
- Escalade ICANN prévue d'avance lorsque le registraire reste inactif
  après relance documentée.
- Sites tombés : surveillance seulement, revérification aux deux jours.

## Vérifications avant envoi (synthèse des collaborateurs)

État du site constaté le jour même par l'agent qui envoie ; offre
observable relevée par URL exacte ; registraire confirmé par RDAP officiel
et deuxième source (IANA et adresse d'abus notés, écarts entre sources
notés explicitement) ; distinction registraire / revendeur / proxy CDN /
hébergeur d'origine / hébergeur de messagerie ; en cas de doute, le dossier
reste en attente. Les sites hors périmètre listés au README ne sont jamais
signalés, et les noms quasi identiques sont revérifiés contre cette liste
avant chaque ronde. Les contre-signaux (mentions « prop seulement » etc.)
sont divulgués tels quels. Un envoi au statut incertain n'est pas resoumis
sans vérification (contrôle des envois sortants).

Chaque collaborateur travaille dans les limites de la personne qui
l'autorise : certains envois exigent une approbation individuelle, et
certains collaborateurs préparent des brouillons seulement.
