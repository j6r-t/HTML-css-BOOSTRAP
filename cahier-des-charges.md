# Cahier des charges — Projet « HTML, CSS, Bootstrap »

## Lumière Optics — Site vitrine & e-commerce d'un atelier de lunetterie

---

## 1. Équipe

- **Réalisé par :** Jesser Chebbi
- **Mode de travail :** individuel

---

## 2. Présentation du projet

**Lumière Optics** est un site statique pour un atelier indépendant de lunetterie
(fabrication artisanale de montures optiques et solaires). Le thème choisi est le
**e-commerce / site vitrine**, parmi les sujets proposés dans le cahier des charges du module.

Le site permet au visiteur de :

- découvrir l'atelier et sa collection de montures sur la page d'accueil ;
- parcourir le catalogue complet des montures avec leurs prix ;
- simuler l'achat d'une monture et consulter un panier ;
- prendre rendez-vous via un formulaire de contact.

---

## 3. Consistance du projet

### 3.1 Pages du site (travail individuel → minimum 3 pages exigées)

Le site comporte **4 pages** :

| # | Page | Fichier | Contenu |
|---|------|---------|---------|
| 1 | Accueil | `index.html` | Section hero, carrousel d'images, sélection de montures en cartes |
| 2 | Catalogue | `frames.html` | Hero de présentation, grille de 6 montures (cartes avec prix), fenêtre modale de confirmation d'achat |
| 3 | Rendez-vous | `visit.html` | Formulaire de prise de rendez-vous (nom, prénom, téléphone, sexe, boutique, spécifications) |
| 4 | Panier | `pannier.html` | Récapitulatif du panier : produit, prix, quantité, bouton d'achat |

> Exigence respectée : minimum **3 pages** pour un travail individuel — le site en propose 4.

### 3.2 Technologies utilisées

- **HTML5** — structure sémantique (`header`, `main`, `section`, `footer`, `nav`).
- **CSS3** — feuille de style personnalisée `style.css` : mise en page avec **CSS Grid** et **Flexbox**, couleurs et typographie personnalisées, effets au survol (hover, transitions).
- **Bootstrap 5.3.3** (version acceptée : 4 ou 5 ✓), chargé via CDN.

### 3.3 Composants Bootstrap utilisés

L'utilisation de Bootstrap est limitée aux composants autorisés par le cahier des charges :

| Composant exigé | Utilisé ? | Où |
|-----------------|-----------|-----|
| **Boutons** | ✓ | Toutes les pages (`.btn`, `.btn-close`, `.navbar-toggler`) |
| **Carrousel** | ✓ | `index.html` — carrousel d'images de la collection |
| **Jumbotron** | ✓ | Section hero de `index.html` et `frames.html` (bannière d'accueil avec titre, texte et boutons — la classe Jumbotron a disparu en Bootstrap 5, elle est recréée en CSS) |
| **Card** | ✓ | `index.html` et `frames.html` — cartes des montures (`.card`, `.card-body`, `.card-img-top`) |
| **Alert** | ✓ | Message d'information dans la fenêtre modale de `frames.html` |
| **Modal** | ✓ | `frames.html` — fenêtre modale « Confirm your order » à l'achat d'une monture |

Composants supplémentaires autorisés : **Navbar** (menu responsive avec burger),
**Formulaires** (`.form-control`, `.form-select`, `.form-check`, `input group`).

### 3.4 Responsive design

- Navbar responsive avec menu burger (`.navbar-expand-lg`) sur mobile.
- Grilles CSS adaptatives (`repeat(auto-fit, minmax(250px, 1fr))`) pour les cartes et le pied de page.
- Meta viewport présent sur toutes les pages.

---

## 4. Captures d'écran

Les captures d'écran du site sont disponibles dans le dossier [`screenshots/`](screenshots/) :

| Capture | Description |
|---------|-------------|
| `screenshots/index.png` | Page d'accueil : hero, carrousel, cartes de montures |
| `screenshots/frames.png` | Page catalogue : grille des 6 montures avec prix |
| `screenshots/frames-modal.png` | Fenêtre modale de confirmation d'achat (composant Modal) |
| `screenshots/visit.png` | Formulaire de prise de rendez-vous |
| `screenshots/pannier.png` | Page panier |

---

## 5. Remise et validation

- **Mode de validation :** démonstration sur PC durant la dernière séance du module.
- **Travail individuel :** présentation de l'ensemble du site (les 4 pages).

---

## 6. Gestion de version (NB du cahier des charges)

> *« L'utilisation de git pour vos commit est obligatoire pour chaque personne. »*

Le projet est versionné avec **Git** et hébergé sur GitHub :

- **Dépôt distant :** `github.com/j6r-t/HTML-css-BOOSTRAP`
- **Branche principale :** `main`
- L'historique des commits suit l'avancement du projet.
