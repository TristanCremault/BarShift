<p align="center">
  <img src="docs/img/logo-card.png" width="300" alt="BarShift">
</p>

<p align="center"><b>Une barre des tâches Windows pour chaque moment : travail, jeux, code.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/prix-gratuit-brightgreen" alt="Gratuit">
  <a href="https://github.com/TristanCremault/BarShift/releases/latest"><img src="https://img.shields.io/github/v/release/TristanCremault/BarShift?label=version&color=3b82f6" alt="Dernière version"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-4cc2ff" alt="Windows 10 et 11">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-green" alt="Licence MIT"></a>
</p>

<p align="center">
  <a href="https://github.com/TristanCremault/BarShift/releases/latest/download/BarShift-Setup.exe"><b>⬇ Télécharger</b></a>
  &nbsp;·&nbsp;
  <a href="https://tristancremault.github.io/BarShift/"><b>🌐 Site web</b></a>
</p>

### Professionnel

<img src="docs/img/pro.jpg" width="900" alt="BarShift, profil Professionnel">

### Jeux

<img src="docs/img/jeux.jpg" width="900" alt="BarShift, profil Jeux">

### Code

<img src="docs/img/code.jpg" width="900" alt="BarShift, profil Code">

## ⚙️ Paramètres

<p><img src="docs/img/parametres.jpg" width="440" alt="Paramètres de BarShift"> <img src="docs/img/applications.jpg" width="440" alt="Choix des applications"></p>

## ✨ Fonctionnalités

| | |
|---|---|
| 🎨 **Profils** | Une barre par activité, avec ses applications, sa couleur et son raccourci |
| 🪟 **Aperçu au survol** | Miniatures en direct, clic pour aller à la fenêtre |
| 🖥️ **Plusieurs écrans** | Une barre sur chaque écran |
| 🎮 **Plein écran** | La barre se cache pendant un jeu ou une vidéo (option) |
| 🌐 **Profils de navigateur** | Clic droit sur Chrome, Edge ou Brave |
| 🔁 **Remplace la barre Windows** | Masque la barre d'origine, avec les éléments de ton choix |

## ⌨️ Raccourcis par défaut

| Raccourci | Action |
|---|---|
| `Ctrl+Alt+1` … `9` | Aller à la barre 1 à 9 |
| `Ctrl+Alt+N` | Barre suivante |
| `Ctrl+Alt+P` | Barre précédente |

## 📦 Installation

Télécharge [`BarShift-Setup.exe`](https://github.com/TristanCremault/BarShift/releases/latest/download/BarShift-Setup.exe) et lance-le (Windows 10/11, 64 bits).

Pour simplement fermer BarShift, clique sur la barre puis appuie sur `Échap`. Pour l'enlever, désinstalle l'application.

<details>
<summary><b>Windows affiche « Windows a protégé votre ordinateur » ?</b></summary>

Le filtre SmartScreen affiche ce message pour les programmes récents qui ne sont pas signés par un certificat payant. Le code est public dans ce dépôt.

1. Clique sur **Informations complémentaires**
2. Clique sur **Exécuter quand même**

Si ton antivirus met le fichier en quarantaine, il s'agit d'un faux positif : BarShift masque la barre des tâches et surveille les fenêtres, ce qui ressemble au comportement de certains logiciels malveillants. Tu peux aussi compiler BarShift toi-même.
</details>

<details>
<summary><b>Compiler soi-même</b></summary>

Il faut le [SDK .NET 10](https://dotnet.microsoft.com/download/dotnet/10.0).

```
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publish
```

L'installeur se fabrique ensuite avec [Inno Setup](https://jrsoftware.org/isdl.php) en ouvrant `installer/BarShift.iss`.
</details>

## 🔒 Confidentialité

BarShift ne collecte aucune donnée personnelle et n'envoie rien sur Internet. Les réglages restent dans `%APPDATA%\BarShift`.

## 📄 Licence

BarShift est gratuit et open source, sous licence [MIT](LICENSE).

Un projet de Tristan Cremault.
