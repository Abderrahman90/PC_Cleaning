<div align="center">

# 🧹 PcClean

**Un petit nettoyeur de PC pour Windows, développé en C# / WPF**

Analyse et supprime les fichiers temporaires, affiche les actualités du projet et vérifie les mises à jour.

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-12-239120?logo=csharp&logoColor=white)
![WPF](https://img.shields.io/badge/UI-WPF-0C54C2)
![Windows](https://img.shields.io/badge/OS-Windows-0078D6?logo=windows&logoColor=white)
![Status](https://img.shields.io/badge/statut-en%20d%C3%A9veloppement-orange)

</div>

---

## 📖 Sommaire

- [Aperçu](#-aperçu)
- [Fonctionnalités](#-fonctionnalités)
- [Stack technique](#-stack-technique)
- [Prérequis](#-prérequis)
- [Installation et lancement](#-installation-et-lancement)
- [Configuration du serveur local (WAMP)](#-configuration-du-serveur-local-wamp)
- [Structure du projet](#-structure-du-projet)
- [Comment ça marche](#-comment-ça-marche)
- [Ce que j'ai appris](#-ce-que-jai-appris)
- [Roadmap](#-roadmap)
- [Auteur](#-auteur)

---

## 👀 Aperçu

PcClean est une application de bureau avec une interface simple en tuiles :

```
┌──────────────────────────────────────────────────────────────┐
│  Analyse du PC nécessaire                       [ ANALYSER ] │
│  Espace à nettoyer : ??? Mb                                  │
│  Dernière analyse  : Jamais                                  │
├─────────────────────────────┬────────────────────────────────┤
│          🧹                 │            🕘                  │
│        NETTOYER             │         HISTORIQUE             │
├─────────────────────────────┼────────────────────────────────┤
│          🔄                 │            🌐                  │
│       MISE À JOUR           │          SITE WEB              │
├─────────────────────────────┴────────────────────────────────┤
│                  Copyright 2026 - Abde                       │
│  ▌ Bandeau d'actualités (récupéré depuis le serveur)        │
└──────────────────────────────────────────────────────────────┘
```

> 💡 Astuce : ajoutez une capture d'écran dans `docs/screenshot.png` et remplacez ce schéma par `![PcClean](docs/screenshot.png)`.

---

## ✨ Fonctionnalités

| Bouton | Ce qu'il fait | État |
|---|---|---|
| **ANALYSER** | Calcule la taille de `C:\Windows\Temp` et du dossier temporaire de l'utilisateur (`%TEMP%`), affiche l'espace récupérable en Mo et la date de la dernière analyse | ✅ |
| **NETTOYER** | Supprime les fichiers et sous-dossiers des deux dossiers temporaires. Les fichiers verrouillés par Windows ou un autre programme sont ignorés sans bloquer le reste | ✅ |
| **MISE À JOUR** | Compare la version locale (`1.0.0`) avec celle publiée sur le serveur et propose la mise à jour si elles diffèrent | ✅ |
| **SITE WEB** | Ouvre le navigateur par défaut sur [touslesdrivers.com](https://www.touslesdrivers.com/?v_page=29) pour mettre à jour ses pilotes | ✅ |
| **HISTORIQUE** | Historique des nettoyages | 🚧 à venir |
| **Bandeau d'actualités** | Au démarrage, télécharge un message depuis le serveur et l'affiche en bas de la fenêtre, avec un message clair si le serveur ne répond pas | ✅ |

L'application gère les erreurs réseau : si le serveur WAMP est éteint, l'utilisateur voit un message explicite au lieu d'un plantage.

---

## 🛠 Stack technique

- **Langage** : C#
- **Framework** : .NET 8 (`net8.0-windows`)
- **Interface** : WPF (XAML)
- **Réseau** : `HttpClient` en `async` / `await`
- **Fichiers** : `System.IO` (`DirectoryInfo`, `FileInfo`)
- **Serveur de test** : WAMP (Apache en local)
- **IDE** : Visual Studio 2022

---

## 📋 Prérequis

- Windows 10 ou 11
- [SDK .NET 8](https://dotnet.microsoft.com/download/dotnet/8.0)
- Visual Studio 2022 avec la charge de travail **Développement .NET Desktop** (recommandé)
- [WAMP](https://www.wampserver.com/) (facultatif, pour les actualités et les mises à jour)
- **Droits administrateur** : l'application les demande au lancement (voir [plus bas](#pourquoi-les-droits-administrateur-))

---

## 🚀 Installation et lancement

```bash
git clone https://github.com/Abderrahman90/PC_Cleaning.git
cd PC_Cleaning/PcClean
```

### Avec Visual Studio

1. Ouvrir `PcClean/PcClean.sln`
2. **Lancer Visual Studio en administrateur** (sinon le débogage refuse de démarrer à cause du manifeste)
3. Appuyer sur `F5`

### En ligne de commande

```bash
dotnet build
dotnet run --project PcClean
```

Windows affichera une fenêtre UAC pour autoriser l'élévation des droits.

---

## 🌐 Configuration du serveur local (WAMP)

Les actualités et la vérification de version sont lues depuis deux fichiers texte servis en local.

1. Démarrer WAMP (icône verte)
2. Créer le dossier `C:\wamp64\www\testWeb\`
3. Y ajouter :

| Fichier | URL utilisée | Contenu attendu |
|---|---|---|
| `actu.txt` | `http://localhost/testWeb/actu.txt` | Le message à afficher dans le bandeau, par ex. `Nouvelle version disponible le 15/12 !` |
| `version.txt` | `http://localhost/testweb/version.txt` | Le numéro de la dernière version, par ex. `1.0.1` |

Comportement selon l'état du serveur :

| Situation | Affichage |
|---|---|
| Serveur OK, fichier rempli | Le contenu du fichier |
| Serveur OK, fichier vide | « Aucune actualité disponible pour le moment » |
| Serveur éteint ou fichier absent | « Service d'actualités indisponible, vérifiez si le serveur WAMP est lancé » |

---

## 📁 Structure du projet

```
PC_Cleaning/
├── README.md
└── PcClean/
    ├── PcClean.sln
    └── PcClean/
        ├── App.xaml / App.xaml.cs    # Point d'entrée de l'application
        ├── MainWindow.xaml           # Interface (tuiles, header, footer, bandeau)
        ├── MainWindow.xaml.cs        # Toute la logique : analyse, nettoyage, HTTP
        ├── app.manifest              # Demande des droits administrateur
        ├── PcClean.csproj            # Projet .NET 8 WPF
        └── *.png                     # Icônes (balai, historique, mise à jour, web)
```

---

## ⚙️ Comment ça marche

### Calcul de la taille d'un dossier

Une méthode récursive additionne la taille des fichiers du dossier, puis rappelle la méthode sur chaque sous-dossier :

```csharp
public long DirSize(DirectoryInfo dir)
{
    return dir.GetFiles().Sum(fi => fi.Length)
         + dir.GetDirectories().Sum(di => DirSize(di));
}
```

### Nettoyage tolérant aux erreurs

Chaque suppression est dans son propre `try/catch` : un fichier utilisé par un autre programme ne bloque pas la suppression des autres.

```csharp
foreach (FileInfo file in di.GetFiles())
{
    try { file.Delete(); }
    catch (Exception ex) { Console.WriteLine(ex.Message); continue; }
}
// puis dir.Delete(true) pour supprimer chaque sous-dossier et son contenu
```

### Pourquoi les droits administrateur ?

Lire `C:\Windows\Temp` sans droits admin lève une exception :

```
System.UnauthorizedAccessException : 'Access to the path 'C:\Windows\Temp' is denied.'
```

La solution a été d'ajouter un `app.manifest` qui demande l'élévation au démarrage :

```xml
<requestedExecutionLevel level="requireAdministrator" uiAccess="false" />
```

### Lancer une tâche async depuis le constructeur

Un constructeur ne peut pas être `async`. Pour charger les actualités au démarrage sans bloquer l'interface, la tâche est lancée volontairement sans être attendue :

```csharp
_ = CheckActuAsync(); // le "discard" indique que l'on n'attend pas le résultat
```

Une version précédente utilisait `CheckActuAsync().ConfigureAwait(true);`, qui ne servait à rien sans `await` : la ligne a été supprimée.

### Ouvrir une URL dans le navigateur

Depuis .NET Core, il faut `UseShellExecute = true` pour que Windows ouvre l'URL avec le navigateur par défaut :

```csharp
Process.Start(new ProcessStartInfo(url) { UseShellExecute = true });
```

L'appel est entouré d'un `try/catch` au cas où aucun navigateur n'est installé.

---

## 🎓 Ce que j'ai appris

Ce projet est un projet d'apprentissage. Il m'a permis de pratiquer :

- **WPF / XAML** : mise en page en `Grid`, `x:Name` pour cibler les éléments depuis le code, gestion des événements `Click`
- **Récursivité** pour parcourir une arborescence de dossiers
- **Gestion des exceptions** : `try/catch` ciblés, du plus précis (`HttpRequestException`) au plus général (`Exception`)
- **Programmation asynchrone** : `async`/`await`, `Task`, le discard `_ =`, et pourquoi `ConfigureAwait` est inutile sans `await`
- **HttpClient** : une seule instance `static readonly` partagée, `EnsureSuccessStatusCode()`
- **Sécurité Windows** : l'UAC et le manifeste d'application
- **UX** : messages d'erreur compréhensibles, bouton désactivé pendant la vérification de version
- **Dates** : `ToShortDateString()` qui respecte le format régional de l'utilisateur
- **Git** : branches `main` / `dev`, `.gitignore` pour `bin/`, `obj/` et `.vs/`

---

## 🗺 Roadmap

- [ ] Page **Historique** : enregistrer la date et l'espace libéré à chaque nettoyage (fichier JSON ou SQLite)
- [ ] Remplacer le chemin absolu de l'image `web.png` dans `MainWindow.xaml` par un chemin relatif (`/web.png`) pour que le projet fonctionne sur un autre PC
- [ ] Lancer l'analyse et le nettoyage en `async` (`Task.Run`) pour ne pas figer la fenêtre sur les gros dossiers
- [ ] Afficher une barre de progression pendant le nettoyage
- [ ] Faire pointer le bouton de mise à jour vers une vraie page de téléchargement (aujourd'hui il ouvre `version.txt`)
- [ ] Lire la version depuis l'assembly au lieu de la valeur en dur `"1.0.0"`
- [ ] Calculer l'espace en Mo avec 1 048 576 octets (1024 × 1024) et afficher les décimales
- [ ] Remplacer `Console.WriteLine` par un vrai fichier de log (la console n'est pas visible dans une application WPF)
- [ ] Ajouter d'autres cibles de nettoyage : corbeille, cache des navigateurs, presse-papiers
- [ ] Passer à une architecture **MVVM**
- [ ] Mettre les URL du serveur dans un fichier de configuration

---

## 👤 Auteur

**Abde** · [@Abderrahman90](https://github.com/Abderrahman90)

> ⚠️ **Avertissement** : ce logiciel supprime des fichiers. Il ne touche qu'aux dossiers temporaires, mais il est fourni tel quel, sans garantie. Utilisez-le en connaissance de cause.
