# Workflow

## Protected branches: develop and master

The main idea is to keep the `master` branch clean and functional, even if not completely up to date. No commits are made to `master` and pull requests should only be made from the `develop` branch. This branch is protected and needs 2 reviewers before a merge can be made.

In this project, the `develop` branch is set as the default branch, so any pull requests default to `develop`. This branch is intended to be more up to date, even if any merge should be made through a pull request, reviews are only suggested and not mandatory.

## Feature branches

Feature branches should be made from and up to date `develop`, and when the feature is ready a pull request to develop can be made.

## Quelques ajouts : hotfix et release

Le premier ajout dans ce workflow à considérer est la notion de hotfix. Si un bug est découvert alors que le code a déjà atteint master, on n'attend pas de repasser par toutes les étapes standards, on créé une branche hotfix pour ce bug à partir de master, on corrige le bug, puis on intègre directement à master et develop.

Ensuite dans ce process il y a une certaine protection de master puisqu'une modification doit passer par develop avant d'atteindre master. Cependant la branche develop évolue parfois un peu vite et ne parait pas assez stabilisée pour être envoyée sur master. On peut alors définir une branche qui vient se caler entre develop et master, qui freeze les fonctionnalités et n'intègre que les bug fix de develop.

**Commentaire (MV)** Pour un projet sur une semaine, une branche release me parait un peu overkill, mais pourquoi pas en faire une à l'approche de la deadline, ça fait une petite sécurité supplémentaire.


## Et concrètement ça se passe comment ?

### branches develop et master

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