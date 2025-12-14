# Module 13 : EAS Build (CI/CD dans le Cloud)

Compiler sur sa machine (`npx expo run:android`), c'est bien pour le débug immédiat.
Mais cela pose des problèmes majeurs en entreprise :

1. **Le temps :** Pendant que votre ordinateur compile (15 minutes), il est lent, et vous ne codez pas.
2. **L'OS :** Si vous êtes sur Windows, vous **ne pouvez pas** compiler pour iOS (Apple exige un Mac).
3. **La distribution :** Une fois le fichier `.apk` généré, comment le donner à votre client ? Par WeTransfer ? C'est
   peu professionnel.
4. **La sécurité :** Qui garde les clés de signature secrètes (Keystores) ? Si vous perdez ce fichier, vous ne pourrez
   plus jamais mettre à jour votre app sur le Store.

La solution : **EAS (Expo Application Services)**.
C'est votre usine de production dans le nuage. Vous envoyez votre "Recette" (`app.json`), et leurs serveurs
ultra-puissants cuisinent l'application pour vous.

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Configurer les profils de build dans `eas.json` (Dev, Preview, Prod).
* Comprendre la gestion automatique des certificats de signature (Credentials).
* Lancer une compilation dans le cloud via la CLI.
* Différencier les formats de sortie : APK (Installable) vs AAB (Store).

---

## 1. Configuration : `eas.json`

### Introduction

Tout comme `package.json` gère les dépendances, `eas.json` gère la stratégie de compilation.
Il se crée à la racine du projet.

On y définit des **Profils**. Un profil est un ensemble de règles.
Généralement, on en a 3 :

1. **Development :** Crée un client de dev (comme vu au module 12) pour tester de nouvelles libs.
2. **Preview :** Crée un APK (Android) ou un Simulator Build (iOS) que l'on peut installer et tester sans lancer de
   serveur Metro. Idéal pour la QA (Quality Assurance) ou montrer au client.
3. **Production :** Crée un **AAB** (Android App Bundle) ou un **IPA** (iOS). Ce sont des fichiers optimisés, signés
   officiellement, prêts à être uploadés sur Google Play ou App Store.

### Exemple de Configuration

```json
{
  "cli": {
    "version": ">= 5.0.0"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "android": {
        "buildType": "apk"
      }
    },
    "production": {
      "android": {
        "buildType": "app-bundle"
      }
    }
  }
}
```

<note>
    <strong>APK vs AAB :</strong>
    Pour Android, le format <strong>APK</strong> est un fichier unique installable sur n'importe quel téléphone.
    Le format <strong>AAB</strong> (App Bundle) est exigé par Google Play. Google découpe ensuite ce fichier pour ne livrer que le nécessaire à chaque utilisateur. On ne peut pas installer un AAB directement sur un téléphone facilement.
</note>

---

## 2. La Gestion des Certificats (Signing)

### Le Problème

Pour publier une application, elle doit être signée cryptographiquement.

* Sur Android : Keystore (`.jks` ou `.keystore`).
* Sur iOS : Distribution Certificate (`.p12`) + Provisioning Profile (`.mobileprovision`).

Gérer ces fichiers manuellement est un cauchemar (expiration, perte, partage en équipe).

### La Solution EAS

EAS gère cela pour vous.
La première fois que vous lancez un build, EAS vous demande : *"Voulez-vous générer un nouveau Keystore ?"*.
Vous répondez **Oui (Y)**.
EAS génère les clés, les stocke de manière sécurisée sur leurs serveurs, et les utilisera automatiquement pour les
futurs builds.

---

## 3. Lancer le Build

### Le Flux (Workflow)

1. Vous installez l'outil : `npm install -g eas-cli`.
2. Vous vous connectez : `eas login`.
3. Vous lancez la commande.

EAS va alors uploader votre code JavaScript et vos assets. Le serveur distant va cloner votre projet, faire le
`npm install`, le `prebuild`, compiler le natif avec Gradle/Xcode, signer le résultat, et vous donner un lien de
téléchargement.

### Diagramme de flux EAS

```plantuml
@startuml
skinparam sequenceMessageAlign center
actor Dev
participant CLI as "Terminal (EAS CLI)"

' Correction ici : Utilisation de "box" au lieu de "cloud"
box "Expo Cloud" #LightBlue
    participant Builder as "Build Server (Linux/Mac)"
    participant Vault as "Credentials Vault"
end box

Dev -> CLI : eas build --profile preview --platform android
CLI -> CLI : Compress code & assets
CLI -> Builder : Upload Tarball
activate Builder

Builder -> Builder : npm install
Builder -> Builder : npx expo prebuild (Génération Native)

Builder -> Vault : Demande Keystore Android
Vault --> Builder : Envoie Keystore sécurisé

Builder -> Builder : ./gradlew assembleRelease
Builder --> Dev : Lien de téléchargement (.apk)
deactivate Builder
@enduml
```

---

## TP Guidé : Initialiser la Prod

Nous allons configurer le projet pour qu'il soit prêt à être compilé par EAS.

### Étape 1 : Installation et Login

Dans votre terminal :

```bash
npm install -g eas-cli
eas login
```

*(Entrez vos identifiants Expo. Si vous n'en avez pas, créez-en un sur expo.dev).*

### Étape 2 : Configuration du Projet

Liez votre projet local à un projet dans le cloud Expo :

```bash
eas build:configure
```

Répondez aux questions :

* Platform ? **All** (ou Android si vous êtes sur Windows).
* Cela va créer le fichier `eas.json`.

### Étape 3 : Personnalisation

Ouvrez `eas.json`.
Nous voulons pouvoir tester l'APK sur notre téléphone sans passer par le store.
Modifiez le profil `preview` (ou créez-le) pour forcer le type APK sur Android :

```json
    "preview": {
"distribution": "internal",
"android": {
"buildType": "apk"
}
}
```

### Étape 4 : Simulation de Build

Lancez la commande (mais vous pouvez l'annuler avec Ctrl+C une fois que l'upload commence, pour ne pas attendre 20
minutes) :

```bash
eas build --platform android --profile preview
```

EAS va vous demander le nom du package (ex: `com.monnom.monapp`). Validez.
Il va vous demander si vous voulez générer un Keystore. Dites **Yes**.

### Correction TP

{collapsible="true"}
> Si la commande démarre et affiche *"Uploading..."*, c'est gagné. Votre configuration est valide.
> Si vous laissez le processus aller jusqu'au bout, vous recevrez un lien (URL) et un QR Code dans le terminal.
> Scannez-le, et votre application s'installera sur votre téléphone Android. C'est magique : pas de câble, pas d'Android
> Studio ouvert.

---

## Auto-évaluation

### QCM

**1. Quel est l'avantage principal d'EAS Build pour un développeur travaillant sur Windows ?**

1. C'est moins cher.
2. Cela lui permet de compiler une application iOS, ce qui est impossible localement sur Windows (car Xcode nécessite
   macOS).
3. Cela permet de coder en C#.

**2. Quelle est la différence entre le profil `preview` et le profil `production` dans la configuration standard ?**

1. `preview` génère un APK facile à installer pour tester. `production` génère un AAB optimisé pour le Google Play
   Store.
2. `preview` est en noir et blanc.
3. `preview` ne contient pas les images.

**3. Que se passe-t-il si je perds mon ordinateur où je développais mon application ?**

1. Je ne peux plus jamais mettre à jour mon application car j'ai perdu les clés de signature.
2. Si j'ai utilisé EAS, les clés de signature (Keystore/Certificats) sont stockées de manière sécurisée dans le cloud
   Expo. Je peux relancer un build depuis n'importe quel autre ordinateur connecté à mon compte.

### Questions Ouvertes

**4. Pourquoi le temps de compilation sur EAS Build peut-il être plus long que sur un puissant Mac local ?**

**5. Dans `eas.json`, à quoi sert la clé `autoIncrement: true` souvent utilisée en production ?**

### Correction Auto-évaluation {collapsible="true"}

**Réponses QCM :**

1. **2** (L'accès à l'infrastructure Mac dans le cloud est un "Game Changer").
2. **1** (Format de distribution vs Format de soumission).
3. **2** (La sécurité et la portabilité des credentials).

**Réponses Questions Ouvertes :**

4. Sur EAS, chaque build repart de zéro (environnement propre, VM Linux/Mac vierge). Il faut télécharger
   `node_modules`, le SDK Android, etc. En local, ces éléments sont souvent en cache. Cependant, EAS libère votre
   machine locale pendant ce temps.
5. Cette option permet d'augmenter automatiquement le `versionCode` (Android) et le `buildNumber` (iOS) à chaque
     compilation. Les Stores refusent qu'on upload deux fois un binaire avec le même numéro de version interne. Cela
     évite d'avoir à le modifier manuellement dans `app.json` à chaque fois.

---

## Conclusion

Vous savez maintenant déléguer le travail lourd (la compilation) à des robots dans le cloud.
C'est la base de ce qu'on appelle le **DevOps Mobile** ou **CI/CD** (Intégration Continue / Déploiement Continu).

Mais imaginez : vous avez fait une faute d'orthographe. Devez-vous relancer un build de 20 minutes, télécharger l'APK,
le réuploader sur le Store, et attendre 2 jours que Apple le valide ?
Non. Il existe une voie rapide pour les petites modifications.

Rendez-vous au dernier module : **Module 14 : Maintenance et OTA (Over The Air Updates)**.