# Module 2 : L'Environnement de Développement Moderne

Nous avons vu la théorie, l'architecture et la configuration. C'est bien beau tout ça, mais nous sommes des
développeurs, nous voulons coder !

Nous allons désormais installer notre "établi". Un bon artisan prend soin de ses outils. En React Native, votre
environnement de développement peut être votre meilleur ami (productivité x10) ou votre pire cauchemar (erreurs rouges
incompréhensibles).

Nous allons configurer un environnement **solide, reproductible et efficace**.

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Initialiser un projet propre avec `create-expo-app`.
* Comprendre la différence entre les templates (Blank vs Router).
* Naviguer dans l'arborescence d'un projet Expo moderne.
* Comprendre le rôle de **Metro Bundler** (le cœur battant du dev).
* Lancer votre application sur un émulateur Android comme un pro (sans ouvrir l'IDE lourd).

---

## 1. Bootstrapping : `create-expo-app`

### Introduction : La Fondation

Imaginez que vous devez construire une maison.

* **Option A :** Vous allez couper du bois dans la forêt, fabriquer des clous, couler le ciment à la main. (C'est long).
* **Option B :** Vous achetez un kit "Maison Préfabriquée" où les murs, l'électricité et la plomberie de base sont déjà
  connectés. Il ne reste plus qu'à décorer et aménager.

`create-expo-app` est cette option B. C'est un outil CLI (Command Line Interface) qui télécharge une structure de
dossier standardisée et installe toutes les dépendances nécessaires.

### Les Templates

Il existe principalement deux points de départ aujourd'hui :

1. **Blank (Vide) :** Une page blanche (`App.js`). Idéal pour apprendre les bases ou pour des apps très simples.
2. **Expo Router (Recommandé) :** Une structure basée sur les fichiers (comme Next.js pour le web). C'est le standard
   moderne que nous utiliserons plus tard.

### La Commande Magique

Ouvrez votre terminal.

<warning>
    <strong>Pré-requis :</strong> Assurez-vous d'avoir <strong>Node.js (LTS)</strong> installé sur votre machine. Tapez <code>node -v</code> pour vérifier (il faut v18+).
</warning>

```bash
# Crée un projet avec le template par défaut (souvent Expo Router maintenant)
npx create-expo-app@latest mon-premier-projet

# Ou pour forcer un projet vide (plus simple pour débuter ce module)
npx create-expo-app@latest mon-premier-projet --template blank
```

### Diagramme de séquence : Que fait la commande ?

```plantuml
@startuml
actor Développeur
participant CLI as "create-expo-app"
participant NPM as "NPM Registry"
participant Folder as "Dossier Local"

Développeur -> CLI : npx create-expo-app
CLI -> NPM : Télécharge le template "Blank"
NPM --> CLI : Fichiers du template
CLI -> Folder : Copie les fichiers (App.js, app.json...)
CLI -> CLI : npm install (Télécharge les dépendances)
CLI --> Développeur : "Your project is ready!"
@enduml
```

### Exercice 1 : Initialisation

Créez un projet nommé `DemoApp` sur votre machine en utilisant le template **blank**.
Entrez dans le dossier (`cd DemoApp`) et listez les fichiers (`ls` ou `dir`).

### Correction exercice 1

{collapsible="true"}

```bash
npx create-expo-app@latest DemoApp --template blank
cd DemoApp
ls
# Vous devriez voir : App.js, app.json, package.json, assets/, node_modules/
```

---

## 2. Anatomie du Projet : Visite guidée

### Introduction : Où sont mes affaires ?

Vous venez d'entrer dans votre nouvelle maison. Regardons ce qu'il y a dans chaque pièce.

### L'Arborescence (Tree)

Voici ce que vous avez sous les yeux :

* 📁 **assets/** : Le grenier. On y range les images statiques (icônes, splash screen).
* 📄 **App.js** : L'entrée principale. C'est le premier fichier lu par l'application.
* 📄 **app.json** : Les plans de l'architecte (vu au Module 1). C'est ici qu'on configure le nom, l'orientation, etc.
* 📄 **package.json** : La liste des courses. C'est ici que sont listées toutes les librairies (React, Expo, etc.) que
  votre projet utilise.
* 📄 **babel.config.js** : Le traducteur. Il aide à convertir votre code JS moderne en code compréhensible par tous les
  téléphones.
* 📁 **node_modules/** : (Généré) Le stock de matériaux. C'est lourd, c'est gros, et on n'y touche **jamais**.

<tip>
    Si vous utilisez le template <strong>Router</strong>, <code>App.js</code> disparaît souvent au profit d'un dossier <code>app/</code> contenant un fichier <code>index.js</code>. Nous verrons cela au Module 6. Pour l'instant, restons sur <code>App.js</code>.
</tip>

### Exercice 2 : Chasse à l'intrus

Parmi les fichiers suivants, lequel **ne devriez-vous pas** modifier manuellement ?

1. `app.json`
2. `package-lock.json` (ou `yarn.lock`)
3. `App.js`
4. `assets/icon.png`

### Correction exercice 2

{collapsible="true"}
> **2. `package-lock.json`**.
> Ce fichier est généré automatiquement par NPM/Yarn pour verrouiller les versions exactes des dépendances. Si vous le
modifiez à la main, vous risquez de casser l'installation. On le modifie indirectement via `npm install`.

---

## 3. Le Moteur : Metro Bundler

### Introduction : Le Chef Cuisinier

Votre code React Native est composé de centaines de petits fichiers. Votre téléphone, lui, veut un seul gros fichier
JavaScript à exécuter.
**Metro** est comme un chef cuisinier :

1. Il prend tous vos ingrédients (vos fichiers `.js`, vos images, vos node_modules).
2. Il les coupe et les prépare (Transpilation avec Babel).
3. Il les assemble dans une seule assiette (Le **Bundle**).
4. Il sert l'assiette au client (L'application sur le téléphone).

### La Killer Feature : Fast Refresh

C'est la magie de React Native.
Quand vous sauvegardez un fichier (`Ctrl+S`), Metro détecte le changement, "recuit" juste la petite partie modifiée, et
l'envoie au téléphone **sans redémarrer l'application**. Vous gardez le state (ex: le texte tapé dans un formulaire
reste là), mais le code change.

### Diagramme de flux Metro

```plantuml
@startuml
skinparam stateMessageAlign center

state "Votre Code" as Code
state "Metro Bundler\n(Serveur Node.js)" as Metro
state "Appareil / Simulateur" as Device

Code : App.js
Code : Button.js

Metro : Surveille les fichiers
Metro : Compile le JS

Device : Reçoit le bundle via HTTP
Device : Affiche l'app

Code --> Metro : Sauvegarde (Ctrl+S)
Metro --> Device : Envoie la mise à jour (HMR)
note on link: Hot Module Replacement\n(Instant)
@enduml
```

---

## 4. Lancer le projet


### La procédure pour tester avec un téléphone physique

1. **Installer Expo Go** sur votre téléphone.

2. **Lancer Metro :** Dans votre terminal.
   ```bash
   npx expo start
   ```
   
<note>
Si l'ordinateur ne peut partager le même réseau Wifi que le téléphone, il est possible d'utiliser les Serveurs d'Expo.
Pour cela, il faut ajouter le paramètre <code>--tunnel</code> à la commande <code>npx expo start</code>
</note>

3. **Lancer Expo Go** et scanner le QR Code qui apparait dans le terminal de l'ordinateur.

### La procédure pour tester dans un navigateur web

1. **Installer les dépendances :** 

```bash
npx expo install react-dom react-native-web
```

2. **Lancer Metro :** Dans votre terminal.
   ```bash
   npx expo start --web
   ```
### La procédure pour tester avec un téléphone virtuel

Les étapes :

1. Télécharger ADB (Obligatoire) :
Même avec Genymotion, Expo a besoin d'un petit outil appelé adb pour communiquer.
2. Télécharger les [SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools?hl=fr).
Dézipper le dossier et notez son chemin.
3. Installer Genymotion :
   - Créer un compte et téléchargez [Genymotion Personal Edition](https://www.genymotion.com/product-desktop/download/).
   - Installer (il installera VirtualBox automatiquement si besoin).
4. Configurer Genymotion :

    - Ouvrir Genymotion.
    - Créer un téléphone virtuel (ex: Google Pixel) et démarrez-le.
    - Important : Aller dans les paramètres de Genymotion (Settings > ADB).
        - Cocher "Use custom Android SDK tools".
        - Sélectionner le dossier platform-tools téléchargé à l'étape 1.
5. Lancer Expo :
   - Dans le terminal : `npx expo start`.
   - Appuyer sur `a`.
   Expo détectera l'émulateur Genymotion et installera l'appli dessus.
---

## TP Guidé : Hello Universe

Nous allons lancer l'application et vérifier le "Fast Refresh".

### Étape 1 : Lancement

Dans votre dossier `DemoApp` :

```bash
npx expo start
```

Attendez que le QR Code s'affiche.
Appuyez sur `a` pour lancer sur Android (ou scannez avec votre mobile).

### Étape 2 : Observation

Vous devriez voir un écran blanc avec un texte au milieu : *"Open up App.js to start working on your app!"*.

### Étape 3 : Modification

Ouvrez le fichier `App.js` dans votre éditeur de code (VS Code).
Repérez la ligne :

```javascript
<Text>Open up App.js to start working on your app!</Text>
```

Remplacez-la par :

```javascript
<Text>Hello Universe! React Native c'est génial</Text>
```

Sauvegardez (`Ctrl+S`).

### Étape 4 : Constat

Regardez votre émulateur/téléphone. Le texte a changé **instantanément**.
Changez maintenant le style `backgroundColor: '#fff'` par `backgroundColor: '#ff0000'` (rouge).
Sauvegardez. L'écran devient rouge.

C'est ça, la puissance du développement moderne. La boucle de feedback est immédiate.

### Correction TP (Code App.js final)

{collapsible="true"}

```javascript
import {StatusBar} from 'expo-status-bar';
import {StyleSheet, Text, View} from 'react-native';

export default function App() {
    return (
        <View style={styles.container}>
            <Text>Hello Universe! React Native c'est génial 🚀</Text>
            <StatusBar style="auto"/>
        </View>
    );
}

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#ff0000', // Modifié en rouge
        alignItems: 'center',
        justifyContent: 'center',
    },
});
```

---

## Auto-évaluation

### QCM

**1. Quelle commande permet de démarrer le serveur de développement ?**

1. `npm start`
2. `npx expo start`
3. `node app.js`
4. Les réponses 1 et 2 sont valides (souvent `npm start` est un alias).

**2. À quoi sert Metro Bundler ?**

1. À acheter des tickets de métro.
2. À compiler et assembler le code JavaScript et les assets pour le téléphone.
3. À gérer la base de données de l'application.

**3. Si je modifie un composant et que je sauvegarde, que se passe-t-il grâce au Fast Refresh ?**

1. L'application redémarre complètement (Splash screen, etc.).
2. Rien, il faut recompiler le code natif.
3. Seul le code modifié est injecté, l'état de l'application est préservé et l'écran se met à jour.

### Questions Ouvertes

**4. Quelle est la différence fondamentale entre le template "Blank" et le template "Router" (ou Tabs) ?**

**5. Pourquoi recommande-t-on d'utiliser l'émulateur (ou un vrai device) plutôt que la version Web d'Expo pour
développer une app mobile ?**

### Correction Auto-évaluation {collapsible="true"}
**Réponses QCM :**
1. **4** (Dans `package.json`, le script `start` exécute `expo start`).
2. **2** (C'est le module bundler).
3. **3** (C'est le Hot Module Replacement).

**Réponses Questions Ouvertes :**

4. Le template **Blank** donne un seul point d'entrée (`App.js`) et c'est à vous de tout construire. Le template *
   *Router** fournit une architecture de dossiers pré-configurée pour la navigation (système de routes basé sur les
   fichiers), ce qui est plus rapide pour démarrer une app complexe.
5. La version Web rend du HTML/CSS (DOM). L'émulateur rend des vues natives. Certains comportements (clavier, safe
     area, gestes tactiles, APIs natives comme la caméra) ne fonctionnent pas ou différemment sur le Web. Pour garantir
     une expérience mobile de qualité, il faut tester sur un environnement mobile.

---

## Conclusion

Bravo ! Vous avez une application qui tourne.
Vous savez maintenant :

1. Créer un projet (`create-expo-app`).
2. Le lancer (`npx expo start`).
3. Modifier le code et voir le résultat.

C'est la base de votre travail quotidien. Dans le prochain module, nous allons commencer à **construire** l'interface
utilisateur. Fini le simple texte au milieu de l'écran, nous allons apprendre à positionner des éléments, créer des
colonnes, des lignes, et gérer l'adaptation aux différentes tailles d'écran.

Rendez-vous au Module 3 : **Flexbox et Layout Mobile** !

## Projets suggérés

* **Niveau Débutant :** Essayez de modifier `App.js` pour afficher 3 lignes de texte différentes avec 3 couleurs
  différentes (en modifiant le style en ligne, ex: `style={{ color: 'blue' }}`).
* **Niveau Intermédiaire :** Installez l'application sur votre vrai téléphone via le QR Code. Secouez votre téléphone
  pour faire apparaître le "Developer Menu" d'Expo. Regardez les options disponibles (Reload, Inspector, etc.).