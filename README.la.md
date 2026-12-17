# ci-delta-test

*Lingua: [English](README.md) · Latina*

Repositorium abiciendum, ad integrationes CI GitHub ab initio usque ad finem probandas.

## Quomodo CI operatur

Ratio operis (workflow) in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) ad omnem impulsionem (push) in quemlibet ramum currit. Quinque opera inter se libera quinque probationes (checks) GitHub separatas creant:

| Probatio | Opus simulatum |
| --- | --- |
| Lint | 10 secunda |
| Typecheck | 20 secunda |
| Unit tests | 30 secunda |
| Integration tests | 40 secunda |
| Build | 50 secunda |

Sexta probatio, **CI Pass**, exspectat dum quinque ceterae finiantur, et tum demum succedit si omnes successerunt. Hanc unam probationem in regula ramorum requirere potes pro quinque singulis.

Opera simul currere et diversis temporibus finire possunt, ut mutationes status facile observentur. Initium cursoris (runner) et mora in agmine (queue) tempus addere possunt. Unicuique operi terminus duorum minutorum est.

Hae probationes fictae sunt: nuntia tantum scribunt et exspectant, deinde succedunt. Codicem non inspiciunt. Nulla applicatio, nullae dependentiae, nulla secreta requiruntur.

Cursus in tabula **Actions** repositorii specta. GitHub Actions cursus probationum (check runs) refert, non status commissorum veteres. Ratio operis solo eventu `push` utitur, itaque petitio tractionis (pull request) aperta cursum duplicem non incipit.

## Ramum crea, impelle, CI exspecta, coniunge

Ab ultimo `main` incipe, ut ramus tuus rationem operis contineat:

```sh
git fetch origin
git switch main
git pull --ff-only origin main
git switch -c feature/ci-example
git commit --allow-empty -m "Fluxum CI exerce"
git push -u origin feature/ci-example
```

Commissum vacuum ad probandum sufficit. Mutationes verorum fasciculorum quoque committere potes. Petitionem tractionis a ramo tuo in `main` aperi, probationes specta, deinde petitionem coniunge postquam successerint. Impulsio coniunctionis in `main` quoque CI incipit.

Coniunctio manu fit. Ne ante successum CI coniungatur, regulam tutelae rami vel ordinem regularum (ruleset) GitHub pro `main` constitue, quae probationem **CI Pass** requirat. Ratio operis sola hanc restrictionem non imponit.

### Rami exstantes sine ratione operis

In ramo tuo, apparatum ex `main` adfer:

```sh
git fetch origin
git merge origin/main
git push
```

Probationes ad certum commissum pertinent. Ratio operis addita probationes in novo commisso impulso excitat. Commissis veteribus probationes non addit.

## Alium cursum excita

In ramo impulso qui rationem operis continet:

```sh
git commit --allow-empty -m "CI excita"
git push
```

## Defectum proba

In uno opere, pro gradu simulationis hoc pone:

```yaml
      - name: Fail intentionally
        run: exit 1
```

Mutationem committe et impelle, ut probationem defectam accipias. Gradum prosperum restitue et iterum impelle, ut probationem prosperam accipias. Cetera opera libera manent et adhuc succedere possunt, sed **CI Pass** deficiet dum ullum opus deficit.
