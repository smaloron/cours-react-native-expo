# Module 12 : Development Builds (Le Workflow Pro)

Jusqu'ici, nous avons utilisé **Expo Go**. C'est une application formidable : vous la téléchargez sur le store, vous
scannez un QR code, et hop, votre application tourne.
C'est comme une **voiture de location** : c'est pratique, ça roule tout de suite, mais vous ne pouvez pas changer le
moteur ou repeindre la carrosserie.

Mais un jour, vous aurez besoin d'une fonctionnalité spécifique : payer avec Apple Pay, utiliser le Bluetooth Low
Energy, ou intégrer un SDK de publicité tiers.
Si vous installez ces librairies et lancez Expo Go, l'application va crasher immédiatement. Pourquoi ? Parce que le code
natif (Java/Swift) nécessaire n'est pas dans la voiture de location.

C'est là que vous devez construire votre **propre** application de développement : le **Development Build**.

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Comprendre la limite technique d'Expo Go (Sandbox vs Custom Native).
* Installer `expo-dev-client` pour transformer votre app en outil de débug.
* Compiler localement votre application avec `npx expo run:android` (ou iOS).
* Travailler dans un environnement "ISO-Prod".

---

## 1. Expo Go vs Development Build

### Introduction : Prêt-à-porter vs Sur-mesure

* **Expo Go :** C'est du prêt-à-porter. Il contient un ensemble standard de librairies (Caméra, GPS, etc.). Si votre
  besoin sort de ce standard, vous êtes bloqué.
* **Development Build (Dev Client) :** C'est du sur-mesure. C'est une version de **VOTRE** application (avec votre
  icône, votre nom), mais configurée pour se connecter à Metro Bundler.

### Théorie : Le concept de "Runtime"

Une app React Native, c'est deux parties :

1. **Le JavaScript :** Votre code.
2. **Le Runtime Natif :** Le binaire compilé qui sait exécuter ce JS et qui contient les modules natifs.

Expo Go est un "Runtime générique".
Le Development Build est votre "Runtime personnalisé".

<warning>
    <strong>Le Mur du Natif :</strong>
    Dès que vous faites <code>npm install une-librairie</code> qui contient un dossier <code>android/</code> ou <code>ios/</code> à l'intérieur de ses sources (linking natif), Expo Go ne peut plus l'exécuter. Vous <strong>devez</strong> passer au Development Build.
</warning>

### Diagramme Comparatif

```plantuml
@startuml
skinparam packageStyle rectangle

package "Expo Go (App Store)" {
    [Moteur JS]
    [SDK Expo Standard]
    note bottom: Ne peut pas être modifié.\nListe fixe de modules.
}

package "Votre Dev Build" {
    [Moteur JS]
    [SDK Expo Standard]
    [Module Bluetooth] as BT #LightBlue
    [SDK Stripe Paiement] as Stripe #LightBlue
    [Config Google Maps] as Maps #LightBlue
}

actor Développeur

Développeur -> "Expo Go" : Envoie du JS uniquement
Développeur -> "Votre Dev Build" : Envoie du JS qui appelle\ndes modules bleus (custom)
@enduml
```

---

## 2. Créer son Dev Client

### Introduction

Nous allons créer une version de l'application qui est capable de tout faire : lire votre code JS en direct (comme Expo
Go) MAIS qui contient aussi toutes vos librairies exotiques.

### Installation

C'est très simple, il suffit d'ajouter une librairie spéciale :

```bash
npx expo install expo-dev-client
```

Cette librairie injecte une interface utilisateur dans votre app (un menu pour se connecter à Metro, scanner des QR
codes, voir les logs).

---

## 3. Compiler Localement (`run:android`)

### Pré-requis

Pour cette étape, **vous devez avoir un environnement de développement natif**.

* Pour Android : **Android Studio** installé, SDK Android configuré, et un émulateur (AVD) créé.
* Pour iOS : Un **Mac** avec **Xcode** installé.

Si vous n'avez pas ça (ex: PC Windows peu puissant), vous devrez passer directement au Module 13 (Build Cloud). Mais un
vrai pro essaie toujours de compiler en local pour aller plus vite.

### La Commande

Au lieu de `npx expo start`, nous allons utiliser :

```bash
npx expo run:android
# ou
npx expo run:ios
```

### Que fait cette commande ?

Elle automatise tout le travail pénible :

1. **Prebuild :** Génère les dossiers `android/` et `ios/` à partir de `app.json` (CNG).
2. **Install deps :** Lance `gradle` ou `pod install` pour télécharger les dépendances natives.
3. **Compile :** Transforme le Java/Kotlin en un fichier `.apk` (ou `.app`).
4. **Install :** Pousse l'application sur l'émulateur connecté.
5. **Start :** Lance Metro Bundler pour servir le JS.

---

## TP Guidé : Votre Premier Build Natif

Nous allons simuler l'ajout d'une librairie "complexe" et construire l'app capable de la faire tourner.

### Étape 1 : Ajouter une dépendance native

Installons une librairie populaire qui n'est pas dans Expo Go par défaut, par exemple `react-native-idfa-aaid` (pour
récupérer les identifiants publicitaires) ou simplement préparons le terrain avec le client de dev.

Restons simples :

```bash
npx expo install expo-dev-client
```

### Étape 2 : Lancer la compilation

Assurez-vous que votre émulateur Android est ouvert (via Android Studio Device Manager).
Dans le terminal VS Code :

```bash
npx expo run:android
```

<note>
    <strong>Patience :</strong> La première fois, Gradle doit télécharger internet entier (SDKs, Outils de build...). Cela peut prendre 5 à 15 minutes selon votre connexion et votre CPU. C'est normal. Allez prendre un café. ☕
</note>

### Étape 3 : Le Résultat

Une fois terminé :

1. L'application s'ouvre sur l'émulateur.
2. Elle ne ressemble plus à Expo Go. Elle a peut-être l'icône par défaut d'Android ou la vôtre.
3. Vous voyez un écran "Development Build".
4. Elle se connecte automatiquement à votre terminal (Metro) et télécharge le bundle JS.

Félicitations ! Vous avez compilé une application native.

### Correction TP (Résolution de problèmes fréquents)

{collapsible="true"}
> **Si ça plante avec une erreur rouge horrible dans le terminal :**
> 1. Vérifiez que `JAVA_HOME` est bien configuré (Java 17 est recommandé pour React Native récent).
> 2. Vérifiez que le chemin vers le SDK Android est correct.
> 3. Sur Windows, vérifiez que vous n'êtes pas dans un chemin avec des espaces ou des caractères spéciaux.
>
> **L'astuce de survie :**
> Supprimez le dossier `android` et relancez `npx expo run:android`. Grâce au CNG, on repart sur une base saine.

---

## Auto-évaluation

### QCM

**1. Pourquoi Expo Go ne peut-il pas exécuter certaines librairies React Native ?**

1. Parce qu'Expo Go n'est pas assez puissant.
2. Parce qu'Expo Go est un binaire pré-compilé qui contient une liste fixe de modules natifs. Il ne peut pas inventer le
   code Java/C++ d'une nouvelle librairie qu'il ne connaît pas.
3. Parce que React Native interdit l'utilisation de librairies tierces.

**2. Quelle commande permet de générer le dossier `android`, compiler l'app et l'installer sur l'émulateur en une seule
fois ?**

1. `npx expo start`
2. `npx expo prebuild`
3. `npx expo run:android`

**3. Qu'est-ce que `expo-dev-client` ?**

1. Un outil pour payer son abonnement Expo.
2. Un client pour discuter avec les développeurs Expo.
3. Une librairie qui ajoute une interface de débuggage et de connexion Metro à votre propre build natif.


### Questions Ouvertes

**4. Si je suis sur Windows et que je veux tester mon application sur un iPhone avec du code natif custom, puis-je
utiliser `npx expo run:ios` ? Pourquoi ?**

**5. Quel est l'avantage principal d'utiliser un Development Build par rapport à l'ancien système "Eject" ?**

### Correction Auto-évaluation {collapsible="true"}

**Réponses QCM :**

1. **2** (C'est une limitation structurelle des apps mobiles).
2. **3** (C'est la commande magique du workflow pro).
3. **3** (Cela remplace l'expérience Expo Go).

**Réponses Questions Ouvertes :**

4. **Non.** Pour compiler une application iOS (`.ipa` / `.app`), il faut obligatoirement Xcode, qui ne tourne que sur
   macOS. Sur Windows, la seule solution pour tester sur iOS avec du code natif custom est d'utiliser **EAS Build** (
   Cloud) pour générer le client de dev, puis de l'installer sur l'iPhone.
5. Avec le Development Build et le CNG, on ne gère jamais les fichiers natifs manuellement. On peut supprimer les
     dossiers `android/ios` et les régénérer à volonté. Avec l'ancien "Eject", on se retrouvait seul avec un projet
     natif complexe à maintenir pour toujours.

---

## Conclusion

Vous venez de franchir le mur qui sépare les amateurs des professionnels.
Savoir compiler son application en local vous donne un contrôle total. Vous pouvez maintenant installer n'importe quelle
librairie (Stripe, Mapbox, Bluetooth...).

Mais compiler en local, c'est lourd. Ça chauffe le PC. Et si vous voulez partager l'app avec votre chef ? Ou la mettre
sur le Store ?
Vous n'allez pas lui envoyer le fichier `.apk` par email (enfin, on peut, mais c'est moche).

Il nous faut une usine de production. Il nous faut le Cloud.
Rendez-vous au **Module 13 : EAS Build (CI/CD dans le Cloud)**.