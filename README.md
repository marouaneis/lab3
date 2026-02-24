# Rapport de TP — Application Android : Formulaire & Récapitulatif

**Nom & Prénom :** Marouane Ismaili  
**Groupe :** 3

---

## 1. Objectif du TP

L'objectif de ce travail pratique est de développer une application Android à deux écrans permettant de :

- Saisir des informations personnelles (Nom, Email, Téléphone, Adresse, Ville) via un formulaire
- Naviguer vers un écran de récapitulatif à l'aide d'un **Intent explicite**
- Afficher les données transmises et revenir en arrière via `finish()`

---

## 2. Environnement de développail

| Outil | Version |
|---|---|
| Android Studio | Récente |
| Language | Java |
| Min SDK | API 24 (Android 7.0) |
| Target SDK | API 36 |

---

## 3. Structure du projet
app/src/main/
├── java/com/example/myapplication/
│ ├── MainActivity.java ← Écran 1 : Formulaire
│ └── Screen2Activity.java ← Écran 2 : Récapitulatif
├── res/layout/
│ ├── activity_main.xml ← Layout formulaire
│ └── activity_screen2.xml ← Layout récapitulatif
└── AndroidManifest.xml ← Déclaration des activités

---

## 4. Captures d'écran

### Écran 1 — Formulaire de saisie

<img width="396" height="777" alt="image" src="https://github.com/user-attachments/assets/1bb453fa-5211-4728-a5ce-01daeaeb00d2" />


&nbsp;

### Écran 2 — Récapitulatif

<img width="450" height="788" alt="image" src="https://github.com/user-attachments/assets/51364047-b9e3-407f-a129-333081e524a1" />


&nbsp;

---



