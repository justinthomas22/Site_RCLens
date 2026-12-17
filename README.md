# Site RC Lens

Site web vitrine consacré au Racing Club de Lens, présentant son histoire, son stade, ses supporters et son identité.

Ce projet permet de mettre en pratique les fondamentaux du développement web front-end à travers la conception d'un site multipage, intégrant des éléments visuels et interactifs aux couleurs du club.

**[Accéder au site web](https://justinthomas22.github.io/Site_RCLens/)**

## Fonctionnalités

- Page d'accueil avec présentation du club.
- Carrousel interactif de photographies.
- Présentation de l'histoire du RC Lens.
- Découverte du stade Bollaert-Delelis.
- Affichage d'un classement de Ligue 1.
- Interface de connexion.
- Navigation entre les différentes pages.
- Liens vers les réseaux sociaux du club.

## Architecture du projet

Le projet repose sur une architecture web statique. Chaque page HTML dispose d'une feuille de style dédiée et utilise une feuille de style commune pour les éléments partagés.

### Arborescence

```text
Site_RCLens/
├── css/
│   ├── style.css       # Styles communs et navigation
│   ├── index.css       # Styles de la page d'accueil
│   ├── histoire.css    # Styles de la page Histoire
│   ├── stade.css       # Styles de la page Stade
│   ├── classement.css  # Styles du classement
│   └── connexion.css   # Styles du formulaire de connexion
├── img/                # Logos, photographies et icônes
├── js/
│   └── carousel.js     # Gestion du carrousel
├── index.html           # Page d'accueil
├── histoire.html        # Histoire du club
├── stade.html           # Présentation du stade
├── classement.html      # Classement de Ligue 1
├── connexion.html       # Interface de connexion
└── README.md
```

### Navigation

```mermaid
flowchart TD
    A[Page d'accueil] --> B[Histoire]
    A --> C[Stade]
    A --> D[Classement]
    A --> E[Connexion]
    A --> F[Carrousel de photographies]
```

## Stack technique

| Technologie | Utilisation |
| --- | --- |
| HTML5 | Structure et contenu des pages |
| CSS3 | Mise en page, styles et transitions |
| JavaScript | Gestion des interactions du carrousel |
| Git | Gestion de versions |
| GitHub | Hébergement du code source |
| GitHub Pages | Hébergement du site web |

## Temps consacré au projet

| Indicateur | Valeur |
| --- | --- |
| Début du projet | 3 novembre 2025 |
| Dernière modification analysée | 10 novembre 2025 |
| Période de développement observable | 1 semaine |
| Nombre de commits à cette date | 2 |

La période indiquée est issue de l'historique Git. Le temps de travail effectif reste à renseigner.

## Prérequis

- Un navigateur web moderne (Chrome, Firefox ou Edge).
- [Git](https://git-scm.com/downloads) pour récupérer le projet.
- Un éditeur de code comme [Visual Studio Code](https://code.visualstudio.com/) pour modifier le site.

Le site utilise des technologies web natives et ne nécessite aucune installation de dépendances.

## Installation

Cloner le dépôt GitHub.

```bash
git clone https://github.com/justinthomas22/Site_RCLens.git
cd Site_RCLens
```

## Lancement du projet

### Ouverture directe

Ouvrir le fichier `index.html` dans un navigateur web.

### Lancement avec un serveur local

Si Python est installé, il est possible de démarrer un serveur HTTP local depuis la racine du projet.

```bash
python -m http.server 8000
```

Le site sera accessible à l'adresse :

http://localhost:8000

### Version en ligne

Le projet est également accessible directement sur GitHub Pages.

https://justinthomas22.github.io/Site_RCLens/

## Tests

Le projet repose actuellement sur des tests fonctionnels manuels.

| Élément testé | Résultat attendu |
| --- | --- |
| Navigation | Accès aux différentes pages |
| Carrousel | Défilement des images dans les deux sens |
| Classement | Affichage du tableau et mise en évidence du RC Lens |
| Formulaire | Vérification des champs obligatoires |
| Images | Chargement des photographies et des logos |
| Réseaux sociaux | Redirection vers les pages associées |
| Affichage mobile | Vérification de la lisibilité et de la mise en page |

Les outils de développement du navigateur permettent également de détecter les erreurs JavaScript et de vérifier le chargement des ressources.

## État du projet

Le site constitue une première version front-end.

- Le classement correspond aux données saisies manuellement pour la saison 2025-2026.
- L'interface de connexion est une maquette. L'authentification et l'inscription restent à implémenter.
- L'adaptation du script du carrousel à la page Stade reste à finaliser.

## Déploiement

Le site est hébergé avec GitHub Pages, qui permet de publier directement ses fichiers statiques.

```mermaid
flowchart LR
    A[Développement local] --> B[Commit Git]
    B --> C[Dépôt GitHub]
    C --> D[GitHub Pages]
    D --> E[Site accessible en ligne]
```

## Participant au projet

| Participant | Contribution |
| --- | --- |
| [Thomas Justin](https://github.com/justinthomas22) | Conception, développement et mise en ligne du site |
