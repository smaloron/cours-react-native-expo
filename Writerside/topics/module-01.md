# Module 1 : Le Paradigme CNG (Continuous Native Generation)

Dans le module précédent, nous avons vu que React Native permet de piloter du natif avec du JavaScript.

Nous allons désormais aborder une révolution dans la manière de gérer des projets mobiles : le **CNG** ou *Continuous
Native Generation*.

C'est un terme un peu barbare pour dire quelque chose de très simple : **"Ne touchez pas aux dossiers natifs, laissez
les robots le faire pour vous."**

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Comprendre pourquoi les dossiers `android` et `ios` ne devraient pas être dans votre Git.
* Expliquer le concept de "Prebuild" (Génération à la volée).
* Lire et modifier un fichier `app.json` pour impacter la configuration native.
* Comprendre comment les "Config Plugins" remplacent l'édition manuelle de fichiers XML/Gradle.

---

## 1. Le Problème de l'Ancien Monde (Bare Workflow)

### Introduction : L'analogie du Gâteau

Imaginez que vous achetez un gâteau tout fait au supermarché (c'est votre dossier `android` généré au début du projet).
Le client goûte et dit : "Je veux plus de pépites de chocolat à l'intérieur".
Comme le gâteau est déjà cuit, vous devez l'ouvrir chirurgicalement, essayer d'insérer des pépites sans tout casser, et
refermer. C'est sale, risqué, et si le client veut changer la forme du gâteau le lendemain, vous devez tout recommencer.

C'est ça, le **Bare Workflow** (l'ancienne méthode). Vous aviez le code source natif dans votre projet, et vous deviez
le bidouiller manuellement (`AndroidManifest.xml`, `build.gradle`, `Info.plist`).

### Théorie : Pourquoi c'est dangereux ?

1. **Dette technique :** Mettre à jour React Native impliquait de modifier manuellement des dizaines de fichiers natifs
   pour suivre les mises à jour de Google/Apple.
2. **Conflits Git :** Si deux développeurs touchent à la configuration native, les conflits de fusion (merge conflicts)
   dans les fichiers `.pbxproj` (iOS) sont illisibles pour un humain.
3. **Works on my machine :** Le projet marche sur le PC de Bob mais pas sur le Mac d'Alice à cause d'une version mineure
   de Gradle.

### Cas d'utilisation

Dans l'ancien temps, pour ajouter une simple icône d'application, il fallait générer 15 fichiers images de tailles
différentes et les placer manuellement dans 5 dossiers différents de l'arborescence Android.

---

## 2. La Solution : CNG et Prebuild

### Introduction : La Recette plutôt que le Gâteau

Avec le **CNG**, vous ne stockez plus le gâteau. Vous stockez la **recette** (`app.json` + Code JS).
Quand vous voulez lancer l'app, vous donnez la recette à une machine (Expo Prebuild) qui cuisine un gâteau frais,
parfait, en quelques secondes.
Si le client veut plus de chocolat ? Vous changez une ligne dans la recette (`app.json`), vous jetez l'ancien gâteau, et
la machine en refait un nouveau instantanément.

### Théorie : Infrastructure as Code

Le concept clé est : **Les dossiers `android` et `ios` sont des artefacts de build.** Ils sont jetables.
Tout comme vous ne commitez pas le dossier `node_modules` (il est généré depuis `package.json`), vous ne commitez pas le
dossier `android` (il est généré depuis `app.json`).

<note>
    <strong>La règle d'or du CNG :</strong>
    Si vous modifiez manuellement un fichier dans le dossier <code>android/</code>, vos changements seront écrasés à la prochaine régénération. Tout doit passer par la configuration.
</note>

### Diagramme de flux CNG

```plantuml
@startuml
skinparam stateMessageAlign center

state "Vos fichiers sources (Git)" as Source {
    state "app.json\n(Configuration)" as Config
    state "App.js\n(Code React)" as Code
    state "assets/\n(Images)" as Assets
}

state "Commande Prebuild\n(npx expo prebuild)" as Prebuild

state "Dossiers Générés (Jetables)" as Generated {
    state "android/\n(Projet Android Studio)" as Android
    state "ios/\n(Projet Xcode)" as IOS
}

Config --> Prebuild
Code --> Prebuild
Assets --> Prebuild

Prebuild --> Android : Génère le Manifest,\nGradle, Icones...
Prebuild --> IOS : Génère Info.plist,\nPodfile, Icones...

note right of Generated : Ces dossiers sont ignorés par Git\n(.gitignore)
@enduml
```

### Exercice 1 : Gitignore

Voici une liste de fichiers/dossiers. Lesquels doivent être dans votre dépôt Git (Source de vérité) et lesquels doivent
être ignorés (Générés) dans une approche CNG ?

1. `App.js`
2. `android/`
3. `node_modules/`
4. `app.json`
5. `ios/`
6. `package.json`

### Correction exercice 1

{collapsible="true"}
> **À garder dans Git (Source) :**
> *
1. `App.js` (Votre code)
> *
4. `app.json` (Votre recette native)
> *
6. `package.json` (Vos dépendances)
>
> **À ignorer (Généré / Jetable) :**
> *
2. `android/` (Généré par Prebuild)
> *
3. `node_modules/` (Généré par npm/yarn install)
> *
5. `ios/` (Généré par Prebuild)

---

## 3. Config Plugins : Modifier le natif sans le toucher

### Introduction

Vous allez me dire : *"C'est bien beau, mais si j'ai besoin d'ajouter une permission Caméra spécifique dans le fichier
AndroidManifest.xml ? Je ne peux plus l'éditer ?"*

C'est là qu'interviennent les **Config Plugins**. Ce sont des petits scripts (des mods) que vous ajoutez dans
`app.json`. Lors du Prebuild, Expo exécute ces scripts pour injecter ce qu'il faut, là où il faut.

### Exemple concret

Pour avoir accès à la caméra, au lieu d'ouvrir `AndroidManifest.xml` et d'ajouter
`<uses-permission android:name="android.permission.CAMERA"/>`, vous écrivez ceci dans `app.json` :

```json
{
  "expo": {
    "plugins": [
      [
        "expo-camera",
        {
          "cameraPermission": "Allow $(PRODUCT_NAME) to access your camera"
        }
      ]
    ]
  }
}
```

Lors de la commande `npx expo prebuild`, le plugin `expo-camera` va :

1. Lire cette config.
2. Ouvrir le `AndroidManifest.xml` généré.
3. Injecter la ligne de permission.
4. Sauvegarder.

### Théorie

Un **Config Plugin** est une fonction JavaScript qui prend la configuration Expo en entrée et renvoie une configuration
modifiée. C'est un système de middleware pour la génération de projet natif.

### Exercice 2 : L'analyste de config

Voici un extrait d'un fichier `app.json`. Décrivez ce qui va se passer dans l'application native générée.

```json
{
  "expo": {
    "name": "MonAppCool",
    "slug": "mon-app-cool",
    "version": "1.0.0",
    "orientation": "portrait",
    "android": {
      "package": "com.monentreprise.monapp",
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#FFFFFF"
      }
    }
  }
}
```

### Correction exercice 2

{collapsible="true"}
> Lors du prebuild :
> 1. **Nom de l'app :** L'application installée sur le téléphone s'appellera "MonAppCool".
> 2. **Verrouillage :** L'application sera bloquée en mode "Portrait" (si vous tournez le téléphone, l'app ne tourne
     pas).
> 3. **Identifiant Unique :** Le Play Store reconnaîtra l'application sous l'ID unique `com.monentreprise.monapp` (c'est
     crucial, c'est comme le numéro de sécu de l'app).
> 4. **Icône :** Le système de build va générer les icônes rondes, carrées, etc., à partir de l'image
     `./assets/adaptive-icon.png` et mettre un fond blanc.

---

## TP Guidé : Configurer une application "Pro"

Nous n'avons pas encore créé de projet (ce sera au prochain module), mais nous allons apprendre à rédiger la
configuration JSON, qui est l'étape 1 de tout architecte mobile.

### Scénario

Vous travaillez pour une startup "FitTrack". On vous demande de préparer la configuration pour leur future application
de sport.

**Contraintes techniques imposées :**

1. L'application doit s'appeler "FitTrack".
2. La version est "2.0.0".
3. L'identifiant Android (package name) doit être `com.fittrack.app`.
4. L'identifiant iOS (bundle identifier) doit être `com.fittrack.app`.
5. L'application doit supporter le mode sombre et clair (user interface style: automatic).
6. L'écran de démarrage (Splash Screen) doit être rouge `#FF0000`.

### Étape 1 : Structure de base

Tout commence par la clé `expo`.

```json
{
  "expo": {
    "name": "FitTrack",
    "slug": "fittrack",
    // Version URL-friendly du nom
    "version": "2.0.0"
  }
}
```

### Étape 2 : Identifiants Uniques

C'est indispensable pour publier sur les stores.

```json
    "ios": {
"bundleIdentifier": "com.fittrack.app"
},
"android": {
"package": "com.fittrack.app"
}
```

### Étape 3 : Configuration UI (Thème et Splash)

Ajoutons les contraintes visuelles.

```json
    "userInterfaceStyle": "automatic",
"splash": {
"image": "./assets/splash.png",
"resizeMode": "contain",
"backgroundColor": "#FF0000"
}
```

### Correction Complète du TP (`app.json`)

{collapsible="true"}

```json
{
  "expo": {
    "name": "FitTrack",
    "slug": "fittrack",
    "version": "2.0.0",
    "orientation": "portrait",
    "userInterfaceStyle": "automatic",
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#FF0000"
    },
    "ios": {
      "supportsTablet": true,
      "bundleIdentifier": "com.fittrack.app"
    },
    "android": {
      "package": "com.fittrack.app",
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#FFFFFF"
      }
    }
  }
}
```

---

## Auto-évaluation

### QCM

**1. Dans le paradigme CNG, que devez-vous faire si vous voulez changer la couleur de fond de l'icône de l'application ?
**

1. Remplacer l'image `ic_launcher_background.xml` dans le dossier `android/res/drawable`.
2. Modifier la propriété `android.adaptiveIcon.backgroundColor` dans `app.json` et relancer un prebuild.
3. Utiliser Photoshop pour changer l'image source uniquement.

**2. Pourquoi ne faut-il pas commiter le dossier `android/` sur Git avec Expo Prebuild ?**

1. Parce que c'est trop lourd pour GitHub.
2. Parce qu'il contient des mots de passe.
3. Parce que c'est un fichier généré qui sera écrasé et risque de créer des conflits de version.

**3. Qu'est-ce qu'un "Config Plugin" ?**

1. Un script qui modifie automatiquement le code natif lors de la génération du projet.
2. Une extension pour VS Code.
3. Un composant React pour afficher des plugins à l'écran.

### Questions Ouvertes

**4. Expliquez-en une phrase le rôle de la commande `npx expo prebuild`.**

**5. Si je supprime le dossier `android` de mon projet, est-ce grave ? Pourquoi ?**

### Correction Auto-évaluation {collapsible="true"}

**Réponses QCM :**  
1. **2** (La configuration est la source de vérité).
2. **3** (Fichier généré/jetable).
3. **1** (Automatisation de la config native).

**Réponses Questions Ouvertes :**  

4. `npx expo prebuild` génère les dossiers natifs (`android` et `ios`) à partir de la configuration `app.json` et du
   code JavaScript.
5. Non, ce n'est pas grave (dans le paradigme CNG). Au contraire, c'est sain. On peut le régénérer à tout moment avec
     la commande de prebuild tant qu'on a le `app.json`.

---

## Conclusion

Vous venez de comprendre le secret de la productivité moderne en React Native.
Au lieu d'être des maçons qui posent chaque brique native à la main, vous êtes devenus des architectes qui dessinent des
plans (`app.json`), et vous laissez les machines construire les murs.

**À retenir :**

* `app.json` = La recette.
* `android/` = Le gâteau (jetable).
* CNG = Générer le gâteau à la demande.

Dans le prochain module, nous allons enfin mettre les mains dans le cambouis : installation des outils, création du
projet avec ce fameux `app.json`, et lancement de votre première application !

## Projets suggérés

* **Niveau Débutant :** Explorez la documentation d'Expo (docs.expo.dev) section "Configuration" et listez 3 propriétés
  bizarres ou intéressantes que l'on peut mettre dans `app.json`.
* **Niveau Intermédiaire :** Cherchez sur Google "Expo Config Plugin for Firebase". Essayez de comprendre ce que ce
  plugin modifie dans le projet Android (Indice: il touche au fichier `google-services.json` et au `build.gradle`).