# Module 20 : Monitoring et Crash Reporting (Sentry)

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Comprendre l'importance critique du monitoring en production.
* Intégrer et configurer Sentry dans une application Expo / React Native.
* Comprendre le concept des "Source Maps" pour déchiffrer le code minifié.
* Capturer manuellement des exceptions et enrichir les rapports d'erreurs avec du contexte utilisateur.

## Introduction : Piloter sans les yeux

Imaginez que vous êtes pilote de ligne. Vous décollez, tout va bien. Une fois dans les nuages, vous bandez vos yeux et
vous bouchez vos oreilles. Si un moteur prend feu, vous ne le saurez que lorsque l'avion touchera le sol.

C'est exactement ce que vous faites si vous publiez une application mobile sans système de monitoring.
Une fois l'application sur le Store (App Store ou Play Store), elle est sur le téléphone du client. Vous n'avez plus
accès à la console `console.log`. Si l'application crashe, l'utilisateur va simplement la désinstaller et laisser une
note de 1 étoile. Il ne vous appellera pas pour vous dire "J'ai eu une erreur ligne 42".

**Sentry** est votre "Boîte Noire". Il enregistre tout ce qui se passe et, en cas de crash, il vous envoie une alerte
avec la ligne exacte du code qui a échoué.

## Notions Abordées

| Notion          | Compétence Visée (REAC)                                 |
|:----------------|:--------------------------------------------------------|
| Crash Reporting | Assurer la maintenance corrective de l'application.     |
| Source Maps     | Déboguer une application en production.                 |
| Breadcrumbs     | Analyser le parcours utilisateur ayant mené à l'erreur. |

## 1. Intégration de Sentry : La Boîte Noire

### L'histoire

Le syndrome "Chez moi, ça marche" est le fléau des développeurs.
Un utilisateur vous dit : "L'app plante quand j'ouvre le profil".
Vous testez sur votre simulateur : ça marche.
Pourquoi ? Peut-être que l'utilisateur a un vieux Android, ou qu'il n'a pas de photo de profil, ou qu'il n'a plus de
réseau. Sentry capture le contexte (Modèle du téléphone, version de l'OS, niveau de batterie, état du réseau) au moment
du crash.

### Diagramme de flux

```plantuml
@startuml
participant "Utilisateur (Mobile)" as User
participant "Sentry Cloud" as Cloud
participant "Développeur (Dashboard)" as Dev

User -> User : Utilise l'application
User -> User : 💥 CRASH (Erreur JS fatale)
note right: L'écran se ferme brutalement

User -> Cloud : Envoi automatique du rapport\n(Stack Trace + Contexte)
Cloud -> Cloud : Analyse et Regroupement
Cloud -> Dev : Notification (Email / Slack)
Dev -> Cloud : Consulte le Dashboard
note right: "Ah ! C'est null pointer exception\nligne 54 dans Profile.tsx"
@enduml
```

### Installation et Configuration

Dans l'écosystème Expo moderne, Sentry s'installe via un plugin de configuration.

1. Créer un compte sur sentry.io et un projet "React Native".
2. Obtenir le **DSN** (Data Source Name), c'est l'URL unique de votre projet.
3. Installation : `npx expo install sentry-expo` (ou `@sentry/react-native` selon la version du SDK).
4. Configuration dans `app.json` (pour le plugin) et dans le code.

```tsx
// App.tsx ou index.js
import * as Sentry from 'sentry-expo';

Sentry.init({
    dsn: 'https://votre-cle-publique@o0.ingest.sentry.io/0',
    enableInExpoDevelopment: true, // Pour tester en dev (optionnel)
    debug: true, // Affiche les logs Sentry dans la console
});

export default function App() {
    // ... votre app
}
```

### Exercice 1 : Le Premier Rapport

1. Installez `sentry-expo` dans votre projet.
2. Initialisez Sentry avec votre DSN (créez un compte gratuit).
3. Ajoutez un bouton temporaire "Test Crash".
4. Dans la fonction `onPress`, lancez une erreur volontaire : `throw new Error("Mon premier crash de test !");`.
5. Cliquez, laissez l'app crasher, et allez voir votre dashboard Sentry.

#### Correction exercice 1 {collapsible="true"}

```tsx
import React from 'react';
import {View, Button, StyleSheet, Text} from 'react-native';
import * as Sentry from 'sentry-expo';

// Initialisation (à faire le plus tôt possible dans le cycle de vie)
Sentry.init({
    dsn: 'VOTRE_DSN_ICI',
    enableInExpoDevelopment: true,
    debug: true,
});

export default function CrashTest() {
    return (
        <View style={styles.container}>
            <Text style={styles.text}>Test d'intégration Sentry</Text>
            <Button
                title="Provoquer un Crash"
                color="red"
                onPress={() => {
                    // Ceci va tuer l'application et envoyer un rapport
                    throw new Error("Ceci est un test de monitoring Sentry !");
                }}
            />
        </View>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1, justifyContent: 'center', alignItems: 'center'},
    text: {marginBottom: 20, fontSize: 18}
});
```

## 2. Le Mystère des "Source Maps"

### L'histoire {id="l-histoire_2"}

Quand vous publiez votre app, le code est "minifié" et "offusqué" pour être plus léger et plus dur à copier.
Votre belle fonction `calculateTotal()` devient `function c()`.
Votre variable `userProfile` devient `u`.
Si Sentry vous dit : "Erreur dans la fonction `c` à la ligne 1, colonne 45034", ça ne vous aide pas.
C'est là qu'interviennent les **Source Maps**. Ce sont des fichiers de traduction qui disent : "La fonction `c`
correspond à `calculateTotal` dans `CartScreen.tsx`".

### Fonctionnement

```plantuml
@startuml

package "Build Process" {
  [Code Source TSX] as Src
  [Bundle JS Minifié] as Bundle
  [Fichier .map] as Map
}

Src -u-> Bundle : Compilation / Minification
Src -u-> Map : Génération de la carte



Bundle -> "App Store" : Publié
Map -> "Sentry" : Uploadé (Privé)

note top of Map
  L'utilisateur ne télécharge PAS
  le fichier .map (trop lourd).
  Il est envoyé uniquement à Sentry.
end note
@enduml
```

### Mise en pratique

Avec Expo (EAS Build), cela est souvent automatisé via le plugin `expo-sentry`.
Dans `app.json` :

```json
{
  "expo": {
    "plugins": [
      [
        "sentry-expo",
        {
          "organization": "mon-org",
          "project": "mon-projet",
          "authToken": "MON_TOKEN_SENTRY"
        }
      ]
    ]
  }
}
```

Lors de la commande `eas build`, Expo va générer les Source Maps et les envoyer à Sentry automatiquement. Ainsi, dans le
dashboard, vous verrez le vrai code, pas le code minifié.

## 3. Capturer les erreurs non fatales

### L'histoire {id="l-histoire_1"}

Toutes les erreurs ne font pas crasher l'application. Parfois, l'application reste ouverte, mais quelque chose de grave
s'est passé.
Exemple : Le paiement a échoué car l'API a répondu "500 Internal Server Error". L'utilisateur voit juste "Erreur", mais
l'app ne se ferme pas.
En tant que développeur, vous DEVEZ savoir que les paiements échouent, sinon vous perdez de l'argent. Vous devez
capturer cette erreur manuellement.

### La Technique : `captureException`

```tsx
try {
    await processPayment();
} catch (error) {
    // 1. Avertir l'utilisateur
    alert("Paiement refusé");

    // 2. Avertir le développeur (silencieusement)
    Sentry.captureException(error, {
        extra: {
            cartAmount: 42.50,
            paymentMethod: "Visa",
        },
        tags: {
            location: "PaymentScreen"
        }
    });
}
```

### Exercice 2 : L'Espion

Créez une fonction `riskyOperation` qui a 50% de chance d'échouer (lancez une erreur aléatoirement).
Appelez cette fonction dans un `try/catch`.
Si elle échoue, envoyez l'erreur à Sentry en attachant l'ID de l'utilisateur actuel (simulé : "User_123") via
`Sentry.setUser`.

#### Correction exercice 2 {collapsible="true"}

```tsx
import React from 'react';
import {View, Button} from 'react-native';
import * as Sentry from 'sentry-expo';

export default function ErrorHandling() {

    const riskyOperation = () => {
        const random = Math.random();
        if (random > 0.5) {
            throw new Error("Échec de l'opération risquée !");
        }
        alert("Succès !");
    };

    const handlePress = () => {
        // On définit le contexte utilisateur AVANT l'erreur
        // Ainsi, Sentry saura qui a eu le problème
        Sentry.setUser({
            id: "User_123",
            email: "test@example.com",
            username: "JohnDoe"
        });

        try {
            riskyOperation();
        } catch (error) {
            console.error("Erreur attrapée :", error);

            // Envoi manuel à Sentry
            Sentry.captureException(error, {
                tags: {
                    area: "business-logic", // Tag pour filtrer dans le dashboard
                }
            });

            alert("Une erreur est survenue, les devs sont prévenus.");
        }
    };

    return (
        <View style={{flex: 1, justifyContent: 'center', padding: 20}}>
            <Button title="Tenter sa chance" onPress={handlePress}/>
        </View>
    );
}
```

## TP Récapitulatif : Le Détective

Vous allez simuler une application de production et enquêter sur un bug.

**Scénario :**
Vous avez une liste de produits. L'un des produits a des données corrompues (son prix est `null` au lieu d'être un
nombre). Votre composant `ProductPrice` essaie de faire `price.toFixed(2)`, ce qui va provoquer un crash si `price` est
nul.

**Objectifs :**

1. **Préparation :** Mettez en place Sentry.
2. **Le Bug :** Créez une liste de 3 produits, dont le 3ème a `price: null`.
3. **ErrorBoundary :** Enveloppez votre liste (ou l'application) dans un composant qui attrape les erreurs de rendu (
   React Error Boundary). Sentry fournit `Sentry.Native.ErrorBoundary`.
4. **Expérience :** Lancez l'app. Elle ne doit pas se fermer brutalement (grâce à l'Error Boundary), mais afficher un
   écran de repli ("Oups, une erreur est survenue").
5. **Analyse :** Vérifiez que Sentry a bien reçu l'erreur avec la stack trace pointant vers `toFixed`.

<note>
Pour simplifier l'Error Boundary, vous pouvez utiliser le composant `Sentry.Native.ErrorBoundary` fourni par la librairie, ou créer le vôtre.
</note>

#### Correction du TP {collapsible="true"}

```tsx
import React from 'react';
import {View, Text, StyleSheet, FlatList, SafeAreaView} from 'react-native';
import * as Sentry from 'sentry-expo';

// 1. Init
Sentry.init({
    dsn: 'VOTRE_DSN',
    enableInExpoDevelopment: true,
    debug: true,
});

// Données simulées (Le 3ème item est corrompu)
const PRODUCTS = [
    {id: '1', name: 'Chaise', price: 45.00},
    {id: '2', name: 'Table', price: 120.50},
    {id: '3', name: 'Lampe Mystère', price: null}, // BUG ICI
];

// Composant qui va planter
const ProductItem = ({item}: { item: any }) => {
    // Si item.price est null, .toFixed(2) lance "TypeError: null is not an object"
    return (
        <View style={styles.item}>
            <Text style={styles.name}>{item.name}</Text>
            <Text style={styles.price}>{item.price.toFixed(2)} €</Text>
        </View>
    );
};

// Composant de repli (Fallback)
const ErrorFallback = ({error, resetError}: any) => (
    <View style={styles.errorBox}>
        <Text style={styles.errorText}>Oups ! Impossible d'afficher ce contenu.</Text>
        <Text style={styles.tinyText}>{error.toString()}</Text>
    </View>
);

export default function App() {
    return (
        <SafeAreaView style={styles.container}>
            <Text style={styles.header}>Magasin Buggé</Text>

            {/* 
         L'Error Boundary isole le crash. 
         Seule la partie à l'intérieur est remplacée par le Fallback.
         Le reste de l'app continue de fonctionner.
      */}
            <Sentry.Native.ErrorBoundary fallback={ErrorFallback}>
                <FlatList
                    data={PRODUCTS}
                    keyExtractor={(item) => item.id}
                    renderItem={({item}) => <ProductItem item={item}/>}
                />
            </Sentry.Native.ErrorBoundary>

        </SafeAreaView>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1, backgroundColor: '#f5f5f5', padding: 20},
    header: {fontSize: 24, fontWeight: 'bold', marginBottom: 20},
    item: {
        backgroundColor: 'white',
        padding: 20,
        marginBottom: 10,
        borderRadius: 8,
        flexDirection: 'row',
        justifyContent: 'space-between'
    },
    name: {fontSize: 18},
    price: {fontWeight: 'bold', color: 'green'},
    errorBox: {
        padding: 20,
        backgroundColor: '#fee2e2',
        borderRadius: 8,
        alignItems: 'center'
    },
    errorText: {color: '#b91c1c', fontWeight: 'bold'},
    tinyText: {fontSize: 10, color: '#666', marginTop: 5}
});
```

## Auto-évaluation

<div>
À quoi sert le DSN dans la configuration de Sentry ?

1. C'est le mot de passe administrateur.
2. C'est l'URL unique (point de terminaison) où l'application envoie les rapports d'erreurs.
3. C'est l'identifiant de l'utilisateur qui a crashé.
4. C'est le nom de domaine de l'application.

</div>

<div>
Pourquoi le code JavaScript en production est-il difficile à débugger sans Source Maps ?

1. Parce qu'il est écrit en binaire.
2. Parce qu'il est chiffré.
3. Parce qu'il est minifié (noms de variables raccourcis, espaces supprimés).
4. Parce qu'il est supprimé du téléphone.

</div>

<div>
Quelle méthode utilise-t-on pour signaler une erreur gérée (dans un catch) sans faire crasher l'application ?

1. `Sentry.crash()`
2. `Sentry.logError()`
3. `Sentry.captureException()`
4. `console.error()`

</div>

<div>
Qu'est-ce qu'un "Breadcrumb" (miette de pain) dans le contexte de Sentry ?

1. Un cookie HTTP.
2. Une trace des actions de l'utilisateur (clics, navigation) avant le crash.
3. Une erreur mineure.
4. Le nom du fichier source.

</div>

<div>
Expliquez la différence entre une erreur fatale (Crash) et une erreur non-fatale.
(Question ouverte)
</div>

#### Correction Auto-évaluation {collapsible="true"}

1. **2. C'est l'URL unique...** : Data Source Name. Elle permet à la librairie de savoir vers quel projet Sentry envoyer
   les données.
2. **3. Parce qu'il est minifié...** : La stack trace indiquerait des noms de fonctions illisibles comme `a()` ou `x()`.
3. **3. `Sentry.captureException()`** : C'est la méthode standard pour les erreurs "catchées".
4. **2. Une trace des actions...** : Cela permet de reproduire le bug (ex: "L'utilisateur a cliqué sur Panier, puis sur
   Payer, puis Crash").
5. **Réponse ouverte :** Une erreur fatale force la fermeture immédiate de l'application (l'OS tue le processus). Une
   erreur non-fatale est une exception qui a été attrapée (catch) par le code ; l'application continue de tourner,
   peut-être dans un état dégradé.

## Conclusion

Sentry est votre filet de sécurité. Il transforme l'inconnu en données exploitables.

* Vous ne devinez plus pourquoi l'app plante. Vous **savez**.
* Vous pouvez prioriser les bugs : si un crash affecte 10 000 utilisateurs, c'est une urgence. S'il affecte 1
  utilisateur avec un téléphone rooté de 2014, c'est moins grave.
* L'intégration des Source Maps et des tags utilisateurs vous donne le pouvoir de "remonter le temps" pour comprendre
  l'origine du problème.

### Pour aller plus loin

* **Performance Monitoring :** Sentry peut aussi mesurer le temps de démarrage de l'app ou la lenteur des requêtes
  HTTP (`Sentry.startTransaction`).
* **Release Health :** Suivez le taux de crash (Crash Free Rate) de votre dernière version pour savoir si vous devez
  arrêter le déploiement.

## Suggestions de Projets

* **Niveau Débutant : "Intégration de base"**
    * Reprenez n'importe quel ancien projet et ajoutez Sentry. Provoquez un crash et explorez le dashboard.

* **Niveau Intermédiaire : "Sentry + React Navigation"**
    * Configurez le routing instrumentation.
    * Cela permet à Sentry de dire "Le crash a eu lieu sur l'écran `Settings > Profile`" (Breadcrumbs automatiques).

* **Niveau Avancé : "Privacy First"**
    * Configurez Sentry pour **ne pas** envoyer de données sensibles (PII - Personally Identifiable Information) comme
      les emails ou les mots de passe qui pourraient se trouver dans les logs ou les états Redux. Utilisez `beforeSend`
      pour filtrer les données.