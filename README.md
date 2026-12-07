# the_new_isen
La nouvelle version du site de Isen NANTES créée par des étudiants passionnés par l'école durant un projet web

Ce dépôt contient le code source de notre site web (HTML, CSS, JavaScript). Ce document explique comment travailler à plusieurs avec Git et GitHub, même si vous n'avez jamais utilisé ces outils.

## 1. Comprendre les notions de base

- **Git** : logiciel installé sur votre ordinateur qui garde l'historique de toutes les modifications du projet.
- **GitHub** : site web qui héberge le dépôt (*repository*) et permet de partager le code avec l'équipe.
- **Commit** : une « sauvegarde » de vos modifications, accompagnée d'un message qui explique ce que vous avez fait.
- **Branche** : une copie parallèle du projet sur laquelle on travaille sans casser la version principale (`main`).
- **Pull request (PR)** : une demande pour fusionner votre branche dans `main`, relue par un autre membre de l'équipe.

## 2. Installation (une seule fois)

1. Installez Git : [git-scm.com/downloads](https://git-scm.com/downloads).
2. Configurez votre identité :

```bash
git config --global user.name "Prénom Nom"
git config --global user.email "votre.email@exemple.com"
```

4. Demandez à l'administrateur du dépôt de vous ajouter comme collaborateur (*Settings → Collaborators*), puis acceptez l'invitation reçue par e-mail.

## 3. Récupérer le projet

```bash
git clone https://github.com/NOM-UTILISATEUR/NOM-DU-DEPOT.git
cd NOM-DU-DEPOT
```

Ouvrez ensuite le dossier dans votre éditeur (par exemple VS Code) et lancez `index.html` dans un navigateur pour voir le site.

## 4. Structure du projet

```
NOM-DU-DEPOT/
├── index.html        # Page d'accueil
├── pages/            # Autres pages du site
├── css/              # Feuilles de style
├── js/               # Scripts JavaScript
├── images/           # Images et icônes
└── README.md         # Ce fichier
```

*(Adaptez cette arborescence à votre projet réel.)*

## 5. Méthode de travail au quotidien

Suivez toujours ces étapes dans cet ordre.

### Étape 1 – Se mettre à jour

Avant de commencer à travailler, récupérez les dernières modifications de l'équipe :

```bash
git checkout main
git pull
```

### Étape 2 – Créer sa propre branche

Une branche par tâche, avec un nom explicite :

```bash
git checkout -b feature/page-contact
```

### Étape 3 – Modifier le code, puis enregistrer

```bash
git status                       # voir les fichiers modifiés
git add .                        # préparer toutes les modifications
git commit -m "Ajoute le formulaire de contact"
```

Un bon message de commit est court, à l'impératif, et décrit **ce qui change** (« Corrige le menu mobile », et non « modifs »).

### Étape 4 – Envoyer sa branche sur GitHub

```bash
git push -u origin feature/page-contact
```

### Étape 5 – Ouvrir une pull request

1. Sur GitHub, cliquez sur le bandeau **Compare & pull request**.
2. Décrivez brièvement ce que vous avez fait.
3. Désignez un relecteur dans *Reviewers*.
4. Après validation, cliquez sur **Merge pull request**, puis supprimez la branche.

## 6. Règles d'équipe

- Ne jamais travailler directement sur `main`.
- Un commit = une modification cohérente ; commiter souvent.
- Toujours faire un `git pull` avant de commencer à travailler.
- Faire relire chaque pull request par au moins une autre personne.
- Ne pas versionner de fichiers inutiles ou sensibles (mots de passe, clés d'API) : ajoutez-les dans un fichier `.gitignore`.

## 7. Résoudre un conflit de fusion

Un conflit survient lorsque deux personnes modifient les mêmes lignes d'un fichier. Git le signale avec des marqueurs :

```
<<<<<<< HEAD
votre version
=======
version de l'autre personne
>>>>>>> main
```

Pour le résoudre :

1. Ouvrez le fichier, choisissez (ou combinez) les deux versions, puis supprimez les marqueurs `<<<<<<<`, `=======` et `>>>>>>>`.
2. Enregistrez, puis exécutez :

```bash
git add fichier-concerné.html
git commit -m "Résout le conflit sur fichier-concerné.html"
git push
```

En cas de doute, demandez de l'aide avant de forcer quoi que ce soit.

## 8. Aide-mémoire des commandes

| Commande | Utilité |
|---|---|
| `git clone <url>` | Copier le dépôt sur son ordinateur |
| `git status` | Voir l'état des fichiers |
| `git pull` | Récupérer les modifications de GitHub |
| `git checkout -b <nom>` | Créer et rejoindre une nouvelle branche |
| `git checkout <nom>` | Changer de branche |
| `git add .` | Préparer toutes les modifications |
| `git commit -m "message"` | Enregistrer les modifications |
| `git push` | Envoyer ses commits sur GitHub |
| `git log --oneline` | Consulter l'historique |
| `git diff` | Voir les modifications non enregistrées |

## 9. Publier le site avec GitHub Pages (optionnel)

1. Sur GitHub : **Settings → Pages**.
2. Dans *Source*, choisissez la branche `main` et le dossier `/ (root)`.
3. Après quelques minutes, le site est accessible à l'adresse `https://NOM-UTILISATEUR.github.io/NOM-DU-DEPOT/`.

## 10. Ressources utiles

- [Documentation officielle de GitHub](https://docs.github.com/fr)
- [Livre *Pro Git* (en français)](https://git-scm.com/book/fr/v2)
- [Learn Git Branching](https://learngitbranching.js.org/?locale=fr_FR) : apprentissage interactif

## Équipe

| Nom | Rôle |
|---|---|
| Maxence ROY | À compléter |
| Julia MANOUKIAN | À compléter |
| Louis LEMAIRE | À compléter |
