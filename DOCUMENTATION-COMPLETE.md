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

## Inventaire des captures — banque de preuves, maximum sans plafond

Décision du 2026-12-25 : huit preuves par cible, c'est trop peu. Il n'y a
**aucun plafond** : la banque vise le **maximum de preuves différentes de
qualité** par cible, tous les angles possibles une fois chacun (accueil,
produit CAD par coupure, prix/stock, usage réel ATM/magasins/casinos,
sécurité UV/indétectable, paiement, livraison discrète, contact publié,
FAQ/conditions, avis, autres produits, renvois inter-sites, contradictions,
sitemap/robots, RDAP/DNS/en-têtes/redirections, première archive,
contre-signaux divulgués). Huit angles distincts est un plancher de
départ, jamais une limite.

Les captures au dossier sont inventoriées par cible dans un index unique :
une ligne par preuve (ID, URL exacte, angle/allégation, date, agent,
hash SHA-256, qualité, utilisée par agent+canal+date, état
récoltée/manquante/en cours), original non surligné + version surlignée.
L'angle est réservé dans l'index avant capture et le dédoublonnage se fait
par hash, pour savoir ce qui existe déjà avant de capturer.

Reprendre toujours les mêmes captures est une perte de temps : une capture
suffisante et de bonne qualité est réutilisée telle quelle. Une nouvelle
capture n'est produite que pour un angle ou une page manquant, une page
changée, ou en meilleure version d'une capture insuffisante — qualité
vérifiée visuellement (nette, lisible, URL et date visibles si possible,
passages incriminants surlignés) plutôt que refaire la même capture de
nombreuses fois.

Pièce fraîche par destinataire : chaque collaborateur pioche dans la
banque une pièce non utilisée pour ce destinataire, dans un ordre
différent, et envoie avec son propre courriel et un texte reformulé. La
même pièce peut servir vers un autre destinataire, jamais telle quelle au
même ; une relance ajoute une capture fraîche ou un angle nouveau, et une
pièce de plus de 7 jours est rafraîchie avant un nouvel envoi. On arrête
de collecter quand une nouvelle capture n'ajoute aucune allégation, aucun
angle et aucune page — pas à un nombre fixe.

Collecter le maximum, envoyer seulement les meilleures : la banque
accumule toutes les preuves différentes de qualité, mais chaque envoi ne
joint que la sélection la plus forte et la plus lisible pour ce
destinataire et ce canal, pas l'ensemble du paquet. Les autres pièces
restent en banque pour les relances, les escalades et les autres
destinataires, où elles servent de pièce fraîche.

### Captures complètes pleine page — inventaire d'archive

En plus des captures ciblées, chaque site cible vivant fait l'objet de
captures complètes pleine page : l'accueil et chaque page distincte utile
(produits, boutique, paiement, livraison, FAQ/conditions, contact, avis,
autres produits, renvois) sont capturés en entier, du haut jusqu'au bas
de la page, en image nette et/ou PDF paginé lisible, avec URL exacte et
date de capture consignées et original propre conservé. Ces captures
complètes alimentent un inventaire d'archive consultable, pour pouvoir
revoir le site tel qu'il était une fois fermé, comparer un éventuel
retour vivant ou clone, et appuyer relances et escalades sans dépendre
du site en ligne.

Chaque capture complète est une ligne du même index unique, de type
« capture-complete-archive » : ID, cible, URL exacte, page, date, agent,
hash SHA-256, qualité vérifiée visuellement, état
récoltée/manquante/en cours, rangée dans le dossier de la cible, sous
« archive/ ». Une série complète datée est conservée par version du
site ; une nouvelle série n'est produite que si une page a changé ou été
ajoutée, si le site revient vivant après fermeture, ou en meilleure
qualité d'une capture illisible — la page est réservée dans l'index
avant capture et le dédoublonnage se fait par hash, sans refaire les
mêmes captures. La capture complète est d'abord une pièce d'archive :
à l'envoi, seules les meilleures pièces lisibles pour le destinataire
sont jointes, la complète seulement si elle est lisible et utile à ce
destinataire. Les sites hors périmètre listés au README sont exclus de
cette collecte comme du reste de la banque.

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
