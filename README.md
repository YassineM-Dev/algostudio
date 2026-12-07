<div align="center">

# AlgoStudio

**IDE d'Algorithmique & Hub de Révision complet pour le Bac Informatique Tunisien**

[![Dernière Version](https://img.shields.io/github/v/release/YassineM-Dev/algostudio?label=Version&color=E50914&style=flat-square)](https://github.com/YassineM-Dev/algostudio/releases/latest)
[![Plateformes](https://img.shields.io/badge/Plateformes-Web_%7C_Windows_%7C_Android_%7C_iOS-1F2937?style=flat-square)](#télécharger-algostudio-web--windows--android--ios)
[![Tests](https://img.shields.io/badge/Tests-59_pass%C3%A9s-10B981?style=flat-square)](#pour-les-développeurs)
[![Sécurité](https://img.shields.io/badge/Sécurité-0_vuln._prod_%7C_SHA--256-059669?style=flat-square)](#sécurité--vérification-dintégrité)
[![Mode](https://img.shields.io/badge/Hors--ligne-100%25_Compatible-2563EB?style=flat-square)](#fonctionnalités-principales)

*Écrivez, exécutez, déboguez et scannez vos algorithmes en pseudocode officiel tunisien — sur PC comme sur téléphone.*

</div>

---

## Télécharger AlgoStudio (Web · Windows · Android · iOS)

Cliquez directement sur l'un des boutons ci-dessous pour utiliser ou télécharger la **dernière version** :

<p align="center">
  <a href="https://yassinem-dev.github.io/algostudio/">
    <img src="https://img.shields.io/badge/Web_App_(PWA)-Lancer_sans_installer-10B981?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Ouvrir AlgoStudio Web App" />
  </a>
  &nbsp;
  <a href="https://github.com/YassineM-Dev/algostudio/releases/latest/download/AlgoStudio-Setup.exe">
    <img src="https://img.shields.io/badge/Windows-Setup_(.exe)_%E2%80%A2_Auto--Update-E50914?style=for-the-badge&logo=windows&logoColor=white" alt="Télécharger AlgoStudio Windows Setup" />
  </a>
  &nbsp;
  <a href="https://github.com/YassineM-Dev/algostudio/releases/latest/download/AlgoStudio-Portable.exe">
    <img src="https://img.shields.io/badge/Windows-Portable_(.exe)-1F2937?style=for-the-badge&logo=windows&logoColor=white" alt="Télécharger AlgoStudio Windows Portable" />
  </a>
  &nbsp;
  <a href="https://github.com/YassineM-Dev/algostudio/releases/latest/download/AlgoStudio-Android.apk">
    <img src="https://img.shields.io/badge/Android-APK_(Cam%C3%A9ra_+_OCR)-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Télécharger AlgoStudio Android APK" />
  </a>
  &nbsp;
  <a href="https://github.com/YassineM-Dev/algostudio/releases/latest/download/AlgoStudio-iOS.ipa">
    <img src="https://img.shields.io/badge/iOS-IPA_(Cam%C3%A9ra_+_OCR)-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Télécharger AlgoStudio iOS IPA" />
  </a>
</p>

| Plateforme | Lien direct (toujours à jour) | Recommandé pour |
| :--- | :--- | :--- |
| **Web / PWA (HTTPS)** *(0 avertissement)* | [**yassinem-dev.github.io/algostudio**](https://yassinem-dev.github.io/algostudio/) | Utilisation immédiate sur **PC, Mac, Android & iPhone** *(Ajouter à l'écran d'accueil)* |
| **Windows — Installateur** *(Recommandé)* | [**AlgoStudio-Setup.exe**](https://github.com/YassineM-Dev/algostudio/releases/latest/download/AlgoStudio-Setup.exe) | Installation utilisateur **sans droits Admin (pas d'UAC)** + **Auto-Update** |
| **Windows — Portable** | [**AlgoStudio-Portable.exe**](https://github.com/YassineM-Dev/algostudio/releases/latest/download/AlgoStudio-Portable.exe) | Lancer sans installer (clé USB, PC lycée) |
| **Android (Caméra + OCR)** | [**AlgoStudio-Android.apk**](https://github.com/YassineM-Dev/algostudio/releases/latest/download/AlgoStudio-Android.apk) | Autoriser *Sources inconnues* puis installer |
| **iOS (Caméra + OCR)** | [**AlgoStudio-iOS.ipa**](https://github.com/YassineM-Dev/algostudio/releases/latest/download/AlgoStudio-iOS.ipa) | Installer via **Sideloadly**, **AltStore**, **SideStore** ou **TrollStore** |
| **Empreintes SHA-256** | [**SHA256SUMS.txt**](https://github.com/YassineM-Dev/algostudio/releases/latest/download/SHA256SUMS.txt) | Vérifier l'intégrité officielle de chaque fichier |

> **Note Windows SmartScreen :** Comme l'application est distribuée gratuitement en open-source sans certificat commercial payant, Windows peut afficher *"Windows a protégé votre ordinateur"* lors des premiers téléchargements : cliquez sur **Informations complémentaires** → **Exécuter quand même**, ou utilisez la [**version Web / PWA**](https://yassinem-dev.github.io/algostudio/) sans aucun téléchargement.

---

## Sécurité & Vérification d'intégrité

AlgoStudio est conçu pour être installé en toute confiance sur des ordinateurs personnels comme sur des postes de lycée :

- **100 % Open-Source & Builds Reproductibles :** Tous les exécutables (`.exe`, `.apk`, `.ipa`) sont compilés automatiquement et publiquement par **GitHub Actions** (`.github/workflows/release.yml`) directement depuis ce dépôt — aucun fichier n'est modifié manuellement.
- **0 vulnérabilité en production :** Vérifié via `npm audit --omit=dev` (aucune télémétrie, aucun tracker, exécution & OCR 100 % locaux sur votre appareil).
- **Windows sans droits Administrateur :** `AlgoStudio-Setup.exe` s'installe dans le dossier utilisateur (`%LOCALAPPDATA%\Programs\AlgoStudio`) sans demander d'élévation UAC et sans embarquer `elevate.exe`.
- **Sandbox Electron durcie :** Isolation complète (`contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`), en-têtes `Content-Security-Policy`, blocage des navigations externes, et permissions restreintes uniquement à la caméra (OCR) et au presse-papiers.
- **Android sécurisé :** Trafic strictement HTTPS (`usesCleartextTraffic="false"`), sauvegardes cloud désactivées (`allowBackup="false"`), et APK vérifié par `apksigner`.
- **Vérification SHA-256 (Windows PowerShell) :**
  ```powershell
  (Get-FileHash .\AlgoStudio-Setup.exe -Algorithm SHA256).Hash.ToLower()
  ```
  Comparez l'empreinte affichée avec [**SHA256SUMS.txt**](https://github.com/YassineM-Dev/algostudio/releases/latest/download/SHA256SUMS.txt).

---

## À propos du projet

**AlgoStudio** est un environnement de développement (IDE) tout-en-un conçu spécialement pour les élèves du **Bac Sciences de l'Informatique (Tunisie)**. Il respecte strictement la **convention officielle tunisienne d'algorithmique** (sans bloc `Variables` en tête, sous-programmes après `Fin`, passage par référence `@`) et réunit dans une seule application l'éditeur exécutable, le débogueur TDO/Trace, la numérisation photo par OCR, les résumés de cours, les modules usuels et les annales officielles du Bac.

---

## Fonctionnalités principales

- **Interpréteur & Débogueur Bac Tunisien**
  - Exécution en temps réel du pseudocode (`Algorithme ... Début ... Fin`), gestion de `Lire(...)` interactif, tableaux, matrices, enregistrements, récursivité et passage par référence (`@`).
  - Génération automatique du **TDO** (*Objet | Type / Nature | Valeur*) et de la **Trace d'exécution** ligne par ligne.
- **Éditeur intelligent (PC & Mobile responsive)**
  - Multi-onglets (`.algo`), coloration syntaxique dédiée, formatage automatique (`Shift+Alt+F`), **Mode Clair / Mode Sombre**.
  - Barre rapide de symboles (`←`, `≠`, `≤`, `≥`, `@`, `À`, `É`), conversion automatique (`<-` → `←`, `<=` → `≤`, `>=` → `≥`, `!=` → `≠`) et bouton pour activer/désactiver l'**auto-complétion**.
  - Interface mobile adaptée (barre de navigation inférieure, bascule plein écran **Éditeur / Console**, barre de symboles tactile).
- **Caméra & Photo → Code (OCR hors-ligne)**
  - Photographiez un algorithme sur cahier/feuille ou importez une capture (`Ctrl+V` / Galerie) pour le convertir automatiquement en pseudocode exécutable **sans connexion Internet** (nettoyage automatique des symboles et mots-clés français + mode IA Vision optionnel pour l'écriture manuscrite difficile).
- **Hub de Révision Bac Informatique** *(protégé par mot de passe, déverrouillable en 1 clic)*
  - **Résumés :** les **12 chapitres** du *Guide Complet d'Algorithmique* + accès direct au PDF intégré.
  - **Modules :** **27 modules standards** (tris, recherches, arithmétique, chaînes, tableaux, matrices, récursivité) prêts à tester dans l'IDE.
  - **Sujets Bac (2008–2026) :** archive **100 % Algorithmique & Programmation** (Théorique Principale + Contrôle, Pratique, Énoncés & Corrigés PDF directs).
- **Mises à jour automatiques (Windows)**
  - Les utilisateurs de `AlgoStudio-Setup.exe` reçoivent automatiquement chaque nouvelle version au démarrage ou via **Fichier → Mises à jour**.

---

## Stack technique

- **Interface & Éditeur :** React 19, TypeScript, Tailwind CSS v4, Vite 6, Monaco Editor, Lucide Icons
- **Moteur Algorithmique :** Lexer, Parser, Interpréteur asynchrone et Formateur sur mesure (`src/engine/`)
- **OCR Hors-ligne :** Tesseract.js (modèle LSTM français embarqué) + prétraitement Canvas adaptatif
- **Packaging Multi-plateforme :** Electron + `electron-updater` (Windows), Capacitor 8 + `@capacitor/camera` (Android & iOS), CI/CD GitHub Actions

---

## Pour les développeurs

### Commandes principales

```bash
npm install          # Installer les dépendances
npm run dev          # Lancer en mode développement (http://localhost:5173)
npm test             # Lancer les 59 tests automatisés (Vitest)
npm run build        # Compiler la version web (dist/)
npm run clean        # Nettoyer dist/ et release/
npm run build:exe    # Compiler les exécutables Windows localement (release/)
npx cap sync         # Synchroniser dist/ vers Android & iOS
```

### Publier une nouvelle version (Windows + Android + iOS en automatique)

1. Incrémentez `"version"` dans `package.json`, `android/app/build.gradle` et `ios/App/App.xcodeproj/project.pbxproj`.
2. Créez et poussez un nouveau tag :
   ```bash
   git add .
   git commit -m "Release v1.8.3"
   git tag v1.8.3
   git push origin main --tags
   ```
3. **GitHub Actions** (`.github/workflows/release.yml`) exécute les tests puis compile en parallèle **Windows (`.exe`)**, **Android (`.apk`)** et **iOS (`.ipa`)**, et publie une release publique unique.

---

<div align="center">
  <sub>© 2026 Developed by <a href="https://github.com/YassineM-Dev">Yassine</a></sub>
</div>
