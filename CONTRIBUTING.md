# Contribuer aux dépôts StackrGroup

Ces règles valent pour tout dépôt de l'organisation, pour toute personne qui contribue, interne ou
externe, et pour les agents IA. Le guide d'un dépôt n'y ajoute que ce qui lui est propre, et
l'emporte en cas d'écart.

## Avant de commencer

- Un ticket, Jira ou à défaut issue GitHub « Spec », n'entre en développement que s'il est
  **prêt**. Son PRD est la seule spec du changement et n'est plus maintenu après la livraison. Le
  formulaire d'issue « Spec » reprend la liste ci-dessous champ par champ : toute modification de
  l'une s'applique à l'autre.
  - Le contexte et le comportement attendu.
  - Les critères d'acceptation au format EARS, un par ligne, numérotés (CA1, CA2…), chacun un
    scénario de test avec sa donnée et son résultat observable :
    `Quand <événement>, l'application <réponse>`, `Tant que <état>, …`, `Si <condition>, alors …`,
    `Là où <option>, …` ou `L'application doit …`, dont au moins un `Si …, alors …` d'erreur ou de
    refus.
  - Le niveau de test de chaque critère : unitaire, intégration ou E2E. Si le ticket touche un
    parcours critique, son scénario E2E en Gherkin, revu par la QA.
  - Le hors-scope, y compris ce qui doit rester identique.
  - Le comportement existant que le ticket change, lu dans le code et ses tests ; un comportement
    que le produit n'a pas encore et qu'une application remplacée avait prend celle-ci pour
    référence. La maquette si le ticket touche un écran.
  - Des dépendances levées (ADR « Accepté » si une décision d'architecture est en jeu), trois
    jours-homme au plus, ni secret ni donnée client. Un ticket complet qui n'attend que d'autres
    tickets prêts est « prêt après #N » : il entre en cadrage et en développement une fois chacun
    fermé par une PR fusionnée.
  - Les choix que le PRD tranche, et aucune question ouverte.
  - Un PRD de 50 lignes au plus (cible 30 à 50) : lignes non vides, hors titres du formulaire,
    liste « Prête » et réponses « Sans objet », « Aucun. » ou « Aucune. » seules, une ligne
    comptant pour une par tranche de 100 caractères entamée ; au-delà, le ticket est à découper.
  - Les cases « Prête » cochées par une personne, jamais par un agent.
- Dans un dépôt équipé de la fabrique IA, l'étiquette `claude`, posée par une personne qui a le
  droit d'écriture, confie l'issue à la fabrique : Claude ouvre une pull request en brouillon, ou
  répond par des questions si l'issue n'est pas prête. Claude ne fusionne jamais. Poser l'étiquette,
  c'est répondre du contenu de l'issue telle qu'elle est, même écrite par quelqu'un d'autre : la
  relire avant. Qui la pose devient propriétaire de la pull request, comme s'il en était l'auteur.
- Un point que le ticket ne tranche pas se tranche seul si le choix est **réversible** : l'annuler
  ne perd aucune donnée, ne demande de prévenir personne, et rien n'en est déjà sorti (document
  émis, chiffre communiqué, accès ouvert). Le choix va dans la description de la PR ; s'il change une
  règle métier, sa page de requirements est corrigée, et le travail repart d'elle. Sinon, la question
  va au PM ou au PO.
- Installation locale : voir le README du dépôt.

## Branches et commits

- `main` est protégée : aucun push direct.
- Une branche courte par ticket, préfixée par la clé Jira : `GDM2-123-bouton-primaire`. Un travail
  sans ticket Jira (outillage, CI, documentation, issue « Spec ») prend le type de commit en
  préfixe : `ci/release`.
- Commits au format [Conventional Commits](https://www.conventionalcommits.org/fr/) (`feat:`, `fix:`,
  `chore:`…). Le versioning en dépend.

## Pull requests

- Une préoccupation par PR, liée à son ticket Jira (clé dans le nom de la branche et dans la
  description). Un travail sans ticket Jira l'indique dans la description : « sans ticket », ou
  « sans ticket (issue #N) » pour une issue « Spec ».
- Titre au format Conventional Commits : il devient le message du commit de squash.
- Avant d'ouvrir la PR, jouer les vérifications indiquées dans le README du dépôt : la CI rejoue les
  mêmes.
- Avant le merge : CI au vert, revue IA (CodeRabbit) traitée (chaque remarque corrigée ou justifiée,
  et son fil résolu), relecture humaine selon le risque de la PR.
- Merge en squash uniquement.
- Un comportement qui change en profondeur met à jour, dans la même PR, le contexte du module et
  l'ADR s'il y a lieu.

## Relecture selon le risque

GitHub n'impose aucune approbation : le propriétaire de la PR (son auteur, ou qui a lancé la
fabrique) en répond, la fusionne, et demande un relecteur quand le risque l'exige. La section
« Impacts » du modèle de PR donne le risque ; en cas de doute, le niveau supérieur s'applique.

| Risque | PR                                                                                                               | Relecture                                                                                                                                                   |
| ------ | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Faible | Aucun comportement ne change : documentation, outillage de développement, refactorisation couverte par les tests | CodeRabbit traité, puis le propriétaire fusionne. Renovate fusionne seul les mises à jour que son preset autorise.                                          |
| Normal | Un comportement change, aucune case d'impact cochée                                                              | CodeRabbit traité, puis le propriétaire fusionne ; il demande un relecteur s'il a un doute.                                                                 |
| Élevé  | Au moins une case d'impact cochée                                                                                | Le propriétaire demande un relecteur qui connaît la partie touchée et vérifie chaque ligne d'impact (migration, isolation des tenants, ADR) avant le merge. |

## Rédiger la PR

Le [modèle de PR](pull_request_template.md) sert à deux moments : la revue, par le développeur qui
relit le code, puis la recette, par le PO qui accepte le ticket et la QA qui l'explore. Une section
sans objet le dit (« aucune », « sans objet ») au lieu d'être supprimée.

- **Vérifications faites** : une ligne par critère d'acceptation du ticket, avec le test automatisé
  qui le joue (toujours exigé). Si la story touche un parcours critique, la ligne « Scénario E2E »
  donne son test E2E et la référence de son scénario Squash TM. La vérification manuelle dit ce qui
  a été joué, où et avec quelles données.
  Captures avant et après dès qu'un écran change, sans donnée client.
- **Recette** : de quoi rejouer le comportement en recette sans lire le code : prérequis, données,
  étapes.
- **Impacts** : chaque case cochée porte une ligne d'explication. Dans un produit multi-tenant, toute
  PR qui lit ou écrit des données de tenant prouve par un test qu'un tenant ne voit pas les données
  d'un autre, et toute migration de base s'applique à tous les tenants. Une rupture de compatibilité
  se déclare aussi dans le commit (`!` et `BREAKING CHANGE:`), ce qui fixe la version majeure.
- **Non-régression** : l'auteur, qui connaît le code touché, liste les parcours existants qu'il a pu
  affecter indirectement (composant, service, table ou workflow partagés) et les tests E2E ou
  scénarios Squash TM qui les couvrent. « Aucune » n'est valable que si la PR ne touche rien de
  partagé.

Un ticket est **terminé** une fois mergé, la CI verte et ses critères d'acceptation couverts par des
tests automatisés. La recette suit sans bloquer : le PO accepte le ticket, la QA l'explore, et un
défaut trouvé devient un bug rattaché au ticket.

## Versions et publication

- Semver calculé à partir des commits : `fix` → patch, `feat` → mineure, rupture → majeure.
- Release Please tient la PR de release et le changelog ; sa fusion crée le tag, qui déclenche la
  publication. Aucun tag à la main ; une publication échouée se relance sur le tag existant.

## Dépendances et sécurité

- Versions exactes, sans `^` ni `~` ; lockfiles versionnés, installation en `npm ci` et
  `dotnet restore --locked-mode`. Versions NuGet centralisées dans `Directory.Packages.props`.
- Actions GitHub épinglées par SHA, images Docker par digest.
- Renovate propose les mises à jour, avec le preset commun de
  [shared-workflows](https://github.com/StackrGroup/shared-workflows).
- Jamais de secret ni de donnée client dans le code, les tests, les fixtures, les tickets ou
  Confluence. Chaque dépôt cherche les secrets au pre-commit (secretlint) et en CI (gitleaks) ; aucun
  outil ne repère les données client, c'est à l'auteur et au relecteur d'y veiller.
