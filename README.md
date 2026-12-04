# valide-facture-action

Action GitHub qui valide vos factures électroniques (PDF Factur-X, XML CII ou UBL) à chaque workflow, avec
[valide-facture.fr](https://valide-facture.fr). Le résultat de chaque facture s'affiche dans le résumé du job.

## Utilisation

Créez `.github/workflows/valide-facture.yml` :

```yaml
name: valide-facture

on:
    push:
        branches: [main]
    pull_request:

permissions:
    contents: read

jobs:
    valide-facture:
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
            # Les factures de tests/factures sont produites par votre code, ou versionnées.
            - uses: logalysm/valide-facture-action@v1
              with:
                  paths: tests/factures
              env:
                  VALIDE_FACTURE_API_KEY: ${{ secrets.VALIDE_FACTURE_API_KEY }}
```

Puis déclarez votre clé API en secret du dépôt (*Settings > Secrets and variables > Actions*), nommé
`VALIDE_FACTURE_API_KEY`. La clé se crée sur [valide-facture.fr/api-access](https://valide-facture.fr/api-access).
Seule l'étape de l'action la reçoit.

Sur une pull request ouverte depuis un fork, GitHub ne transmet pas les secrets : l'action sort en `3`, clé absente.
N'utilisez pas `pull_request_target` pour le contourner : il donnerait le secret au code du fork.

L'action installe PHP dans le job, puis la commande `valide-facture`, et lance `valide-facture check` sur vos
factures. PHP est requis dans le job, pas dans votre projet. Donnez-lui un job à lui : la version de PHP qu'elle
installe resterait celle des étapes suivantes du job.

`@v1` prend la dernière version 1 de l'action. Pour figer une version, écrivez l'empreinte de son commit, comme pour
`actions/checkout` ci-dessus : une étiquette peut être déplacée, une empreinte non.

## Entrées

| Entrée | Défaut | Rôle |
|---|---|---|
| `paths` | `tests/factures` | Dossiers ou fichiers de factures à valider, séparés par des espaces. Un dossier est parcouru récursivement, et seuls ses fichiers `.pdf` et `.xml` sont envoyés. Un chemin contenant une espace n'est pas pris en charge. |
| `baseline` | vide | Fichier de référence pour la détection de régression. Vide : pas de détection. |
| `junit` | `rapport-junit.xml` | Chemin du rapport JUnit, affiché dans le résumé du job. Vide : pas de rapport. |
| `client-version` | `1.1.0` | Version exacte du client `logalysm/valide-facture` installée par l'action. |
| `php-version` | `8.5` | Version de PHP installée dans le job : 8.3 ou plus récente. |

La clé n'est pas une entrée : une entrée s'affiche dans les journaux du workflow. L'action la lit dans
`VALIDE_FACTURE_API_KEY`.

## Sortie

| Sortie | Valeur |
|---|---|
| `exit-code` | Code de sortie de `valide-facture check`. Vide si la commande n'a pas pu être installée. |

L'étape échoue dès que le code n'est pas `0`. Pour lire le code dans une étape suivante, donnez un `id` à l'étape de
l'action et ajoutez `continue-on-error: true` :

```yaml
            - id: factures
              uses: logalysm/valide-facture-action@v1
              continue-on-error: true
              env:
                  VALIDE_FACTURE_API_KEY: ${{ secrets.VALIDE_FACTURE_API_KEY }}
            - if: steps.factures.outputs.exit-code == '3'
              run: echo "Le test n'a pas pu se faire."
```

## Détection de régression

Produisez le fichier de référence une première fois avec la commande, sur votre poste, puis versionnez-le :

```sh
composer global require logalysm/valide-facture:1.1.0
export PATH="$(composer global config bin-dir --absolute):$PATH"
valide-facture baseline update tests/factures
git add valide-facture.baseline.json
```

Puis passez-le à l'action :

```yaml
            - uses: logalysm/valide-facture-action@v1
              with:
                  paths: tests/factures
                  baseline: valide-facture.baseline.json
              env:
                  VALIDE_FACTURE_API_KEY: ${{ secrets.VALIDE_FACTURE_API_KEY }}
```

L'étape n'échoue plus que sur ce qui a changé en pire depuis la référence (une facture conforme devenue non conforme,
un code d'erreur nouveau, une facture manquante) : elle sort alors en `2`. Le détail des comparaisons est dans le README
du client.

## Codes de sortie de `valide-facture check`

| Code | Signification |
|---|---|
| `0` | toutes les factures sont conformes |
| `1` | au moins une facture est en échec : c'est la facture qu'il faut corriger |
| `2` | avec `baseline` : régression par rapport au fichier de référence |
| `3` | le test n'a pas pu se faire (clé absente ou refusée, quota atteint, service indisponible) : il ne dit rien de vos factures |

Si l'installation de PHP ou de la commande échoue, l'étape échoue avant le test, et `exit-code` reste vide. Le détail
des codes est dans le README du client,
[logalysm/valide-facture](https://packagist.org/packages/logalysm/valide-facture).

Un code `0` dit que vos factures passent les contrôles du service : format du fichier, règles de la norme EN 16931 et
contrôles de la réforme française. C'est une aide au diagnostic, qui ne se substitue pas à la décision de votre
Plateforme Agréée.

## Le rapport dans le résumé du job

GitHub n'affiche pas de rapport JUnit de lui-même. Quand `junit` n'est pas vide, l'action lit le rapport avec
`mikepenz/action-junit-report` et l'écrit dans le résumé du job, même quand la commande a échoué. C'est une action
tierce, sous licence Apache-2.0. Elle tourne avec `annotate_only: true` : elle ne crée pas de *check run*, et le droit
`contents: read` lui suffit. Pour vous en passer, donnez `junit: ''`.

## Ce que coûte une exécution

**Chaque fichier validé consomme une unité de quota, à chaque exécution du workflow.** Dix factures d'essai et vingt
exécutions dans le mois consomment deux cents unités. Les quotas de chaque offre sont sur
[valide-facture.fr/tarifs](https://valide-facture.fr/tarifs).

## Ce que vous faites tourner dans votre workflow

Une version de l'action installe toujours la même version du client, et épingle par empreinte les actions qu'elle
appelle (`shivammathur/setup-php`, `mikepenz/action-junit-report`). Les dépendances du client, elles, sont résolues à
chaque exécution : une version publiée entre deux exécutions entre dans votre job sans que vous l'ayez relue.

## Aller plus loin

Le [guide d'intégration continue](https://valide-facture.fr/developpeur/integration-continue-gitlab-github) donne le
même contrôle sans action, pour GitHub Actions et GitLab CI.

Les factures de `exemples/` servent aux tests de ce dépôt ; leur origine est dans `exemples/NOTICE`.

## Licence

MIT, voir `LICENSE.md`.
