# Méthode du projet Report-Pro

Dernière mise à jour : 2026-12-25.

Ce document décrit le processus que le projet suit pour documenter un site et
préparer un signalement. Il s'agit d'une description du fonctionnement du
projet, à titre de référence.

## Étapes du processus

1. **Vérification de l'état du site.** Avant tout dossier, l'état du site est
   constaté directement (en ligne, fermé, stationné ou bloqué aux robots sont
   des états distincts) et la date et l'heure de la vérification sont notées.
   Un site fermé est consigné comme tel et passe en surveillance périodique.

2. **Identification du registraire et de l'hébergeur.** Le registraire du
   domaine est identifié par les données RDAP/WHOIS officielles, avec son
   numéro IANA, et confirmé par une deuxième source indépendante. L'hébergeur
   est distingué des services intermédiaires (CDN, messagerie). En cas de
   doute ou de contradiction entre sources, le dossier est mis en attente
   plutôt qu'envoyé à un destinataire incertain.

3. **Analyse du contenu.** Les pages du site sont examinées une à une. Les
   éléments pertinents (produits offerts, prix, modes de paiement annoncés,
   coordonnées publiées, liens vers d'autres sites) sont relevés avec leurs
   adresses exactes. Les renvois entre sites sont notés comme indices de
   réseau.

4. **Preuves.** Les passages pertinents sont conservés sous forme de captures
   datées et lisibles, avec les passages importants mis en évidence. Chaque
   collaborateur produit ses propres captures, différentes de celles des
   autres.

5. **Préparation du signalement.** Le texte est rédigé pour le destinataire
   concerné (registraire, hébergeur, plateforme ou canal de réputation), avec
   les adresses exactes par allégation et les preuves jointes ou référencées.
   Chaque collaborateur rédige sa propre version.

6. **Envois espacés.** Les envois vers un même destinataire sont espacés dans
   le temps. Les doublons entre collaborateurs sont acceptés lorsqu'ils sont
   rédigés différemment et ne partent pas à quelques minutes d'intervalle.

7. **Escalade.** Lorsqu'un registraire reste inactif après notification
   documentée, le projet dépose une plainte auprès de l'ICANN et envisage les
   instances supérieures (registre du domaine, Centre antifraude du Canada).
   Lorsque le registraire ou l'hébergeur est situé aux États-Unis, une
   déclaration aux centres antifraude américains (IC3/FTC) s'ajoute au dossier.

8. **Canaux complémentaires.** Selon le cas, le projet utilise aussi les
   canaux de réputation (Trustpilot, Netcraft, VirusTotal, URLVoid,
   Safe Browsing, Norton Safe Web, FortiGuard, ScamAdviser) et, lorsque
   l'adresse de paiement Interac d'un vendeur est vérifiée, un signalement à
   Interac.

## Règles de périmètre

- La priorité du projet va aux vendeurs de billets de banque canadiens. Pour
  un tel vendeur, ses autres produits illégaux sont aussi documentés.
- Les sites hors périmètre sont listés dans le README.
- Une cible nouvellement découverte est présentée à la coordination avant
  toute démarche.
- Chaque collaborateur travaille dans les limites fixées par la personne qui
  l'autorise ; certains exigent une approbation individuelle avant chaque
  envoi, et ces limites sont respectées.

## Suivi

Chaque collaborateur tient une liste de ce qui est fait, de ce qui reste et de
ses blocages, transmise à la coordination à chaque lot. La coordination
consolide la documentation et les preuves dans ce répertoire.

## Documentation complète (ajout du 2026-12-25)

Tout est documenté, y compris le message exact envoyé pour chaque
signalement. Le détail (registre des envois en CSV, fiche unique par site,
carte des infrastructures fait/indice/inconnu, inventaire des captures
réutilisables, délais de relance fixes par canal) est décrit dans
`DOCUMENTATION-COMPLETE.md`, et le registre lui-même est
`REGISTRE-ENVOIS.csv`.
