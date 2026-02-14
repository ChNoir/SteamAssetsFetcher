# Steam Assets Fetcher

Script Node.js permettant de télécharger automatiquement les principaux assets publics d’une application Steam à partir de son **AppID**.

Il interroge directement le CDN officiel :

```
https://cdn.cloudflare.steamstatic.com/steam/apps/<AppID>/
```

et teste une liste complète de chemins connus pour récupérer logos, capsules, headers, backgrounds, etc.

Pour récupérer l'identifiant du jeu que vous voulez récupérer les assets, vous pouvez le retrouver sur le site web [SteamDB.info](https://steamdb.info/)

---

## 🚀 Fonctionnalités

* Téléchargement automatique des assets publics d’un jeu Steam
* Support d’un large ensemble de formats standards Steam
* Création automatique d’un dossier de sortie par AppID
* Résumé clair des fichiers trouvés / absents
* Script simple, sans dépendances externes

---

## 📦 Prérequis

* Node.js **v18+** (obligatoire pour l’API `fetch` native)

Vérifier votre version :

```bash
node -v
```

---

## 🛠 Installation

Cloner le projet ou copier le fichier :

```bash
git clone <repo>
cd <repo>
```

Aucune dépendance à installer.

---

## ▶️ Utilisation

```bash
npm run start -- <AppID>
```

### Exemple

```bash
npm run start -- 730
```

---

## 📁 Structure de sortie

Les fichiers téléchargés sont enregistrés dans :

```
output/<AppID>/
```

Exemple :

```
output/730/header.jpg
output/730/capsule_467x181.jpg
output/730/library_hero.jpg
```

Les dossiers sont créés automatiquement si inexistants.

---

## 🧠 Assets testés

Le script vérifie les chemins suivants :

### Logos

* logo.png
* logo_small.png
* logo_medium.png
* logo_large.png

### Headers

* header.jpg
* header.png
* header_586x192.jpg

### Capsules

* capsule.png
* capsule_231x87.jpg
* capsule_467x181.jpg
* capsule_184x69.jpg
* capsule_616x353.jpg
* capsule_467x181.png
* capsule_1920x1080.jpg
* hero_capsule.jpg

### Bibliothèque

* library_600x900.jpg
* library_hero.jpg
* library_hero_3840x2160.jpg

### Background

* page_bg_generated.jpg
* page_bg_generated_v6.jpg
* page_bg_generated_v6.png

### Divers

* box.jpg
* box.png
* glyph.png
* icon.png
* icon.jpg

---

## ⚙️ Fonctionnement interne

Le script :

1. Lit l’`AppID` depuis les arguments CLI.
2. Construit l’URL CDN de base.
3. Teste chaque chemin défini dans `POSSIBLE_PATHS`.
4. Télécharge les fichiers retournant un HTTP `200`.
5. Génère un résumé :

```
Résultat :
  Trouvés : X
  Absents : Y
```
---

## ⚠️ Limitations

* Télécharge uniquement les assets publics
* Ne gère pas :

  * Les screenshots
  * Les trailers
  * Les assets spécifiques aux DLC
  * Les endpoints API Steam protégés

---

## 🧾 Licence

Projet libre d’utilisation.
Aucune affiliation officielle avec Valve Corporation ou Steam.



