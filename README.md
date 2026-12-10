<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2447F5,100:0f2027&height=200&section=header&text=Portfolio&fontSize=56&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Sylvain%20Kabange%20%C2%B7%20Data%20Scientist%20%C2%B7%20AI%20Engineer%20%C2%B7%20Big%20Data&descSize=19&descAlignY=60" alt="Bannière Portfolio" width="100%">

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=20&pause=1200&color=2447F5&center=true&vCenter=true&width=760&lines=13+projets+filtrables+par+profil+recruteur;Un+seul+fichier+HTML+%C2%B7+z%C3%A9ro+framework;Th%C3%A8me+clair+%2F+sombre+%C2%B7+responsive;H%C3%A9berg%C3%A9+gratuitement+sur+GitHub+Pages" alt="Texte animé">

<br>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-181717?logo=github&logoColor=white)
![Responsive](https://img.shields.io/badge/Responsive-mobile%20%C2%B7%20tablette%20%C2%B7%20PC-2ea44f)
![Dépendances](https://img.shields.io/badge/D%C3%A9pendances-0-success)

<br>

<a href="https://kabangesylvain-ui.github.io/portfolio/"><img src="https://img.shields.io/badge/Voir%20le%20portfolio%20en%20ligne-2447F5?style=for-the-badge&logo=githubpages&logoColor=white" alt="Voir le portfolio"></a>

**🎯 À la recherche d'un stage PFE 2027** en Data Science, Data Engineering, BI, MLOps ou IA.

</div>

---

> **En 30 secondes.** Un portfolio **d'un seul fichier HTML**, sans framework ni étape de build, qui présente **13 projets** de data science et d'IA. Sa particularité : un **filtre par profil recruteur** (Data Science, Data Engineering, MLOps, IA générative) qui fait remonter en premier les projets les plus pertinents pour la personne qui regarde.

---

## 📑 Table des matières

| | Section | | Section |
|---|---------|---|---------|
| 1 | [Contexte et objectif](#-contexte-et-objectif) | 8 | [Lancer en local](#-lancer-en-local) |
| 2 | [Le problème central](#-le-problème-central) | 9 | [Déploiement](#-déploiement-sur-github-pages) |
| 3 | [Description du projet](#-description-du-projet) | 10 | [Personnaliser](#️-personnaliser) |
| 4 | [Fonctionnalités](#-fonctionnalités) | 11 | [Qualité et accessibilité](#-qualité-et-accessibilité) |
| 5 | [Parcours du visiteur](#-parcours-du-visiteur) | 12 | [Limites et perspectives](#-limites-et-perspectives) |
| 6 | [Choix techniques](#-choix-techniques) | 13 | [Compétences démontrées](#-compétences-démontrées) |
| 7 | [Structure du dépôt](#-structure-du-dépôt) | 14 | [Contact](#-contact) |

---

## 🎯 Contexte et objectif

Un recruteur passe **quelques secondes** sur un portfolio. Un CV en PDF ne montre pas le travail réalisé, et une simple liste de liens GitHub oblige à ouvrir chaque dépôt pour comprendre de quoi il s'agit.

**Objectif :** créer une vitrine professionnelle qui présente mes projets, mon parcours et mes compétences de façon **claire, rapide à parcourir et adaptée à chaque profil de recruteur**, tout en restant simple à héberger et à maintenir.

| # | Objectif spécifique |
|---|---------------------|
| 1 | Présenter 13 projets avec leur **chiffre clé** visible d'un coup d'œil |
| 2 | Adapter l'ordre des projets au **profil recherché** par le recruteur |
| 3 | Détailler chaque projet (méthode, outils, lien GitHub) sans surcharger la page |
| 4 | Regrouper parcours, compétences, formation et certifications |
| 5 | Rester lisible sur mobile, tablette et ordinateur, en clair comme en sombre |
| 6 | Être hébergé **gratuitement** et modifiable en quelques minutes |

## 🧩 Le problème central

> **Comment présenter un profil polyvalent (data science, data engineering, MLOps, IA générative) à des recruteurs qui cherchent chacun une compétence différente, sans leur imposer de tout lire ?**

| Difficulté | Pourquoi c'est difficile | Réponse apportée |
|------------|--------------------------|------------------|
| **Profil polyvalent** | Un data engineer et un spécialiste IA ne cherchent pas la même chose | Filtre par profil : les projets pertinents passent en premier |
| **Attention limitée** | Un recruteur lit très vite | Chaque projet affiche un **chiffre clé** sur la carte |
| **Trop de détails** | Tout afficher alourdit la page | Cartes synthétiques, fiche détaillée à la demande |
| **Maintenance** | Un site complexe se périme vite | Un seul fichier, données dans des tableaux JavaScript faciles à éditer |
| **Hébergement et coût** | Un serveur a un coût et demande du suivi | Site statique sur GitHub Pages, gratuit |
| **Accessibilité** | Les animations et les thèmes peuvent gêner | Thème automatique, respect de `prefers-reduced-motion` |

## 📖 Description du projet

C'est un site **statique** : tout le contenu, le style et le comportement sont dans **un seul fichier**, `index.html`. Il n'y a ni serveur, ni base de données, ni outil de compilation.

Les projets et les compétences sont stockés dans des **tableaux JavaScript** (`P` et `S`) : ajouter un projet revient à ajouter une entrée dans un tableau. Le filtre de profil réordonne ces tableaux, et les cartes sont générées à partir des données.

## ✨ Fonctionnalités

| | Fonctionnalité | Détail |
|---|----------------|--------|
| 🎯 | **Filtre par profil recruteur** | Data Science, Data Engineering, MLOps ou IA générative : les projets les plus pertinents passent en premier |
| 🗂️ | **13 projets en cartes** | Chiffre clé en évidence, fiche détaillée (méthode, outils, lien GitHub) |
| ✨ | **Accueil dynamique** | Titre qui défile, chiffres clés animés |
| 🧰 | **Parcours et compétences** | Expériences, formation, certifications, compétences regroupées par domaine |
| 🌓 | **Thème clair / sombre** | Automatique selon l'appareil, avec un bouton de bascule |
| 📱 | **Responsive** | Mobile, tablette et ordinateur |
| ♿ | **Animations réduites** | Respect de `prefers-reduced-motion` |
| 📦 | **Aucune dépendance** | Un seul fichier HTML, sans framework ni build |

## 🧭 Parcours du visiteur

```mermaid
flowchart LR
    A["👋 Arrivée<br/>titre animé + chiffres clés"] --> B["🎯 Choix d'un profil<br/>DS · DE · MLOps · IA"]
    B --> C["🗂️ Cartes de projets<br/>classées par pertinence"]
    C --> D["🔍 Fiche détaillée<br/>méthode · outils"]
    D --> E["🔗 Dépôt GitHub"]
    C --> F["🧰 Compétences<br/>et parcours"]
    F --> G["📬 Contact"]
```

| Étape | Ce que voit le recruteur | Intention |
|-------|--------------------------|-----------|
| **1. Arrivée** | Le titre, la disponibilité (PFE 2027) et des chiffres clés | Comprendre en 5 secondes qui je suis et ce que je cherche |
| **2. Filtre** | Quatre profils au choix | Orienter la lecture vers ce qui l'intéresse |
| **3. Cartes** | Chaque projet avec son résultat chiffré | Juger vite l'impact |
| **4. Fiche** | Méthode, outils, lien GitHub | Vérifier la substance |
| **5. Contact** | LinkedIn, email, GitHub, Hugging Face | Passer à l'action |

## 🧠 Choix techniques

| Décision | Alternative écartée | Raison |
|----------|---------------------|--------|
| **Un seul fichier HTML** | React, Vue, Next.js | Aucun build, déploiement immédiat, rien à maintenir côté outils |
| **JavaScript natif** | Bibliothèques (jQuery, frameworks) | Moins de poids, aucune dépendance qui vieillit |
| **Données dans des tableaux JS** | CMS, base de données | Ajouter un projet en quelques lignes, sans backend |
| **Variables CSS et grid / flexbox** | Framework CSS (Bootstrap, Tailwind) | Thème clair / sombre simple et page légère |
| **GitHub Pages** | Hébergement payant | Gratuit, HTTPS, mises à jour par simple `git push` |
| **Filtre par profil** | Liste unique de projets | Un profil polyvalent se lit mieux quand on peut l'orienter |

## 🧰 Technologies

| Catégorie | Outils |
|---|---|
| **Structure** | HTML5 |
| **Style** | CSS3 (variables, grid, flexbox, thème sombre) |
| **Interactivité** | JavaScript natif (aucune bibliothèque) |
| **Polices** | Bricolage Grotesque, Instrument Sans (Google Fonts) |
| **Hébergement** | GitHub Pages |

## 📁 Structure du dépôt

```
portfolio/
├── index.html    # Page complète : HTML, CSS et JavaScript
└── README.md
```

## 🚀 Lancer en local

```bash
# 1. Cloner le dépôt
git clone https://github.com/kabangesylvain-ui/portfolio.git
cd portfolio

# 2. Ouvrir index.html dans le navigateur,
#    ou lancer un petit serveur local :
python -m http.server 8000
# puis aller sur http://localhost:8000
```

## 🌍 Déploiement sur GitHub Pages

| Étape | Action |
|-------|--------|
| 1 | Pousser `index.html` sur la branche `main` |
| 2 | Dans le dépôt : **Settings → Pages** |
| 3 | **Source** : `Deploy from a branch`, branche `main`, dossier `/ (root)` |
| 4 | Attendre quelques minutes : le site est publié sur `https://kabangesylvain-ui.github.io/portfolio/` |

## ✏️ Personnaliser

Tout se trouve dans `index.html` :

| Pour modifier | Où |
|---|---|
| Les projets (titre, chiffre clé, détails, lien GitHub) | tableau JavaScript `var P=[...]` |
| Les compétences | tableau `var S=[...]` |
| Les couleurs et le thème | variables CSS dans `:root` |
| Les expériences, formation, certifications | sections HTML correspondantes |
| Les contacts | section `#contact` |

<details>
<summary><b>➕ Ajouter un projet</b></summary>

Copier une entrée de `P` et renseigner :

| Champ | Rôle |
|-------|------|
| `t` | Titre du projet |
| `big` | Chiffre clé affiché sur la carte |
| `lab` | Légende du chiffre clé |
| `tags` | Profils concernés : `ds`, `de`, `mlops`, `ia` |
| `d` | Description courte |
| `b` | Points clés |
| `st` | Outils utilisés |
| `g` | Nom du dépôt GitHub |

Les `tags` décident dans quels filtres le projet remonte en premier : un projet taggé `ia` et `mlops` sera mis en avant pour ces deux profils.

</details>

## ✅ Qualité et accessibilité

| Point | Mise en œuvre |
|-------|---------------|
| **Thème** | Clair ou sombre automatiquement selon l'appareil (`prefers-color-scheme`), avec bascule manuelle |
| **Mouvement** | Animations réduites pour les visiteurs qui le demandent (`prefers-reduced-motion`) |
| **Adaptabilité** | Mise en page fluide (grid et flexbox) sur mobile, tablette et ordinateur |
| **Légèreté** | Aucun framework, aucune bibliothèque, un seul fichier |
| **Maintenance** | Contenu séparé de la logique : projets et compétences dans des tableaux |

## 🚧 Limites et perspectives

**Limites**

- Les données sont **dans le code** : modifier un projet demande d'éditer `index.html`.
- Un seul fichier est simple, mais devient **long** à mesure que le contenu grandit.
- Les polices viennent de **Google Fonts** : la page fait donc un appel à un service externe, et sans connexion, la police de secours s'affiche.
- Un site statique **n'a pas de mesure d'audience** : je ne sais pas quels projets sont consultés.
- Le référencement par les moteurs de recherche n'a pas été optimisé de façon spécifique.

**Perspectives**

- Ajouter un **aperçu** (capture) du site dans ce README
- Séparer les données dans un fichier `projets.json`, chargé par le script
- Ajouter les balises **Open Graph** pour de belles cartes de partage (LinkedIn, messageries)
- Mesurer la performance et l'accessibilité avec **Lighthouse**, puis afficher les scores
- Proposer le **CV en téléchargement** et une version **anglaise** du site
- Héberger les polices localement pour supprimer l'appel externe

## 🏆 Compétences démontrées

- **Développement front-end** : HTML5, CSS3 moderne (variables, grid, flexbox), JavaScript natif
- **Design adaptatif** et thème clair / sombre
- **Accessibilité** : respect des préférences utilisateur (mouvement réduit, thème)
- **Conception orientée utilisateur** : filtre par profil, chiffres clés, fiches à la demande
- **Déploiement** : publication continue avec Git et GitHub Pages
- **Sobriété technique** : choisir la solution la plus simple qui répond au besoin

---

## 📬 Contact

<p align="center">
  <a href="https://www.linkedin.com/in/kabange-mbuya-sylvain-a662983b2"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:kabangembuya99@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/kabangesylvain-ui"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://huggingface.co/sylvain-datascience"><img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"></a>
</p>

<div align="center">

📍 Sousse, Tunisie

⭐ *« Transformer les données en solutions intelligentes. »*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,100:2447F5&height=100&section=footer" alt="" width="100%">

</div>
