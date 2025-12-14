# Module 0 : Présentation de React Native

Bienvenue dans ce cours sur l'écosystème mobile moderne ! En tant que futurs Concepteurs Développeurs d'Applications,
vous avez sûrement déjà touché au Web (HTML, CSS, React). Aujourd'hui, nous allons franchir une nouvelle étape : sortir
du navigateur pour conquérir le smartphone de vos utilisateurs.

Ce module est une introduction conceptuelle et technique pour comprendre **où** vous mettez les pieds avant de commencer
à coder.

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Distinguer les applications Natives, Webviews et Cross-Platform (React Native).
* Comprendre l'architecture interne de React Native (Le Pont vs JSI).
* Traduire mentalement du code React Web (DOM) en React Native.
* Choisir entre React Native CLI et Expo pour démarrer un projet.

---

## 1. Le Paysage Mobile : Native, Webview ou Cross-Platform ?

### Introduction : L'analogie des traducteurs

Imaginez que vous deviez donner un ordre à une équipe de construction qui ne parle que le "Java/Kotlin" (Android) ou l'"
Objective-C/Swift" (iOS). Vous, vous ne parlez que le "JavaScript".

Vous avez trois options :

1. **L'approche Native :** Vous apprenez leurs langues. C'est long, difficile, et vous devez tout dire deux fois (une
   fois en Kotlin, une fois en Swift). C'est le plus performant, mais le plus coûteux.
2. **L'approche Webview (Cordova, Ionic ancien) :** Vous écrivez vos ordres sur une feuille de papier (HTML/CSS) et vous
   la collez sur une fenêtre devant eux. Ils ne construisent rien de "vrai", ils regardent juste votre dessin dans un
   navigateur sans barre d'adresse. C'est rapide, mais ça "sonne faux" et c'est souvent lent.
3. **L'approche React Native :** Vous engagez un interprète ultra-rapide. Vous donnez vos ordres en JS ("Dessine un
   bouton bleu"), et l'interprète crie instantanément l'ordre équivalent en langage natif aux ouvriers. Le bouton qui
   apparaît est un **vrai** bouton natif, indiscernable de celui créé par un développeur Swift.

### Théorie

React Native permet de créer de véritables applications mobiles en utilisant JavaScript et React. Contrairement aux
applications hybrides (Webviews), React Native instancie de vrais composants natifs (`android.widget.TextView`,
`UIView`, etc.).

<note>
    <strong>Pourquoi c'est important ?</strong>
    Pour l'utilisateur final, l'expérience est fluide ("60 fps") et respecte les standards ergonomiques de son téléphone. Pour vous, développeur, vous partagez jusqu'à 95% du code entre iOS et Android.
</note>

### Cas d'utilisation concret

Instagram, Facebook, Discord, et Tesla utilisent cette technologie. Si vous ouvrez l'application Tesla pour
déverrouiller votre voiture, l'interface est en React Native, mais la commande Bluetooth envoyée à la voiture passe par
du code natif piloté par le JS.

### Diagramme de comparaison

```plantuml
@startuml
skinparam componentStyle uml2

package "Appareil Utilisateur" {
    node "Approche Native" {
        [Code Swift/Kotlin] -> [Composants UI Natifs]
    }
    
    node "Approche Webview" {
        [Code HTML/JS] -> [Moteur Web (Browser)]
        [Moteur Web (Browser)] ..> [Écran] : Rendu Pixel
    }

    node "Approche React Native" {
        [Code JavaScript] <--> [Pont / JSI]
        [Pont / JSI] <--> [Composants UI Natifs]
    }
}
@enduml
```

### Exercice 1 : Le bon choix technologique

Vous êtes consultant. Un client vient vous voir avec 3 projets. Associez chaque projet à la technologie la plus
adaptée (Native pur, React Native, PWA/Webview) et justifiez brièvement.

1. **Projet A :** Un jeu vidéo 3D haute performance type "Call of Duty Mobile".
2. **Projet B :** Une application de gestion de stock pour une PME, besoin rapide, budget serré, doit marcher sur iOS et
   Android.
3. **Projet C :** Une application bancaire qui doit utiliser des fonctionnalités biométriques avancées et s'intégrer
   parfaitement à l'UI du téléphone pour rassurer le client.

### Correction exercice 1

{collapsible="true"}
> **Projet A : Native pur (ou Moteur de jeu comme Unity/Unreal).** React Native n'est pas fait pour le rendu 3D intensif
> en temps réel.
>
> **Projet B : React Native (ou Expo).** C'est le cas d'école. Une seule base de code pour deux plateformes,
> développement rapide, interface standard.
>
> **Projet C : React Native.** Contrairement aux idées reçues, RN gère très bien la biométrie (via des librairies
> natives) et l'UI native est son point fort. Le natif pur est aussi une réponse valide, mais plus chère.

---

## 2. Architecture : Le Pont (Bridge) vs JSI

### Introduction : Le téléphone arabe vs La télépathie

Jusqu'à récemment, React Native fonctionnait avec un "Pont" (Bridge). Imaginez que le côté JavaScript et le côté Natif
s'envoient des lettres (JSON) pour communiquer.

* JS : "Envoie-moi la lettre { type: 'createView', color: 'red' }"
* Le pont sérialise (transforme en texte), envoie, désérialise.
* Natif : Reçoit, crée la vue.

C'est efficace, mais si on envoie trop de lettres en même temps (ex: une animation complexe), le pont s'embouteille.

**La nouvelle architecture (JSI - JavaScript Interface)** change la donne. C'est comme si le JS avait un pointeur direct
sur la mémoire du Natif. Plus de lettres, c'est de la télépathie (appel direct de fonction C++).

### Théorie {id="th-orie_1"}

* **Thread JS :** Exécute votre code React, la logique métier, les appels API.
* **Thread UI (Main) :** Responsable de l'affichage à l'écran. Il ne doit **jamais** être bloqué, sinon l'app "fige".
* **Shadow Thread :** Calcule la mise en page (Layout) via un moteur appelé **Yoga** (qui traduit Flexbox en coordonnées
  absolues pour l'écran).

### Diagramme d'architecture

```plantuml
@startuml
skinparam sequenceMessageAlign center

participant "Thread JS\n(Votre Code)" as JS
participant "Le Pont (Bridge)\n(JSON)" as Bridge
participant "Shadow Thread\n(Yoga Layout)" as Layout
participant "Thread UI\n(Main / Natif)" as UI

JS -> Bridge : "Je veux une View rouge"
activate Bridge
Bridge -> Layout : Demande calcul positions
activate Layout
Layout --> Bridge : "x: 10, y: 10, w: 100, h: 100"
deactivate Layout

Bridge -> UI : "Dessine View à (10,10)"
deactivate Bridge
activate UI
UI --> UI : Affiche les pixels
deactivate UI

note right of Bridge : L'ancien goulot d'étranglement.\nJSI remplace cela par des appels directs.
@enduml
```

### Exercice 2 : Optimisation mentale

Pourquoi une animation contrôlée 100% par le Thread JS via `setInterval` (qui envoie une nouvelle position toutes les
16ms) risquerait-elle de saccader sur un vieux téléphone avec l'architecture "Bridge" ?

### Correction exercice 2

{collapsible="true"}
> Si le **Thread JS** est occupé à faire autre chose (ex: parser une grosse réponse API) ou si le **Pont** est saturé de
> messages, le message "déplace la vue à la position X" arrivera en retard. L'utilisateur verra l'animation se figer puis
> sauter.
>
> *Solution (anticipée)* : On utilise des drivers natifs pour les animations (`useNativeDriver: true`) ou la librairie
`Reanimated` qui déporte la logique côté UI Thread.

---

## 3. De React à React Native : La traduction

### Introduction : Les mêmes briques, une matière différente

Si vous savez faire du React, vous savez faire 80% de React Native. La logique des composants, des props, du state (
`useState`, `useEffect`) est **identique**.

Ce qui change, ce sont les "primitives" de rendu.

* Dans le web, le navigateur comprend `<div>`, `<p>`, `<img>`.
* Le téléphone ne comprend pas ça. Il comprend `<View>`, `<Text>`, `<Image>`.

C'est comme passer des Lego en plastique aux Lego en métal. La forme d'assemblage est la même, mais les pièces sont plus
solides.

### Exemple de code comparatif

<tabs>
<tab title="React Web (HTML)">

```javascript
// Web
function Bouton({label}) {
    return (
        <div className="container">
            <span className="text">{label}</span>
            <button onClick={() => alert('Click')}>
                Action
            </button>
        </div>
    );
}
```

</tab>
<tab title="React Native">

```javascript
// Mobile
import {View, Text, TouchableOpacity, Alert} from 'react-native';

function Bouton({label}) {
    return (
        // <View> remplace <div>
        <View style={styles.container}>
            {/* <Text> est OBLIGATOIRE pour du texte */}
            <Text style={styles.text}>{label}</Text>

            {/* TouchableOpacity remplace <button> */}
            <TouchableOpacity onPress={() => Alert.alert('Click')}>
                <Text>Action</Text>
            </TouchableOpacity>
        </View>
    );
}
```

</tab>
</tabs>

### Les règles d'or (Théorie)

1. **Pas de HTML :** `<div>` n'existe pas. Utilisez `<View>`.
2. **Texte strict :** Tout texte doit être enveloppé dans `<Text>`. Pas de texte libre dans une `<View>`.
3. **Pas de CSS global :** Les styles sont des objets JS (souvent créés avec `StyleSheet.create`).
4. **Flexbox par défaut :** Tout est en `display: flex` et `flexDirection: column` par défaut (l'inverse du web qui est
   en `row`).

### Diagramme de Classes des composants de base

```plantuml
@startuml
class ReactComponent {
  + props
  + state
  + render()
}

class View {
  + style
  + onLayout
}

class Text {
  + style
  + numberOfLines
}

class Image {
  + source
  + resizeMode
}

class ScrollView {
  + horizontal
  + showsScrollIndicator
}

ReactComponent <|-- View
ReactComponent <|-- Text
ReactComponent <|-- Image
ReactComponent <|-- ScrollView

note right of View : Le conteneur principal (comme div)
note right of Text : Seul composant pouvant contenir des chaînes de caractères
@enduml
```

### Exercice 3 : Le traducteur

Traduisez ce bout de code HTML fictif en code React Native (écrivez juste le JSX et les imports nécessaires).

```html

<div style="background-color: blue; padding: 20px;">
    <h1>Bienvenue</h1>
    <img src="./logo.png"/>
</div>
```

### Correction exercice 3

{collapsible="true"}

```javascript
import {View, Text, Image, StyleSheet} from 'react-native';

// Supposons que c'est dans un composant
return (
    <View style={{backgroundColor: 'blue', padding: 20}}>
        {/* Pas de h1, on style un Text */}
        <Text style={{fontSize: 24, fontWeight: 'bold'}}>Bienvenue</Text>

        {/* Image demande une source require pour le local */}
        <Image source={require('./logo.png')}/>
    </View>
);
```

---

## 4. Expo vs React Native CLI

### Introduction : Déménagement assisté vs Location de camion

* **React Native CLI (Bare Workflow) :** C'est la méthode "à l'ancienne". Vous avez un dossier `android/` et un dossier
  `ios/`. Vous pouvez tout modifier, mais vous devez installer Android Studio, Xcode, gérer les versions de Gradle,
  CocoaPods... C'est lourd. C'est comme louer un camion : vous faites tout vous-même.
* **Expo (Managed Workflow) :** C'est la méthode moderne recommandée. Expo est une surcouche d'outils. Au début, vous ne
  voyez pas les dossiers natifs. Expo gère la complexité pour vous. C'est comme une équipe de déménageurs
  professionnels.

<tip>
    Aujourd'hui, l'écart se réduit. Avec le concept de <strong>CNG (Continuous Native Generation)</strong> d'Expo, nous allons voir dans le module suivant que nous pouvons avoir la puissance du CLI avec la simplicité d'Expo.
</tip>

### Tableau récapitulatif

| Caractéristique                | Expo                           | React Native CLI               |
|:-------------------------------|:-------------------------------|:-------------------------------|
| **Facilité de démarrage**      | ⭐⭐⭐⭐⭐ (Immédiat)               | ⭐⭐ (Config lourde)             |
| **Dossiers natifs**            | Cachés (générés à la volée)    | Visibles (`android/`, `ios/`)  |
| **Test sur iPhone (sans Mac)** | Possible (via Expo Go)         | Impossible                     |
| **Modules Natifs**             | Vaste librairie standard (SDK) | Tout est possible manuellement |

### Conseil du formateur

Pour ce cursus, et pour 99% des projets professionnels modernes démarrant en 2024+, nous utiliserons **Expo**.

---

## TP Guidé : Votre première structure de composant

Nous n'avons pas encore configuré l'environnement (ce sera le Module 2), mais nous allons écrire notre premier fichier "
propre" pour valider la compréhension de la structure.

### Objectif

Créer le code d'un écran "Profil Utilisateur" contenant : une photo (placeholder), un nom, et une courte bio.

### Étape 1 : Les Imports

Nous avons besoin des composants de base.

```javascript
import React from 'react';
// Import des composants natifs de base
import {View, Text, Image, StyleSheet} from 'react-native';
```

### Étape 2 : La fonction Composant

Créons la structure avec des fausses données. Notez l'usage de `<View>` pour structurer.

```javascript
export default function UserProfile() {
    return (
        // Conteneur principal
        <View style={styles.container}>

            {/* Avatar : on utilise une URL web pour l'instant */}
            <Image
                source={{uri: 'https://placekitten.com/200/200'}}
                style={styles.avatar}
            />

            {/* Informations Textuelles */}
            <View style={styles.infoContainer}>
                <Text style={styles.username}>Jean Dupont</Text>
                <Text style={styles.bio}>
                    Développeur Passionné en formation CDA.
                    J'apprends React Native !
                </Text>
            </View>

        </View>
    );
}
```

### Étape 3 : Le Styling (StyleSheet)

Contrairement au web où on a souvent un fichier `.css` à part, en RN, on garde les styles proches du composant, souvent
en bas du fichier.

```javascript
const styles = StyleSheet.create({
    container: {
        flex: 1, // Prend tout l'espace disponible
        backgroundColor: '#f5f5f5',
        alignItems: 'center', // Centre horizontalement (car direction par défaut = column)
        justifyContent: 'center', // Centre verticalement
    },
    avatar: {
        width: 100,
        height: 100,
        borderRadius: 50, // Pour faire un rond
        marginBottom: 20,
    },
    infoContainer: {
        paddingHorizontal: 20,
        alignItems: 'center',
    },
    username: {
        fontSize: 24,
        fontWeight: 'bold',
        color: '#333',
        marginBottom: 10,
    },
    bio: {
        fontSize: 16,
        color: '#666',
        textAlign: 'center', // Centre le texte lui-même
    },
});
```

### Correction Complète du TP

{collapsible="true"}

```javascript
import React from 'react';
import {View, Text, Image, StyleSheet} from 'react-native';

export default function UserProfile() {
    return (
        <View style={styles.container}>
            <Image
                source={{uri: 'https://via.placeholder.com/150'}}
                style={styles.avatar}
            />

            <View style={styles.infoContainer}>
                <Text style={styles.username}>Jean Dupont</Text>
                <Text style={styles.bio}>
                    Développeur Passionné en formation CDA.
                    J'apprends React Native !
                </Text>
            </View>
        </View>
    );
}

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f5f5f5',
        alignItems: 'center',
        justifyContent: 'center',
    },
    avatar: {
        width: 100,
        height: 100,
        borderRadius: 50,
        marginBottom: 20,
    },
    infoContainer: {
        paddingHorizontal: 20,
        alignItems: 'center',
    },
    username: {
        fontSize: 24,
        fontWeight: 'bold',
        color: '#333',
        marginBottom: 10,
    },
    bio: {
        fontSize: 16,
        color: '#666',
        textAlign: 'center',
    },
});
```

---

## Auto-évaluation

Testez vos connaissances avant de passer au module suivant.

### QCM

**1. Quelle balise React Native remplace la balise `<div>` du HTML ?**

1. `<Container>`
2. `<Div>`
3. `<View>`
4. `<Block>`

**2. Que signifie l'acronyme JSI dans la nouvelle architecture ?**

1. Java Script Interpreter
2. JavaScript Interface
3. Just System Integration
4. JSON Serialized Input

**3. Par défaut, quelle est la direction de `flexDirection` dans React Native ?**

1. `row` (ligne)
2. `column` (colonne)
3. `row-reverse`
4. Il n'y a pas de Flexbox en React Native

### Questions Ouvertes

**4. Expliquez avec vos mots la différence principale entre une "Webview" et "React Native".**

**5. Pourquoi utilisons-nous le composant `<Text>` au lieu d'écrire simplement des chaînes de caractères dans
une `<View>` ?**

### Correction Auto-évaluation {collapsible="true"}
**Réponses QCM :**
1. **3** (`<View>`)
2. **2** (JavaScript Interface)
3. **2** (`column` - C'est la différence majeure avec le Web car sur mobile, on scrolle verticalement).


**Réponses Questions Ouvertes :**

4. Une **Webview** affiche une page web dans un navigateur sans interface. **React Native** utilise JavaScript pour
    piloter de vrais composants natifs (UI native), offrant ainsi de meilleures performances et une ergonomie plus
    naturelle.

5. Dans le monde natif (Android/iOS), une "Vue" (conteneur) ne sait pas rendre du texte. Seuls des composants
    spécifiques (`TextView`, `UILabel`) savent dessiner des lettres. React Native force cette contrainte via le
    composant `Text`. Si vous mettez du texte brut dans une `View`, l'application plantera avec l'erreur suivante :
```
Text strings must be rendered within a <Text> component
```

---

## Conclusion

Dans ce Module 0, nous avons posé les fondations théoriques. Vous savez maintenant que React Native n'est pas une "page
web magique", mais un pilote sophistiqué de composants natifs. Vous avez appris à traduire votre pensée "Web" en
pensée "Mobile" (`div` -> `View`).

Dans le prochain module, nous passerons à la pratique pure : installation des outils, création du projet avec Expo, et
premier lancement sur votre téléphone !

## Projets suggérés

* **Niveau Débutant (Recherche) :** Allez sur le site "React Native Showcase" et identifiez 3 applications que vous
  utilisez au quotidien qui sont faites en React Native. Essayez de repérer des comportements UI qui trahissent (ou non)
  l'utilisation de cette technologie.
* **Niveau Intermédiaire (Code Mental) :** Prenez une capture d'écran de l'application "Calculatrice" de votre
  téléphone. Sur papier ou tableau blanc, dessinez les rectangles qui représenteraient les `<View>` et les `<Text>`, et
  imaginez comment vous organiseriez le Flexbox (Lignes vs Colonnes).