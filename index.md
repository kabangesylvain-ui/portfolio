# 🌐 Portfolio Personnel - Kabange Mbuya Sylvain

Portfolio professionnel de **Sylvain Kabange Mbuya**, Data Scientist | AI Engineer | Big Data, étudiant en Master 2 Big Data & Data Science Engineering à Horizon School of Digital Technologies (Sousse, Tunisie).

🎯 **À la recherche d'un stage PFE 2027** en Data Science, Data Engineering, BI, MLOps ou IA.

[![Voir le portfolio](https://img.shields.io/badge/Voir%20le%20portfolio-2447F5?style=for-the-badge&logo=githubpages&logoColor=white)](https://kabangesylvain-ui.github.io/portfolio/)
[![GitHub Pages](https://img.shields.io/badge/D%C3%A9ploy%C3%A9%20sur-GitHub%20Pages-181717?style=for-the-badge&logo=github&logoColor=white)](https://kabangesylvain-ui.github.io/portfolio/)

---

## ✨ Fonctionnalités

- **Filtre par profil recruteur** : Data Science, Data Engineering, MLOps ou IA générative. Les projets les plus pertinents passent en premier.
- **13 projets** en cartes avec leur chiffre clé, et une fiche détaillée (méthode, outils, lien GitHub, figures de résultats).
- **Galerie d'images** avec agrandissement (flèches et touches ← → pour naviguer). Une image introuvable est masquée automatiquement.
- **Accueil dynamique** : titre qui défile, chiffres clés animés, bouton de téléchargement du CV.
- **Profil et atouts** : stage recherché, langues, qualités.
- **Parcours, compétences, formation et certifications** regroupés par domaine.
- **Thème clair / sombre**, automatique selon l'appareil, avec bouton de bascule.
- **Responsive** (mobile, tablette, ordinateur), `prefers-reduced-motion` respecté, navigation au clavier.
- **SEO** : description, aperçu de partage (Open Graph) et données structurées (schema.org `Person`).
- **Aucune dépendance** : un seul fichier HTML, sans framework ni étape de build.

---

## 🛠️ Technologies

| Catégorie | Outils |
|---|---|
| Structure | HTML5 |
| Style | CSS3 (variables, grid, flexbox, thème sombre) |
| Interactivité | JavaScript natif (aucune bibliothèque) |
| Polices | Bricolage Grotesque, Instrument Sans (Google Fonts) |
| Hébergement | GitHub Pages |

---

## 📁 Structure du dépôt

```
portfolio/
├── index.html                          # Page complète : HTML, CSS et JavaScript
├── CV_Kabange_Mbuya_Sylvain.pdf        # CV téléchargeable depuis l'accueil
├── images/                             # Images de la galerie
│   ├── Architecture.png
│   ├── Classification.png
│   ├── RNN et LSTM.png
│   ├── Distribution.png
│   ├── R1.png
│   ├── Graphique.png
│   ├── Controle de version.png
│   ├── Data science.png
│   ├── Matrice de confusion.png
│   └── capteur IO.png
└── README.md
```

> ⚠️ Les noms de fichiers doivent correspondre **exactement** à ceux du tableau `GAL` dans `index.html` (majuscules et espaces compris).

---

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

---

## 🌍 Déploiement sur GitHub Pages

1. Pousser `index.html`, le dossier `images/` et le CV sur la branche `main`.
2. Dans le dépôt : **Settings → Pages**.
3. **Source** : `Deploy from a branch`, branche `main`, dossier `/ (root)`.
4. Après quelques minutes, le site est disponible sur `https://kabangesylvain-ui.github.io/portfolio/`.

---

## ✏️ Personnaliser

Tout se trouve dans `index.html` :

| Pour modifier | Où |
|---|---|
| Les projets (titre, chiffre clé, détails, lien GitHub, figures) | tableau JavaScript `var P=[...]` |
| Les images de la galerie et leurs légendes | tableau `var GAL=[...]` |
| Les couleurs et le thème | variables CSS dans `:root` |
| Les expériences, formation, certifications, profil | sections HTML correspondantes |
| Les contacts et les liens de partage | section `#contact` et balises `<meta>` / JSON-LD en haut du fichier |

**Ajouter un projet** : copier une entrée de `P` et renseigner `t` (titre), `big` (chiffre clé), `lab` (légende), `tags` (`ds`, `de`, `mlops`, `ia`), `d` (description), `b` (points clés), `st` (outils), `g` (nom du dépôt GitHub) et, en option, `im` (images du dépôt à afficher dans la fiche).

**Ajouter une image** : la placer dans `images/`, puis ajouter une ligne `["images/mon-image.png","Légende","Catégorie"]` dans `GAL`.

---

## 📬 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kabange-mbuya-sylvain-a662983b2)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kabangembuya99@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kabangesylvain-ui)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/sylvain-datascience)

📍 Sousse, Tunisie · 📞 +216 54 977 430

---

⭐ *« Transformer les données en solutions intelligentes. »*
