# TP 1 — Analyse statique d'une application Android

Rapport de travaux pratiques du module **Smartphone Security (Séance 8)** : reverse engineering statique de l'application pédagogique **Atlas** (`edu.lab.atlas`).

- **Réalisé par :** Yassine Aitaouicha
- **Encadré par :** Mr Ahmed Amamou
- **Établissement :** EIDIA, Université Euromed de Fès, Département IT et Cybersécurité
- **Année universitaire :** 2026 – 2027

## Contenu

| Fichier | Description |
|---|---|
| [`Rapport_TP1_Analyse_Statique_Yassine_Aitaouicha.pdf`](Rapport_TP1_Analyse_Statique_Yassine_Aitaouicha.pdf) | Rapport complet (PDF) |
| [`Rapport_TP1_Analyse_Statique_Yassine_Aitaouicha.docx`](Rapport_TP1_Analyse_Statique_Yassine_Aitaouicha.docx) | Rapport complet (Word) |
| [`Captures/`](Captures) | Captures d'écran utilisées comme preuves dans le rapport |

## Étapes couvertes

1. Préparation de l'environnement (ADB, appareil de test, ABI)
2. Empreintes SHA-256 et certificat de signature (`apksigner`)
3. Inspection du conteneur APK (APK Analyzer, inventaire ZIP, manifeste)
4. Reconstruction des règles métier avec JADX (graphes d'appels)
5. Lecture du bytecode Smali avec Apktool (six méthodes, trace de boucle)
6. Analyse JNI / ELF de `liblab.so` avec Ghidra (`nativeScore(x) = 3x + 2`)
7. Comparatif debug / release et effets de R8 (inlining, renommage)
8. Synthèse des constats et exercice autonome (x = 11)

## Outils

Android Studio (APK Analyzer), SDK Build-Tools (`apksigner`), ADB, JADX GUI, Apktool, Ghidra, Visual Studio Code.
