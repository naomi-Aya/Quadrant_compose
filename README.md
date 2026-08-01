# Quadrant Compose 📱

Une application Android développée avec Jetpack Compose dans le cadre du cours *Android Basics with Compose* de Google. L'application affiche un écran divisé en quatre quadrants égaux, chacun présentant une fonction composable de base avec son nom, sa description et une couleur de fond distincte.

---

## 📸 Aperçu

| Structure des Quadrants |
| :---: |
| **Top-Left:** `Text` \| **Top-Right:** `Image` |
| **Bottom-Left:** `Row` \| **Bottom-Right:** `Column` |

---

## 🛠️ Concepts & Fonctionnalités

Dans cet exercice, les concepts suivants de Jetpack Compose ont été mis en œuvre :

* **Layouts de base** : Utilisation de `Column` et `Row` pour organiser l'espace d'affichage.
* **Pondération avec `Modifier.weight()`** : Division exacte de l'écran en 4 zones égales (50% de hauteur et 50% de largeur pour chaque quadrant).
* **Alignement & Arrangement** : Centrage vertical (`Arrangement.Center`) et horizontal (`Alignment.CenterHorizontally`) du contenu au sein de chaque carte.
* **Typographie & Styles** : Application de `FontWeight.Bold` pour les titres et `TextAlign.Justify` pour le corps du texte.
* **Composables réutilisables** : Création de la fonction privée `ComposableInfoCard` pour éviter la répétition de code UI.

---

## 🎨 Ressources & Couleurs

Chaque quadrant utilise une couleur spécifique au format Hexadécimal Material Design :

* **Text composable** : `#EADDFF`
* **Image composable** : `#D0BCFF`
* **Row composable** : `#B69DF8`
* **Column composable** : `#F6EDFF`

---

## 🚀 Configuration & Lancement

1. Clônez ce dépôt ou ouvrez le projet dans **Android Studio**.
2. Assurez-vous d'avoir une version récente d'Android Studio (supportant **Kotlin** et **Jetpack Compose**).
3. Synchronisez le projet avec Gradle.
4. Exécutez l'application sur un émulateur ou un appareil réel (API 21+ requise).
5. Vous pouvez également visualiser directement le composable `ComposeQuadrantAppPreview` dans le volet *Design / Preview* d'Android Studio.
