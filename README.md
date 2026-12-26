# Lab 6 — Automatisation des tests dans un pipeline CI avec GitHub Actions

Réalisation complète du Lab 6 à partir des consignes originales : calculatrice Node.js (`add`, `subtract`, `multiply`), tests unitaires Jest, rapport JUnit (`jest-junit`), couverture de code (`--coverage`), échec volontaire et correction dans GitHub Actions.

## Résultats et captures

**Figure 01 — Tests Jest initiaux (succès local).** Validation de `add` et `subtract` avec `npm test`.

![Tests Jest initiaux](captures/01-jest-local-succes.png)

**Figure 02 — Test défaillant volontaire.** Appel à `multiply(2, 3)` avant son implémentation (`ReferenceError`).

![Test défaillant](captures/02-jest-local-echec.png)

**Figure 03 — Échec détecté par GitHub Actions.** Blocage du pipeline lors du push du test défaillant (run `51987125665`), avec conservation des artefacts grâce à `if: always()`.

![Échec CI](captures/03-ci-echec-test.png)

**Figure 04 — Implémentation de `multiply` et rapport de couverture local.** Exécution réussie de `npm run test:coverage` (100 % de couverture).

![Couverture locale](captures/04-couverture-locale.png)

**Figure 05 — Retour au vert sur GitHub Actions.** Pipeline vert avec génération des artefacts `test-report` et `coverage-report` (run `51987203991`).

![CI succès vert](captures/05-ci-succes-vert.png)

## Exécution

```bash
npm install
npm test
npm run test:coverage
```

## Runs GitHub Actions

- Échec volontaire : https://github.com/ouiamelmoutfi-lab/Lab-6-Automatisation-des-tests-dans-un-pipeline-CI-avec-GitHub-Actions/actions/runs/51987125665
- Succès après correction : https://github.com/ouiamelmoutfi-lab/Lab-6-Automatisation-des-tests-dans-un-pipeline-CI-avec-GitHub-Actions/actions/runs/51987203991

> **Remarques :**
> - Le workflow utilise `actions/checkout@v4`, `actions/setup-node@v4` et `actions/upload-artifact@v4` (les versions `@v3` étant retirées par GitHub Actions).
> - Pour déclencher réellement l'échec du test `multiply` avant son implémentation, le test appelle `expect(multiply(2, 3)).toBe(6)` (un `expect(() => multiply(2, 3)).toThrow()` aurait attrapé la `ReferenceError` et réussi).

## Captures GitHub réelles

**Figure 06 — Page principale du dépôt GitHub.** Dépôt `Lab-6-Automatisation-des-tests-dans-un-pipeline-CI-avec-GitHub-Actions` avec `.github/workflows/ci.yml`, `src/`, `tests/` et `jest.config.js`.

![Dépôt GitHub Lab 6](captures/06-github-repo.png)

**Figure 07 — Onglet GitHub Actions.** Historique des exécutions montrant l'échec volontaire (`#2`) et le retour au vert (`#3`).

![Onglet Actions Lab 6](captures/07-github-actions.png)

**Figure 08 — Run en échec volontaire (`51987125665`).** Test manquant `multiply` détecté par le pipeline CI.

![Run échec Lab 6](captures/08-github-run-fail.png)

**Figure 09 — Run réussi (`51987203991`) et artefacts.** Job `build` au vert avec les deux artefacts `coverage-report` et `test-report`.

![Run succès et artefacts Lab 6](captures/09-github-run-success.png)
