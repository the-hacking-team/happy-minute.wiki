# Workflow

## Protected branches: develop and master

The main idea is to keep the `master` branch clean and functional, even if not completely up to date. No commits are made to `master` and pull requests should only be made from the `develop` branch. This branch is protected and needs 2 reviewers before a merge can be made.

In this project, the `develop` branch is set as the default branch, so any pull requests default to `develop`. This branch is intended to be more up to date, even if any merge should be made through a pull request, reviews are only suggested and not mandatory.

## Feature branches

Feature branches should be made from and up to date `develop`, and when the feature is ready a pull request to develop can be made.

## hotfix and release branches

When a bug reached `master` it is necessary to create a new branch from `master`, fix the bug, and merge this hotfix branch directly to master and develop.

It is also possible to define `release` branches, between `develop` and `master`. The idea is to freeze new functionalities from a current `develop` and include only bug fixes (no new features). 

## Ok, and now what do I type? where do I click?

### develop and master branches

La branche master est présente par défaut sur git. On ajoute une intégration dans heroku pour qu'elle se déploie automatiquement.
![Screenshot 2020-08-28 233550](https://user-images.githubusercontent.com/37190085/91617034-5a1e1880-e987-11ea-837d-fbf3dd3ad36e.jpg)

On crée une branche develop qu'on push sur github (le `-b` signifie nouvelle branche, `origin` est un nom de remote qui signifie ici GitHub) : 
```
git checkout -b develop
git push -u origin develop
```

Comme pour la branche master on ajoute une intégration heroku, sur un second site.

### workflow classique

On se positionne sur develop, qu'on garde toujours à jour : 
```
git checkout develop
git pull
```

A partir de là on créé une branche feature : 
```
git checkout -b add-devise
```

Et on peut travailler en pensant à commit assez régulièrement (dans l'idéal des jolis messages, pas juste une ligne avec `-m`). On peut aussi push notre branche sur GitHub pour que tout le monde puisse voir où on en est.
```
git push -u origin add-devise
[work]
git add . && git commit -m "Ajout du modèle User avec devise" && git push
[work]
```

De temps en temps, et en particulier quand on s'apprête à proposer nos modifications sur develop, on met à jour nos branches avec des modifications qui auraient été faites upstream.
```
git checkout develop
git pull                # Ici normalement tout va bien (pas de conflits possibles)
git checkout add-devise
git merge develop       # Ici on gère les conflits éventuels (et dans ce cas on termine par un git commit, sinon il est déjà fait au merge sans conflit)
```

Maintenant on pourrait tout à fait faire un `git checkout develop && git merge add-devise`. Je suggère que pour tout les merge dans develop (comme pour ceux sur master) on ouvre plutôt un pull request sur GitHub, on informe éventuelle l'équipe qui peut regarder ce qui va être merge et commenter. On peut aussi demander à GitHub d'attendre que X personnes aient validés avant que le merge se fasse.