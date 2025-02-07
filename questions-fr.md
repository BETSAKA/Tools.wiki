# Créer une Issue sur Github

Une issue sur GitHub est utilisée pour signaler un problème, proposer une amélioration ou discuter d’un sujet lié à un projet. Voici quelques bonnes pratiques pour rédiger une issue efficace.

## 1. Choisir un bon titre

Le titre doit être clair et précis. Évitez les formulations vagues comme "*Bug à corriger*". Préférez : "*Erreur dans la fonction analyse_donnees() lorsque l’entrée est vide*"

## 2. Décrire le problème ou la demande

Dans la description, fournissez les informations essentielles :

- Contexte : Pourquoi cette issue est importante;
- Étapes pour reproduire un bug (si applicable);
- Comportement attendu vs comportement observé;
- Proposition de solution (optionnel).

## 3. Ajouter des Captures d'Écran et du Code

Si possible, incluez des captures d’écran ou des exemples de code pour illustrer le problème.

Les captures d'écran se collent en appuyant sur CTRL + V dans l'éditeur

Les fragments de code peuvent s'inclure au fil du texte en utilisant des backticks (alt gr + 8).

Pour afficher un court extrait de code dans une phrase, utilisez un seul backtick :

<pre> Voici un exemple de `code en ligne` dans une phrase. </pre>

Pour insérer un bloc de code complet, utilisez trois backticks avant et après le code :
<pre> ``` 
Voici un bloc de code multiligne. Il reste bien formaté. 
``` </pre>

``` 
Voici un bloc de code multiligne. Il reste bien formaté. 
```

Pour améliorer la lisibilité, spécifiez le langage (r, python, yaml...) après les trois backticks :
<pre> ```yaml 
title: "Mon Document" 
author: "Nom de l’auteur" 
format: pdf 
``` </pre>

```yaml 
title: "Mon Document" 
author: "Nom de l’auteur" 
format: pdf 
```

## 4. Fermez les issues

Une fois que l'Issue a été résolue, pensez à cliquer sur "Close issue".