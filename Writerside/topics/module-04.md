# Module 4 : Gestion Optimisée des Assets (Images & Fonts)

Bonjour les artistes du code !

Une application avec juste des carrés gris et du texte système (Arial/Roboto), c'est fonctionnel, mais c'est triste.
Pour créer une expérience utilisateur (UX) mémorable, vous avez besoin de visuels percutants et d'une typographie de
marque.

Cependant, **les images sont la cause n°1 des problèmes de performance** sur mobile.
Une image 4K mal gérée peut faire planter une application ("Out Of Memory") ou geler le scroll.

Dans ce module, nous allons apprendre à manipuler les médias comme des pros : beaux, rapides, et légers.

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Comprendre pourquoi le composant `<Image>` standard est insuffisant pour la production.
* Utiliser `expo-image` pour le caching, le preloading et les placeholders (Blurhash).
* Charger des polices personnalisées (Google Fonts) sans "saut d'interface" (Layout Shift).
* Intégrer des icônes vectorielles (SVG) nettes à n'importe quelle échelle.

---

## 1. Images : `expo-image` vs `<Image>`

### Introduction : Le Livreur de Pizza vs Le Traiteur

* **`<Image>` (React Native Standard) :** C'est un livreur de pizza basique. Il va chercher l'image sur le serveur et
  vous la donne. Si vous redemandez la même image 5 minutes après, il retourne souvent la chercher au serveur (selon la
  config headers). Il n'est pas très doué pour gérer les transitions douces.
* **`expo-image` :** C'est un service de traiteur de luxe. Il va chercher l'image, la garde au chaud dans sa cuisine
  locale (Cache disque & mémoire), la sert avec une animation fluide, et peut même vous montrer un aperçu flou (
  Blurhash) en attendant que le plat principal soit prêt.

### Théorie : Pourquoi changer ?

Sous le capot, `expo-image` utilise des librairies natives ultra-robustes (**Glide** sur Android et **SDWebImage** sur
iOS).
Ces librairies gèrent :

1. **Le Cache :** Sauvegarde l'image sur le téléphone. Si l'utilisateur revient hors-ligne, l'image est là.
2. **Le Downsampling :** Si vous affichez une image 4K dans une vignette de 100x100px, la librairie la redimensionne en
   mémoire pour ne pas tuer la RAM.
3. **Le Threading :** Le décodage de l'image (JPG -> Pixels) se fait hors du Thread UI. Zéro ralentissement.

### Diagramme de Performance

```plantuml
@startuml
skinparam sequenceMessageAlign center

participant "App (JS)" as App
participant "Native Image Loader\n(Glide/SDWebImage)" as Loader
participant "Network / Serveur" as Net
participant "Disque Local (Cache)" as Cache

App -> Loader : "Affiche image.jpg"
activate Loader

alt Image déjà en cache
    Loader -> Cache : Vérifie existence
    Cache --> Loader : Image trouvée !
    Loader --> App : Affiche immédiatement
else Image nouvelle
    Loader -> Net : Télécharge
    activate Net
    Net --> Loader : Données JPG
    deactivate Net
    Loader -> Cache : Sauvegarde copie
    Loader --> App : Affiche avec transition (Fade)
end

deactivate Loader
@enduml
```

### Mise en Pratique : Le Blurhash

Le "Blurhash" est une chaîne de caractères très courte (ex: `LEHV6nWB2yk8pyo0adR*.7kCMdnj`) qui représente une version
floue de votre image.
Au lieu d'afficher un fond blanc pendant le chargement, on affiche ce dégradé coloré. Ça donne une impression de vitesse
extrême.

<tabs>
<tab title="Code (expo-image)">

```javascript
// Installation : npx expo install expo-image
import {Image} from 'expo-image';
import {StyleSheet, View} from 'react-native';

const blurhash =
    '|rF?hV%2WCj[ayj[a|j[az_NaeWBj@ayfRayfQfQM{M|azj[azf6fQfQfQIpWXofj[ayj[j[fQayWCoeoeaya}j[ayfQa{oLj?j[WVj[ayayj[fQoff7azayj[ayj[j[ayofayayayj[fQj[ayayj[ayfjj[j[ayjuayj[';

export default function MyImage() {
    return (
        <View style={styles.container}>
            <Image
                style={styles.image}
                source="https://picsum.photos/seed/696/3000/2000"
                placeholder={{blurhash}} // L'aperçu magique
                contentFit="cover" // Remplacer resizeMode
                transition={1000} // Fondu d'une seconde à l'apparition
            />
        </View>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1, alignItems: 'center', justifyContent: 'center'},
    image: {flex: 1, width: '100%', backgroundColor: '#0553'},
});
```

</tab>
</tabs>

### Exercice 1 : Comparaison visuelle

Installez `expo-image` (`npx expo install expo-image`).
Affichez deux images côte à côte chargeant une grosse photo URL (ex: unsplash).

1. À gauche : Une `<Image />` standard.
2. À droite : Une `<Image />` de `expo-image` avec une transition de 2000ms.
   Rafraîchissez l'app. Que remarquez-vous sur l'apparition ?

### Correction exercice 1

{collapsible="true"}
> Vous remarquerez que l'image standard "pop" d'un coup (parfois par morceaux si la connexion est lente), ce qui est
> agressif pour l'œil.
> L'image `expo-image` apparaît avec un fondu doux (fade-in), rendant l'expérience beaucoup plus fluide et "premium". De
> plus, au deuxième chargement, `expo-image` sera instantanée grâce au cache disque agressif.

---

## 2. Typographie : Gérer les Fonts Custom

### Introduction : Le FOUT

Dans le web, on connait le FOUT (Flash of Unstyled Text). Le texte apparaît en Times New Roman, puis "saute" en Roboto
une seconde plus tard.
Sur mobile, c'est interdit. C'est moche et ça fait "bug".
React Native préfère ne rien afficher tant que la police n'est pas chargée, ou garder l'écran de démarrage (Splash
Screen) affiché.

### La méthode Expo

Expo fournit un hook `useFonts` qui gère le chargement asynchrone des fichiers de police (depuis `assets/fonts` ou
Google Fonts).

<note>
    <strong>Bonne pratique :</strong> On empêche le Splash Screen de disparaître tant que les fonts ne sont pas prêtes. Une fois chargées, on cache le Splash Screen.
</note>

### Mise en Pratique

```javascript
// npx expo install expo-font @expo-google-fonts/inter expo-splash-screen
import {useCallback} from 'react';
import {Text, View, StyleSheet} from 'react-native';
import {useFonts} from 'expo-font';
import * as SplashScreen from 'expo-splash-screen';
import {Inter_900Black} from '@expo-google-fonts/inter';

// On dit au système : "Attends, ne cache pas le splash screen tout de suite"
SplashScreen.preventAutoHideAsync();

export default function App() {
    // Chargement des polices
    const [fontsLoaded, fontError] = useFonts({
        'Inter-Black': Inter_900Black,
        // On peut aussi charger des fichiers locaux : 
        // 'MaSuperFont': require('./assets/fonts/MaSuperFont.ttf'),
    });

    const onLayoutRootView = useCallback(async () => {
        if (fontsLoaded || fontError) {
            // C'est bon, on peut révéler l'app
            await SplashScreen.hideAsync();
        }
    }, [fontsLoaded, fontError]);

    if (!fontsLoaded && !fontError) {
        return null; // On n'affiche rien tant que ça charge (le splash est devant)
    }

    return (
        <View style={styles.container} onLayout={onLayoutRootView}>
            <Text style={{fontFamily: 'Inter-Black', fontSize: 30}}>
                Inter Black Font
            </Text>
            <Text>Font système par défaut</Text>
        </View>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1, justifyContent: 'center', alignItems: 'center'},
});
```

---

## 3. Vecteurs et SVG : Netteté infinie

### Introduction : Bitmap vs Vecteur

* **Bitmap (PNG/JPG) :** Grille de pixels. Si on zoome, ça pixelise. C'est lourd.
* **Vecteur (SVG) :** Formules mathématiques ("Trace une ligne du point A au point B"). C'est infiniment zoomable et
  très léger.

React Native ne comprend pas la balise `<svg>` du HTML. Il faut utiliser une librairie : `react-native-svg`.

### Utilisation simple (Icônes)

Pour des icônes standards, Expo intègre `@expo/vector-icons` (qui sont des polices de caractères vectorielles, comme
FontAwesome).

```javascript
import {Ionicons} from '@expo/vector-icons';

<Ionicons name="md-checkmark-circle" size={32} color="green"/>
```

### Utilisation avancée (Illustrations Custom)

Si votre designer vous donne un logo complexe en SVG.
Vous pouvez le convertir en composant React Native (via des outils comme SVGR) ou utiliser le composant `Svg` et `Path`
de la librairie.

```javascript
// npx expo install react-native-svg
import Svg, {Circle, Rect} from 'react-native-svg';

<Svg height="50%" width="50%" viewBox="0 0 100 100">
    <Circle cx="50" cy="50" r="45" stroke="blue" strokeWidth="2.5" fill="green"/>
    <Rect x="15" y="15" width="70" height="70" stroke="red" strokeWidth="2" fill="yellow"/>
</Svg>
```

---

## TP Guidé : La Carte Postale "Voyage"

Nous allons créer une carte "Destination de rêve" qui utilise une police custom pour le titre, une image optimisée avec
blurhash, et une icône vectorielle pour le bouton "Favori".

### Pré-requis

Installez les dépendances :

```bash
npx expo install expo-image expo-font @expo-google-fonts/pacifico expo-splash-screen @expo/vector-icons
```

*(Note : La police 'Pacifico' donne un look vacancier sympa)*

### Étape 1 : Setup du chargement des Fonts

Dans `App.js`, configurez le chargement de la police `Pacifico_400Regular`.

### Étape 2 : Le Composant Carte

Créez une vue avec :

* Une `<Image>` (expo-image) qui prend une hauteur définie (ex: 250). Utilisez une photo de plage (Unsplash).
* Un titre en dessous utilisant `fontFamily: 'Pacifico_400Regular'`.
* Une icône "Heart" (`@expo/vector-icons`) positionnée en **absolu** sur l'image en haut à droite.

### Étape 3 : Styles et Transitions

Ajoutez `transition={1000}` à l'image et un `contentFit="cover"`.

### Correction Complète du TP

{collapsible="true"}

```javascript
import {useCallback} from 'react';
import {View, Text, StyleSheet, SafeAreaView} from 'react-native';
import {Image} from 'expo-image';
import {useFonts, Pacifico_400Regular} from '@expo-google-fonts/pacifico';
import * as SplashScreen from 'expo-splash-screen';
import {Ionicons} from '@expo/vector-icons';

SplashScreen.preventAutoHideAsync();

// Un hash généré sur le site blurha.sh pour une image bleue/plage
const blurhash = 'L6PZfSi_.AyE_3t7t7R**0o#DgR4';

export default function App() {
    const [fontsLoaded] = useFonts({
        Pacifico_400Regular,
    });

    const onLayoutRootView = useCallback(async () => {
        if (fontsLoaded) {
            await SplashScreen.hideAsync();
        }
    }, [fontsLoaded]);

    if (!fontsLoaded) return null;

    return (
        <SafeAreaView style={styles.container} onLayout={onLayoutRootView}>
            <View style={styles.card}>
                {/* Conteneur Image */}
                <View style={styles.imageContainer}>
                    <Image
                        style={styles.image}
                        source="https://images.unsplash.com/photo-1507525428034-b723cf961d3e"
                        placeholder={{blurhash}}
                        contentFit="cover"
                        transition={1000}
                    />
                    {/* Icône SVG par dessus */}
                    <View style={styles.iconBadge}>
                        <Ionicons name="heart" size={24} color="white"/>
                    </View>
                </View>

                {/* Texte avec Font Custom */}
                <View style={styles.textContainer}>
                    <Text style={styles.title}>Bora Bora</Text>
                    <Text style={styles.desc}>
                        Profitez du sable blanc et de l'eau turquoise.
                    </Text>
                </View>
            </View>
        </SafeAreaView>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1, backgroundColor: '#f0f0f0', justifyContent: 'center', padding: 20},
    card: {
        backgroundColor: 'white',
        borderRadius: 20,
        overflow: 'hidden', // Important pour que l'image respecte les bords ronds du parent
        elevation: 5,
        shadowColor: '#000',
        shadowOpacity: 0.2,
        shadowRadius: 10,
    },
    imageContainer: {position: 'relative'}, // Pour le position absolute de l'icone
    image: {width: '100%', height: 250},
    iconBadge: {
        position: 'absolute',
        top: 15,
        right: 15,
        backgroundColor: 'rgba(0,0,0,0.3)',
        borderRadius: 20,
        padding: 8,
    },
    textContainer: {padding: 20},
    title: {
        fontFamily: 'Pacifico_400Regular',
        fontSize: 32,
        color: '#0099cc',
        marginBottom: 10,
    },
    desc: {fontSize: 16, color: '#555', lineHeight: 24},
});
```

---

## Auto-évaluation

### QCM

**1. Quel est l'avantage principal de `expo-image` par rapport au composant `<Image>` standard ?**

1. Il permet de dessiner sur l'image.
2. Il gère mieux le cache, les performances mémoire et les transitions.
3. Il est développé par Facebook directement.

**2. Qu'est-ce que le "Blurhash" ?**

1. Une technique pour flouter les visages automatiquement.
2. Une chaîne de caractères courte représentant une version très légère et floue de l'image, utilisée comme placeholder.
3. Un filtre Instagram intégré à Expo.

**3. Pourquoi utilise-t-on `SplashScreen.preventAutoHideAsync()` lors du chargement des polices ?**

1. Pour empêcher l'application de planter.
2. Pour éviter que l'utilisateur ne voie le texte changer de police (FOUT) ou les éléments bouger brutalement.
3. Pour afficher une publicité au démarrage.

### Questions Ouvertes

**4. Expliquez le concept de "Layout Shift" causé par les polices et comment l'éviter.**

**5. Dans quel cas préférerez-vous utiliser un SVG plutôt qu'une image PNG ?**

### Correction Auto-évaluation {collapsible="true"}

**Réponses QCM :**

1. **2** (Performance et Cache sont les clés).
2. **2** (C'est un placeholder esthétique et ultra-léger).
3. **2** (Pour une expérience utilisateur fluide et professionnelle).

**Réponses Questions Ouvertes :**

4. Le Layout Shift arrive quand le texte s'affiche d'abord avec une police système (ex: Arial), puis la police custom
   charge et remplace la première. Comme les lettres n'ont pas la même largeur, tout le texte bouge, les lignes se
   décalent, et les boutons peuvent changer de place sous le doigt de l'utilisateur. On l'évite en cachant l'
   application derrière le Splash Screen jusqu'à ce que les polices soient prêtes.
5. On utilise du SVG pour des illustrations simples (logos, icônes) qui doivent rester parfaitement nettes peu importe
     la taille de l'écran ou le niveau de zoom, et qui doivent être légères. Le PNG est réservé aux photos complexes.

---

## Conclusion

Vous avez transformé votre application "brute" en une application "raffinée".

* Les images chargent vite et joliment (`expo-image`).
* La typographie renforce l'identité de marque (`expo-font`).
* Les icônes sont nettes (`svg`).

Ce sont ces détails qui font la différence entre une "app d'école" et une "app du Store".

Dans le prochain module, nous allons attaquer un gros morceau : afficher beaucoup, beaucoup de données. Comment afficher
une liste de 1000 produits sans que le téléphone ne prenne feu ? Réponse au Module 5 : **Listes Hautes Performances**.

## Projets suggérés

* **Niveau Débutant :** Créez une page "Biographie" avec votre photo de profil (ronde, avec un blurhash), votre nom dans
  une police manuscrite, et 3 icônes de réseaux sociaux (LinkedIn, Github, Twitter) en bas.
* **Niveau Intermédiaire :** Créez une galerie d'images. Récupérez une liste d'URLs (via une API comme Picsum ou
  Unsplash), et affichez-les dans une grille. Utilisez `expo-image` pour que le scroll reste fluide même avec 50 images.