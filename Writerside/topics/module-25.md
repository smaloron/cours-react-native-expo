# Module 25 : Déploiement et CI/CD avec EAS

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :
*   Comprendre la différence entre Expo Go et un "Development Build".
*   Configurer `eas.json` pour préparer la mise en production.
*   Lancer une compilation dans le cloud (EAS Build) pour Android (APK/AAB) et iOS (IPA).
*   Utiliser les mises à jour "Over The Air" (OTA) pour corriger des bugs instantanément sans repasser par la validation des Stores.

## Introduction : Le Chef quitte la cuisine

Jusqu'à présent, vous avez cuisiné chez vous (localhost). Vous avez utilisé Expo Go, qui est comme un "panier repas" pré-emballé qui contient tout le nécessaire pour faire tourner du React Native standard.
Mais si vous voulez ajouter des ingrédients exotiques (code natif spécifique, Bluetooth, achats in-app), ou si vous voulez servir votre plat aux clients dans un vrai restaurant (App Store / Google Play), Expo Go ne suffit plus.
Il faut construire votre propre application binaire (.apk, .ipa).
Heureusement, **EAS (Expo Application Services)** est là pour gérer cette complexité dans le cloud.

## Notions Abordées

| Notion | Compétence Visée (REAC) |
| :--- | :--- |
| EAS Build | Déployer une application mobile. |
| App Bundle (AAB) & IPA | Maîtriser les formats de distribution des stores. |
| OTA Updates | Assurer la maintenance évolutive et corrective. |

## 1. Préparation et Configuration (eas.json)

### L'histoire
Pour construire l'application, Expo a besoin d'une recette. Cette recette s'appelle `eas.json`. Elle dit : "Pour la version de dev, fais ça. Pour la prod, fais ça".

### Installation
Il faut installer la CLI (Command Line Interface) EAS globalement.
`npm install -g eas-cli`
Puis connectez-vous : `eas login`.

### Configuration
À la racine du projet : `eas build:configure`.
Cela va créer un fichier `eas.json`.

Exemple typique :
```json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal" // Pour tester l'APK sur son tel
    },
    "production": {
      "autoIncrement": true // Incrémente le numéro de version auto
    }
  }
}
```

## 2. Le Build dans le Cloud

### L'histoire {id="l-histoire_2"}
Compiler une application iOS nécessite obligatoirement un Mac. Si vous êtes sur Windows ou Linux, c'était impossible avant.
Avec EAS Build, vous envoyez votre code JS aux serveurs d'Expo. Eux possèdent des Macs et des PC Linux puissants. Ils compilent tout et vous renvoient un lien de téléchargement.

### Diagramme de flux

```plantuml
@startuml
skinparam handwritten true
participant "Votre PC" as Local
participant "EAS Cloud" as Cloud
participant "App Store / Play Store" as Store

Local -> Cloud : eas build --profile production
Cloud -> Cloud : npm install
Cloud -> Cloud : Génération du binaire natif (.aab / .ipa)
Cloud -> Cloud : Signature avec certificats
Cloud --> Local : Lien de téléchargement

Local -> Store : Upload manuel (ou auto avec eas submit)
@enduml
```

### Commandes Clés
*   **Pour tester (Android) :** `eas build -p android --profile preview`
    *   Cela génère un `.apk` installable directement sur votre téléphone.
*   **Pour le Store (Android) :** `eas build -p android --profile production`
    *   Cela génère un `.aab` (Android App Bundle), format obligatoire pour le Play Store.
*   **Pour le Store (iOS) :** `eas build -p ios --profile production`
    *   Nécessite un compte développeur Apple (99$/an).

## 3. Mises à jour OTA (Over The Air)

### L'histoire {id="l-histoire_1"}
Vous avez publié votre app. Catastrophe ! Il y a une faute d'orthographe sur l'écran d'accueil, ou un bug JS bloquant.
Méthode classique : Corriger, Recompiler, Uploader sur le Store, Attendre la validation d'Apple (24h-48h).
Méthode EAS Update : Vous envoyez le nouveau code JS. Au prochain redémarrage de l'app chez l'utilisateur, l'app télécharge le nouveau code. La correction est instantanée.

### Commande
`eas update --branch production --message "Correction bug accueil"`

### Fonctionnement
EAS Update ne fonctionne que pour les changements **JavaScript / Assets (Images)**. Si vous installez une nouvelle librairie native (qui touche au `android/` ou `ios/`), vous **devez** refaire un Build complet et passer par le Store.

## TP Récapitulatif : Le Pipeline de Déploiement

Vous allez simuler la préparation d'une mise en production.

**Objectifs :**
1.  Installer `eas-cli` et se connecter.
2.  Configurer le projet avec `eas build:configure`.
3.  Lancer un build **Preview** pour Android (simulateur ou réel).
4.  (Si vous n'avez pas de compte Apple/Google payant, le build s'arrêtera avant la signature finale ou restera en mode simulation, mais l'important est de comprendre le processus).
5.  Modifier une ligne de texte dans l'application (ex: changer la couleur du titre).
6.  Publier une mise à jour OTA via `eas update`.

*Note : Ce TP est principalement de la commande terminal, il y a peu de code à écrire.*

#### Correction du TP {collapsible="true"}

**Procédure détaillée :**

1.  **Installation :**
    ```bash
    npm install -g eas-cli
    eas login
    ```

2.  **Configuration :**
    ```bash
    eas build:configure
    # Répondre aux questions (Choisir 'All' ou 'Android')
    ```
    Vérifiez que `eas.json` est créé.

3.  **Build Preview (APK) :**
    ```bash
    eas build --platform android --profile preview
    ```
    *   EAS va demander de générer un Keystore (certificat). Dites "Yes".
    *   Attendez (cela peut prendre 10-15 minutes car vous êtes en file d'attente gratuite).
    *   À la fin, vous aurez un QR Code et un lien pour télécharger l'APK. Installez-le sur votre Android.

4.  **Mise à jour OTA :**
    *   Ouvrez `App.tsx`, changez `<Text>Bienvenue</Text>` en `<Text>Bienvenue v2</Text>`.
    *   Configurez le projet pour les updates : `eas update:configure`.
    *   Envoyez la mise à jour :
    ```bash
    eas update --branch preview --message "Update texte v2"
    ```
    *   Redémarrez l'application installée sur le téléphone (parfois 2 fois) pour voir le changement sans avoir réinstallé l'APK.

## Auto-évaluation

<div>
Quel fichier configure les profils de build (development, preview, production) ?

1. `app.json`
2. `eas.json`
3. `package.json`
4. `build.gradle`
</div>

<div>
Quel est le format de fichier requis pour publier sur le Google Play Store moderne ?

1. `.apk`
2. `.exe`
3. `.aab` (Android App Bundle)
4. `.ipa`
</div>

<div>
Si j'ajoute une librairie native (ex: `expo-camera`), puis-je utiliser `eas update` pour la déployer aux utilisateurs ?

1. Oui, `eas update` gère tout.
2. Non, car le code natif a changé. Il faut refaire un `eas build` complet.
3. Oui, mais seulement sur Android.
4. Non, `expo-camera` est interdit en production.
</div>

<div>
À quoi sert la commande `eas submit` ?

1. À soumettre le code à Github.
2. À envoyer le binaire compilé (.aab / .ipa) automatiquement vers les consoles App Store Connect et Google Play Console.
3. À valider le code JavaScript.
4. À payer l'abonnement Expo.
</div>

<div>
Pourquoi utiliser EAS Build plutôt que de compiler en local sur son ordinateur ?
(Question ouverte)
</div>

#### Correction Auto-évaluation {collapsible="true"}

1.  **2. `eas.json`** : C'est la recette du build.
2.  **3. `.aab`** : Google exige ce format qui permet d'optimiser le téléchargement pour chaque appareil. L'APK est pour le test.
3.  **2. Non, car le code natif a changé...** : Les mises à jour OTA ne peuvent remplacer que le bundle JS et les assets (images, fontes). Toute modification binaire nécessite un rebuild et une mise à jour store.
4.  **2. À envoyer le binaire compilé...** : Cela automatise l'étape fastidieuse de l'upload manuel.
5.  **Réponse ouverte :** Cela garantit un environnement de compilation propre et identique pour toute l'équipe, et permet de compiler pour iOS même si l'on travaille sur Windows/Linux (car c'est le cloud d'Expo qui fournit les Macs).

## Conclusion du Cours

Bravo ! Vous avez parcouru tout le cycle de vie d'une application React Native moderne.
Vous êtes partis des bases (Composants, Flexbox), avez traversé les fonctionnalités avancées (Navigation, API, Base de données, Caméra) pour finir par le déploiement professionnel (CI/CD, OTA).

Vous avez maintenant toutes les clés en main pour passer le titre de **Concepteur Développeur d'Application**. Le reste n'est que pratique et curiosité.

Bonne chance pour vos futurs projets !