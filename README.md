# Minishell - Projet 42

## Description

Minishell est une implémentation d’un shell en C réalisée dans le cadre du cursus de l’école 42.
Le but du projet est de reproduire le comportement d’un interpréteur de commandes, en gérant l’exécution de programmes, les redirections, les pipes et les variables d’environnement.

---

## Compilation

Pour compiler le projet :

```bash
make
```

Cela génère l’exécutable `minishell`.

---

## Lancement du programme

Après compilation, lancez le shell avec :

```bash
./minishell
```

---

## Utilisation

Une fois lancé, Minishell attend des commandes utilisateur comme un shell classique.

Vous pouvez :

* Exécuter des commandes système (ex : `ls`, `echo`, `pwd`, etc.)
* Utiliser des pipes (`|`) pour chaîner des commandes
* Utiliser des redirections (`>`, `>>`, `<`)
* Gérer les variables d’environnement (`$VAR`)
* Utiliser les builtins implémentés (ex : `cd`, `export`, `unset`, `exit`, etc.)

Exemple :

```bash
ls -l | grep .c > files.txt
```

---

## Tests

Vous pouvez tester le comportement du shell directement dans le terminal en comparant avec bash :

```bash
bash
./minishell
```

Cela permet de vérifier que le comportement est cohérent.

---

## Notes

* Le comportement dépend des fonctionnalités que vous avez implémentées
* Certaines fonctionnalités avancées de bash peuvent ne pas être prises en charge
* Vérifiez la gestion des signaux et des erreurs pour un comportement conforme

---
