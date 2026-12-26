<div align="center">

# Android Reverse Engineering · TP1

Static analysis of a small Android app: fingerprints, APK container, decompiled Java, Smali bytecode, JNI native code and the effects of R8.

![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![JADX](https://img.shields.io/badge/JADX-30363D?style=flat-square)
![Apktool](https://img.shields.io/badge/Apktool_·_Smali-30363D?style=flat-square)
![Ghidra](https://img.shields.io/badge/Ghidra-30363D?style=flat-square)

<sub>Lab report · Smartphone Security · EIDIA, Euro-Mediterranean University of Fes · December 2026</sub>

[Steps](#steps) &nbsp;·&nbsp; [Findings](#findings) &nbsp;·&nbsp; [Screenshots](#screenshots) &nbsp;·&nbsp; [Full report](Rapport.pdf)

</div>

## Overview

The target is **Atlas** (`edu.lab.atlas`), a teaching app that takes an integer and shows a set of computed values, one of them coming from a native C++ library. The goal was to rebuild how it works from the APK alone, then check every hypothesis against the value shown on the device. The [report](Rapport.pdf) (in French, 15 pages) documents every step with screenshots.

## Steps

| Step | Tool | What was done |
|---|---|---|
| Setup | ADB | Checked the test device: API 34, `arm64-v8a` ABI |
| Fingerprints | `Get-FileHash`, `apksigner` | SHA-256 of the debug and release APKs, signing certificate (Android Debug, APK Signature Scheme v2) |
| Container | APK Analyzer | Inventory of DEX files, resources, `assets/config.txt` and `liblab.so` for four ABIs; exported components in the manifest |
| Business rules | JADX | Followed the Calculate button to `Rules` and `NativeBridge`, drew the call graphs |
| Bytecode | Apktool | Read six `Rules` methods in Smali, traced the `total(4)` loop register by register |
| Native code | Ghidra | Found `Java_edu_lab_atlas_NativeBridge_nativeScore` in the x86 `liblab.so` and read its formula |
| R8 | JADX | Compared debug and release: `Rules` is inlined into `MainActivity`, lambdas and fields are renamed |

## Findings

| Method | Rebuilt formula | x = 10 (observed on device) |
|---|---|---|
| `score(x)` | 2x + 3 | 23 |
| `band(x)` | `x < 10 ? "LOW" : "HIGH"` | HIGH |
| `total(x)` | 1 + 2 + … + x | 55 |
| `nativeScore(x)` (C++, JNI) | 3x + 2 | 32 |
| `flow(x)` | `nativeScore(score(x))` | 71 |
| `score(x, 7)` | score(x) + 7 | 30 |
| `combine(x, 3)` | score(x) + 3 | 26 |

- Every value predicted from the rebuilt model matches what the device shows for x = 10.
- Only `MainActivity` is exported, because it carries the launcher intent filter; `DetailActivity` stays private.
- In the release build R8 removes the `Rules` class by inlining its code, but the formulas are unchanged: a missing name does not mean a missing feature.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/app-result-x10.png" alt="App result for x = 10" /><p align="center"><b>App output for x = 10, next to the manifest</b></p></td>
    <td width="50%"><img src="docs/screenshots/apksigner-certificate.png" alt="apksigner output" /><p align="center"><b>Signing certificate with apksigner</b></p></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/apk-analyzer.png" alt="APK Analyzer" /><p align="center"><b>APK structure in APK Analyzer</b></p></td>
    <td><img src="docs/screenshots/jadx-mainactivity.png" alt="JADX MainActivity" /><p align="center"><b>Calculate button handler in JADX</b></p></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/jadx-call-graph.png" alt="JADX call graph" /><p align="center"><b>Call graph of the Calculate handler</b></p></td>
    <td><img src="docs/screenshots/smali-total-loop.png" alt="Smali total loop" /><p align="center"><b>The <code>total</code> loop in Smali</b></p></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/ghidra-native-score.png" alt="Ghidra nativeScore" /><p align="center"><b>JNI function in Ghidra: <code>return x * 3 + 2</code></b></p></td>
    <td><img src="docs/screenshots/jadx-release-r8.png" alt="JADX release build" /><p align="center"><b>Release build: <code>Rules</code> inlined by R8</b></p></td>
  </tr>
</table>

## Author

Yassine Aitaouicha

---

<div align="center"><sub>Part of <a href="https://github.com/creepout777">Yassine Aitaouicha's projects</a></sub></div>
