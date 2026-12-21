# ⛔ NOS SITES — NE JAMAIS SIGNALER

**Règle numéro 1 de Report Pro, à lire avant toute autre chose.**

Nos sites, blogs, pages publicitaires et comptes ne se signalent jamais, ne se
dénoncent jamais et ne vont jamais sur une liste noire. Signaler un de nos
propres sites serait complètement stupide et détruirait le travail du projet.

**Liste codée (décidé le 2026-12-21).** Ce répertoire est public : la liste de
nos adresses est donc codée pour ne pas relier publiquement nos sites entre
eux. Chaque entrée est le début (16 caractères) de l'empreinte SHA-256 de
l'adresse normalisée : minuscules, sans `https://`, sans `www.` sauf entrée
séparée, sans barre oblique finale. Exemple de vérification :
`printf %s "exemple.ca" | sha256sum` puis comparer les 16 premiers caractères.

## Le test obligatoire avant chaque signalement

1. Calculer l'empreinte de l'adresse ou du compte visé et la chercher dans la
   liste codée ci-dessous. Présente → **STOP, ne pas signaler.**
2. La page nous recommande-t-elle, ou promeut-elle / lie-t-elle vers un de nos
   sites (vérifier les destinations par leurs empreintes) ? → **STOP.**
3. La page renvoie-t-elle vers notre Discord, notre Telegram ou notre
   WhatsApp (empreintes dans « Nos comptes et contacts ») ? → **STOP.** C'est
   le moyen le plus simple de reconnaître nos pages : celles qui nous
   recommandent et celles qui renvoient vers nos contacts sont à nous ou
   travaillent pour nous.
4. La page porte-t-elle un filigrane au nom d'un de nos sites ? → **STOP.**
5. Le nom ressemble-t-il à un des nôtres sans être exactement un des nôtres ?
   Vérifier lettre par lettre, surtout un S final qui change tout : un nom
   presque identique peut être le site frauduleux fermé à dénoncer, ou notre
   boutique à recommander. Au moindre doute sur une lettre : STOP et demander.
6. Propriétaire inconnu ou douteux ? → **STOP et demander à l'utilisateur.**
   Ne jamais deviner.


## Nos boutiques et sites fiables (codé)

- `57f4651d05002795`
- `1ab0f44d37e457e0`
- `4010863129ff49dc`
- `370cf8a1034dd2db`
- `1176e7b01083b653`
- `f3e86cf2e405375d`

## Nos sites d'avertissement et page maîtresse (codé)

- `e58815af6b77e43f`
- `9411fd18f1572a88`
- `a643bb1ea46362a3`
- `76e5d55e37a0b28a`
- `c43edfed45f5bc33`
- `08d83fbb70a92b1c`
- `33db54c38e825fcf`

## Nos blogs (codé)

- `26079bd4b16b0c6b`
- `a106ac6c645ce494`
- `daefe7ad2921a8c8`
- `35f6329b2b95ca5a`
- `44c62f2f49d13adf`
- `f1f9d8476cdf7e88`
- `e54e3874fe6fa26b`
- `35fcaa4e5370bf98`
- `aece2c48f073a411`
- `6ef335f588a0028f`

## Nos pages publicitaires (codé)

- `5dfcc54882f635d8`
- `96892e3ed174934e`
- `b3ec4d48b3992c34`
- `33f4c6cc132ca423`
- `2157e9d2b9692aeb`
- `5698ac6dd559059b`
- `6544c37340740de4`
- `61c291f2c19f8a4a`
- `f723d1c7d4bec02d`
- `52d245b9a6ae6212`
- `ff9cf4bb8825ec4b`

## Nos comptes et contacts (codé)

- `c6133f866cfc532c`
- `7e0f959bd9d25285`
- `ef758437ebd58e66`

## Notre GitHub (codé)

- `ff3091353dc8faf0`

## Cas particuliers à laisser tranquilles (codé)

- `e838eed827cfad55`

## Ajouter une nouvelle adresse

Quand nous créons un nouveau site, blog, page publicitaire ou compte : ajouter
son empreinte ici le jour même, avant toute ronde de signalements. La liste en
clair est gardée hors de ce répertoire public par l'agent qui gère le projet.

Quand un nouveau compétiteur est trouvé : passer le test ci-dessus, l'ajouter
dans [CIBLES-A-SIGNALER.md](CIBLES-A-SIGNALER.md) avec lien cliquable, montrer
la page à l'utilisateur et obtenir son approbation avant tout signalement.

