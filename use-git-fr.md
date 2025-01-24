## Comment poster des modifications

Pour poster vos modifications, voici plusieurs solutions :

1.   **Commit direct sur le dépôt** :

    -   Utilisez l'onglet "Git" dans RStudio pour faire un commit directement sur le dépôt.

    -   Note : Ce n'est pas idéal car il y a un risque d'insérer des erreurs, mais c'est plus simple pour commencer.

2.  **Créer un fork et faire une pull request** :

    -   Créez un fork du dépôt sur GitHub.

    -   Clonez votre fork sur votre machine locale en utilisant RStudio :

        -   Allez dans "File" \> "New Project" \> "Version Control" \> "Git".

        -   Entrez l'URL de votre fork et choisissez un répertoire local pour cloner le projet.

    -   Appliquez vos modifications et faites des commits en utilisant l'onglet "Git" dans RStudio.

    -   Proposez d'intégrer vos modifications en effectuant une pull request sur l'interface GitHub.

3.  **Utiliser l'interface en ligne pour poster des "Issues"** :

    -   Si vous avez des idées, des suggestions ou des problèmes, utilisez l'interface GitHub pour créer une "Issue".

## Instructions détaillées pour les débutants

Si vous n'avez jamais utilisé Git ou GitHub, voici des instructions simples pour vous aider à démarrer :

1.  **Forker le dépôt** :

    -   Allez sur la page GitHub du dépôt et cliquez sur le bouton "Fork" en haut à droite pour créer une copie de ce dépôt sur votre compte GitHub.

2.  **Cloner votre fork** :

    -   Ouvrez RStudio.

    -   Allez dans "File" \> "New Project" \> "Version Control" \> "Git".

    -   Entrez l'URL de votre fork GitHub et choisissez un répertoire local où cloner le projet.

3.  **Créer une nouvelle branche** :

    -   Dans RStudio, ouvrez l'onglet "Git".

    -   Cliquez sur "New Branch", donnez un nom descriptif à votre branche, puis cliquez sur "Create".

4.  **Faire des modifications**

    -   Ouvrez les fichiers dans RStudio, faites vos modifications ou ajoutez de nouveaux fichiers, puis enregistrez-les.

5.  **Commiter vos changements** :

    -   Sélectionnez les fichiers modifiés dans le panneau "Git" de RStudio.

    -   Cliquez sur "Commit", ajoutez un message descriptif pour vos changements, puis cliquez sur "Commit".

    -   Cliquez sur "Push" pour envoyer vos modifications à votre fork sur GitHub.

6.  **Ouvrir une Pull Request**

    -   Allez sur la page GitHub de votre fork.

    -   Cliquez sur "Compare & pull request".

    -   Décrivez vos modifications et soumettez la Pull Request.