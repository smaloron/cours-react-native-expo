Voici le contenu complet et détaillé du **Module 10**.

---

# Module 10 : Configuration Native Avancée (Config Plugins)

Bonjour les alchimistes ! 🧪

Nous revenons au concept clé du Module 1 : le **CNG** (Continuous Native Generation).
Dans le module précédent, nous avons utilisé des capteurs. Mais parfois, pour que ces capteurs fonctionnent (ou pour publier sur le Store), il ne suffit pas de demander la permission dans le code JavaScript. Il faut que l'application déclare ses intentions "sur son passeport".

Sur Android, ce passeport s'appelle `AndroidManifest.xml`.
Sur iOS, il s'appelle `Info.plist`.

Le problème : avec Expo, ces fichiers n'existent pas (ils sont générés). Alors, comment ajouter une ligne dans un fichier qui n'existe pas encore ?
Réponse : Les **Config Plugins**.

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :
*   Modifier la configuration native profonde via `app.json` sans jamais toucher au code Java/Swift.
*   Ajouter des permissions système spécifiques (Camera, Audio, Bluetooth).
*   Comprendre le mécanisme d'injection de code lors du `prebuild`.
*   Vérifier le résultat dans le dossier `android/` généré.

---

## 1. Ajouter une Permission via `app.json`

### Introduction
Supposons que vous vouliez enregistrer de l'audio.
1.  Dans le code JS, vous demandez la permission (comme vu au Module 9).
2.  Mais Android exige que cette capacité soit déclarée dans le Manifeste lors de l'installation.

Si vous oubliez l'étape 2, votre application plantera immédiatement en disant : *"Missing permission RECORD_AUDIO in AndroidManifest"*.

### La méthode simple
Pour les permissions standards, Expo propose un raccourci direct dans `app.json` sous la clé `android.permissions`.

```json
{
  "expo": {
    "android": {
      "package": "com.monentreprise.monapp",
      "permissions": [
        "ACCESS_COARSE_LOCATION",
        "ACCESS_FINE_LOCATION",
        "RECORD_AUDIO",
        "CAMERA"
      ]
    },
    "ios": {
      "infoPlist": {
        "NSCameraUsageDescription": "Cette app a besoin de la caméra pour scanner des codes barres."
      }
    }
  }
}
```

<note>
    <strong>iOS vs Android :</strong>
    Sur Android, on liste les permissions techniques.
    Sur iOS, on doit fournir une phrase explicative (Description) qui s'affichera dans la pop-up de demande. Si cette phrase manque, Apple rejette l'app.
</note>

---

## 2. Les Config Plugins (L'injection de code)

### Introduction {id="introduction_1"}
Parfois, ajouter une permission ne suffit pas.
Imaginez que vous installiez le SDK Facebook. Il faut ajouter des méta-données, modifier les couleurs de l'UI système, et ajouter des scripts Gradle. `app.json` ne peut pas tout prévoir.

Un **Config Plugin** est une petite fonction JavaScript qui s'exécute **pendant** la commande `npx expo prebuild`. Elle reçoit la configuration, modifie les fichiers XML/Gradle/Plist en mémoire, et écrit le résultat.

### Syntaxe
Dans `app.json`, tableau `plugins` :

```json
{
  "expo": {
    "plugins": [
      [
        "expo-camera",
        {
          "cameraPermission": "Nous avons besoin de la caméra pour..."
        }
      ],
      "expo-localization"
    ]
  }
}
```

### Diagramme de fonctionnement

```plantuml
@startuml
skinparam stateMessageAlign center

state "app.json" as Config
state "Plugin (ex: expo-camera)" as Plugin
state "Commande Prebuild" as Prebuild

state "Fichiers Natifs Générés" as Native {
    state "AndroidManifest.xml" as Manifest
    state "Info.plist" as Plist
}

Config --> Prebuild : Fournit la config
Plugin --> Prebuild : Fournit la logique de modification

Prebuild --> Manifest : Injecte <uses-permission... />
Prebuild --> Plist : Injecte <key>NSCameraUsage...</key>

note right of Native : Ce sont ces fichiers que le téléphone lit.
@enduml
```

---

## TP Guidé : L'Inspecteur de Manifeste

Nous allons ajouter une permission, générer le projet natif, et aller vérifier de nos propres yeux que la magie a opéré.

**Objectif :** Ajouter la permission d'accès à l'état du réseau (`ACCESS_NETWORK_STATE`) et vérifier sa présence dans le XML.

### Étape 1 : Modification de la recette
Ouvrez `app.json`.
Ajoutez (ou modifiez) la section `android`.

```json
"android": {
  "package": "com.cda.testconfig",
  "permissions": [
    "ACCESS_NETWORK_STATE",
    "INTERNET"
  ]
}
```

### Étape 2 : Le Prebuild
Ouvrez votre terminal. Lancez la commande qui transforme le JSON en Code Natif.
```bash
npx expo prebuild --platform android
```
*(Si on vous demande le nom du package, validez celui proposé).*

### Étape 3 : L'Inspection
Cette commande a créé un dossier `android/` à la racine de votre projet.
Ouvrez le fichier suivant dans VS Code :
`android/app/src/main/AndroidManifest.xml`

Cherchez les lignes `<uses-permission ... />`.

### Correction TP
{collapsible="true"}
> Vous devriez voir ceci vers le haut du fichier XML :
>
> ```xml
> <manifest xmlns:android="http://schemas.android.com/apk/res/android">
>   <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
>   <uses-permission android:name="android.permission.INTERNET"/>
>   <!-- D'autres permissions par défaut peuvent être là -->
>   ...
> </manifest>
> ```
>
> **Conclusion :** Vous avez modifié du code Android natif sans écrire une seule ligne de XML ou de Java. Si vous supprimez le dossier `android` et relancez la commande, le résultat sera le même. C'est la puissance du CNG.

---

## 3. Cas Avancé : Créer son propre Plugin (Théorie)

*Ceci est pour votre culture générale, nous ne le coderons pas.*

Si vous avez besoin de faire une modification native très spécifique (ex: Changer la couleur de la LED de notification par défaut dans un fichier de ressource `colors.xml`), vous pouvez écrire votre propre plugin dans un fichier `withLedColor.js`.

```javascript
const { withAndroidColors } = require('@expo/config-plugins');

const withLedColor = (config) => {
  return withAndroidColors(config, async (config) => {
    // Logique pour injecter <color name="notif_led">#FF0000</color>
    return config;
  });
};

module.exports = withLedColor;
```
Et vous l'ajoutez dans `app.json` : `plugins: ["./withLedColor"]`.
C'est ainsi que l'écosystème Expo est extensible à l'infini.

---

## Auto-évaluation

### QCM

**1. Pourquoi ne doit-on pas modifier directement le fichier `AndroidManifest.xml` dans le dossier `android/` ?**
1.  C'est techniquement impossible, le fichier est verrouillé.
2.  Parce que dans le paradigme CNG, le dossier `android/` est considéré comme un artefact temporaire (généré). À la prochaine mise à jour ou prebuild, vos modifications manuelles seront écrasées.
3.  Parce que Google l'interdit.

**2. Quelle est la différence entre déclarer une permission dans `app.json` et la demander via `requestPermissionsAsync` dans le code JS ?**
1.  `app.json` installe la capacité sur le téléphone (Déclaration). `requestPermissionsAsync` demande l'accord de l'utilisateur au moment de l'utilisation (Consentement).
2.  C'est la même chose, c'est juste deux manières de faire.
3.  `app.json` est pour iOS, `requestPermissionsAsync` est pour Android.

**3. À quoi sert la commande `npx expo prebuild` ?**
1.  À compiler l'application pour le Store.
2.  À générer les dossiers natifs (`android` / `ios`) à partir de la configuration `app.json` et des plugins.
3.  À nettoyer le cache npm.

### Questions Ouvertes

**4. Si j'installe une librairie comme `expo-camera`, dois-je modifier manuellement `app.json` pour ajouter le plugin ?**

**5. Citez un exemple où un "Config Plugin" est indispensable.**

### Correction Auto-évaluation {collapsible="true"}

**Réponses QCM :**

1.  **2** (La configuration est la source de vérité, pas le code généré).
2.  **1** (L'un est statique/système, l'autre est dynamique/juridique).
3.  **2** (C'est le moteur de génération du CNG).

**Réponses Questions Ouvertes :**

4.  Généralement **non**. Les librairies Expo modernes (depuis le SDK 48+) sont "autolinking". Cependant, si vous voulez personnaliser le message de permission sur iOS ou changer des réglages par défaut, vous **devez** l'ajouter dans la section `plugins` avec vos options personnalisées.
5.  Exemple : Intégrer **Firebase Cloud Messaging**. Il faut modifier le `google-services.json`, modifier le `build.gradle` racine pour ajouter le classpath google, et modifier le `build.gradle` de l'app pour appliquer le plugin. Faire ça à la main est source d'erreur. Le plugin `@react-native-firebase/app` fait tout cela automatiquement.

---

## Conclusion

Vous maîtrisez maintenant l'art de "parler au système" sans "toucher au système".
C'est une compétence d'architecte mobile. Au lieu de bidouiller des fichiers XML obscurs, vous maintenez une configuration propre et lisible.

Dans le prochain module, nous allons aborder un sujet crucial pour la sécurité de vos utilisateurs : **Le Stockage Sécurisé**. Où cacher le token de connexion pour qu'il ne soit pas volé ?
Rendez-vous au **Module 11 : Stockage Sécurisé**.