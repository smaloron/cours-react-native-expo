# Module 6 : Navigation par Fichiers (File-based Routing)

Jusqu'à présent, nous avions une application d'une seule page. C'est sympa, mais un peu limité.
Dans une vraie application, on clique sur un produit, on ouvre une page de détails, on revient en arrière, on change
d'onglet...

Pendant des années, React Native utilisait une approche "Impérative" (React Navigation) : on définissait un immense
fichier de configuration JS pour lister toutes les routes. C'était lourd et complexe.

Depuis 2023, **Expo Router** change la donne. Il s'inspire du Web (Next.js) : **L'arborescence de vos fichiers EST l'
architecture de votre application.**

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Comprendre le routing basé sur les fichiers (File-based routing).
* Utiliser le dossier `app/` et le fichier spécial `_layout.js`.
* Créer des routes dynamiques avec des crochets `[id].js`.
* Mettre en place une navigation mixte complexe : Des Onglets (Tabs) contenant des Piles (Stacks).

---

## 1. Le Concept : Vos fichiers sont vos URLs

### Introduction : Le GPS automatique

Imaginez que pour aller dans la cuisine, vous deviez d'abord déclarer au cadastre : "La pièce Cuisine se trouve aux
coordonnées X,Y et est accessible depuis le Salon". C'est l'ancienne méthode.

Avec **Expo Router**, c'est plus simple : Si vous construisez une pièce et que vous écrivez "Cuisine" sur la porte, elle
existe.

* Fichier `app/home.js` -> URL `/home`
* Fichier `app/settings.js` -> URL `/settings`

### Théorie : La correspondance Fichier-Écran

Expo Router scanne votre dossier `app/` et génère la navigation automatiquement.

* `index.js` : C'est la racine `/` (l'écran d'accueil du dossier).
* `_layout.js` : C'est le cadre qui entoure les pages (Barre de titre, Onglets).
* `[slug].js` : C'est une route dynamique (ex: `/user/12`, `/user/45`).

### Diagramme de correspondance

```plantuml
@startuml
skinparam fileStyle rectangle

package "Dossier /app" {
    file "index.js" as Index
    file "profile.js" as Profile
    folder "shop" {
        file "index.js" as ShopIndex
        file "[id].js" as ShopDetail
    }
}

package "Application (Écrans)" {
    rectangle "Écran Accueil (/)" as ScreenHome
    rectangle "Écran Profil (/profile)" as ScreenProfile
    rectangle "Liste Produits (/shop)" as ScreenShop
    rectangle "Détail Produit (/shop/42)" as ScreenDetail
}

Index --> ScreenHome
Profile --> ScreenProfile
ShopIndex --> ScreenShop
ShopDetail --> ScreenDetail

@enduml
```

---

## 2. Le Maître du Jeu : `_layout.js`

### Introduction : Le Cadre Photo

Une application, c'est souvent : une barre en haut (Header) et du contenu qui change au milieu.
Si vous copiez-collez le Header dans chaque fichier, c'est pénible.

Le fichier `_layout.js` est le **parent**. Il reste affiché, et il affiche l'écran enfant à l'intérieur d'un composant
spécial appelé `<Slot />` (ou via des composants configurés comme `<Stack>` ou `<Tabs>`).

### Exemple de Stack (Pile de cartes)

La navigation la plus courante est la **Stack**. On empile les écrans les uns sur les autres. On peut faire "Retour"
pour dépiler.

```javascript
// app/_layout.js
import {Stack} from 'expo-router';

export default function Layout() {
    return (
        <Stack
            screenOptions={{
                headerStyle: {backgroundColor: '#f4511e'},
                headerTintColor: '#fff',
            }}
        >
            {/* On peut configurer des écrans spécifiques, ou laisser par défaut */}
            <Stack.Screen name="index" options={{title: 'Accueil'}}/>
            <Stack.Screen name="details" options={{title: 'Détails'}}/>
        </Stack>
    );
}
```

### Le Lien (`Link`)

Pour naviguer, on n'utilise pas `navigation.navigate('Nom')` comme avant, mais un composant web-like : `<Link>`.

```javascript
// app/index.js
import {Link} from 'expo-router';
import {View, Text} from 'react-native';

export default function Home() {
    return (
        <View>
            <Text>Bienvenue !</Text>
            {/* Redirection vers le fichier app/details.js */}
            <Link href="/details">Aller aux détails</Link>
        </View>
    );
}
```

---

## 3. Routes Dynamiques : `[id].js`

### Introduction

Vous avez une liste de 1000 produits. Vous n'allez pas créer 1000 fichiers.
Vous créez un seul fichier qui accepte un paramètre variable.

Le nom du fichier doit être entre crochets : `app/product/[id].js`.

### Récupérer le paramètre

Dans la page, on utilise le hook `useLocalSearchParams`.

```javascript
// app/product/[id].js
import {useLocalSearchParams, Stack} from 'expo-router';
import {View, Text} from 'react-native';

export default function ProductDetail() {
    const {id} = useLocalSearchParams(); // Récupère ce qu'il y a dans l'URL

    return (
        <View>
            {/* On peut même changer le titre du header dynamiquement */}
            <Stack.Screen options={{title: `Produit n°${id}`}}/>

            <Text>Affichage du détail pour l'ID : {id}</Text>
        </View>
    );
}
```

### Exercice 1 : Le Blog

Imaginez une structure de fichiers :

* `app/index.js`
* `app/blog/[slug].js`

Si je navigue vers l'URL `/blog/react-native-is-awesome`, que contiendra la variable `slug` dans le composant page ?

### Correction exercice 1

{collapsible="true"}
> La variable `slug` contiendra la chaîne de caractères `"react-native-is-awesome"`.
>
> ```javascript
> // Dans app/blog/[slug].js
> const { slug } = useLocalSearchParams();
> console.log(slug); // "react-native-is-awesome"
> ```

---

## 4. Architecture Avancée : Groupes et Tabs

### Introduction : Organiser le désordre

Parfois, vous voulez des onglets (Tabs) en bas.

* Onglet Accueil
* Onglet Paramètres

Mais dans l'onglet Accueil, si je clique sur un produit, je veux que la page produit s'ouvre **par-dessus** les
onglets (ou à l'intérieur, selon le choix UX).

Pour organiser cela sans que l'URL ne devienne bizarre (ex: `/tabs/home/details`), on utilise des **Groupes**.
Un dossier dont le nom est entre parenthèses `(nom)` est **invisible** dans l'URL. Il sert juste à organiser les
fichiers.

### Structure "Pro" (Tabs avec Stacks)

C'est le pattern le plus demandé en entreprise.

Structure de fichiers recommandée :

```text
app/
├── (tabs)/          <-- Groupe (invisible URL)
│   ├── _layout.js   <-- Configure le <Tabs>
│   ├── index.js     <-- 1er onglet (Accueil)
│   └── settings.js  <-- 2eme onglet (Réglages)
├── _layout.js       <-- Root (Stack globale)
└── details.js       <-- Page hors des onglets
```

### Diagramme d'Architecture

```plantuml
@startuml
skinparam packageStyle rectangle

package "Root Layout (Stack)" {
    package "(tabs) Group" {
        rectangle "Tab Bar (Bas de l'écran)" as TabBar
        rectangle "Index (Home)" as Home
        rectangle "Settings" as Settings
    }
    rectangle "Details Page" as Details
}

TabBar --> Home : Clique
TabBar --> Settings : Clique
Home --> Details : Push (Link)
Settings --> Details : Push (Link)

note right of Details : La page Details s'empile par-dessus\nla barre d'onglets (si configurée ainsi)
@enduml
```

---

## TP Guidé : Architecture Complète (Tabs + Stack interne)

Nous allons créer une application avec une barre de navigation en bas (2 onglets).
L'onglet "Home" contiendra une liste. Cliquer sur un élément ouvrira un détail tout en gardant la barre d'onglets
visible (Stack imbriquée dans un Tab).

### Étape 1 : Le Root Layout

Créez `app/_layout.js`. Il définit la structure globale. Ici, nous voulons juste afficher nos onglets.

```javascript
// app/_layout.js
import {Stack} from 'expo-router';

export default function RootLayout() {
    return (
        <Stack>
            {/* (tabs) correspond au dossier que nous allons créer */}
            <Stack.Screen name="(tabs)" options={{headerShown: false}}/>
        </Stack>
    );
}
```

### Étape 2 : Le Groupe Tabs

Créez un dossier `app/(tabs)`.
À l'intérieur, créez un `_layout.js` pour configurer la barre du bas.

```javascript
// app/(tabs)/_layout.js
import {Tabs} from 'expo-router';
import {Ionicons} from '@expo/vector-icons'; // Rappel Module 4 !

export default function TabsLayout() {
    return (
        <Tabs screenOptions={{tabBarActiveTintColor: 'blue'}}>
            <Tabs.Screen
                name="home"
                options={{
                    title: 'Accueil',
                    tabBarIcon: ({color}) => <Ionicons name="home" size={24} color={color}/>
                }}
            />
            <Tabs.Screen
                name="settings"
                options={{
                    title: 'Réglages',
                    tabBarIcon: ({color}) => <Ionicons name="settings" size={24} color={color}/>
                }}
            />
        </Tabs>
    );
}
```

### Étape 3 : Le Contenu des Onglets

Créez `app/(tabs)/settings.js` (contenu simple).
Créez `app/(tabs)/home.js`. Attention, ici nous voulons une **Stack à l'intérieur de l'onglet**.
Le plus simple avec Expo Router 2/3 est de tricher légèrement : le fichier `home.js` peut être l'index, et on navigue
vers une autre page.

Mais pour faire "pro", transformons `home` en dossier.

1. Renommez `app/(tabs)/home.js` en dossier `app/(tabs)/home/`.
2. Créez `app/(tabs)/home/_layout.js` (Une Stack !).
3. Créez `app/(tabs)/home/index.js` (La liste).
4. Créez `app/(tabs)/home/details.js` (Le détail).

C'est ce qu'on appelle le **Nesting** (Imbrication).

### Correction Complète du TP

{collapsible="true"}
> **Structure des fichiers :**
> * `app/_layout.js`
> * `app/(tabs)/_layout.js`
> * `app/(tabs)/settings.js`
> * `app/(tabs)/feed/_layout.js` (On renomme home en feed pour l'exemple)
> * `app/(tabs)/feed/index.js`
> * `app/(tabs)/feed/details.js`

<tabs>
<tab title="app/(tabs)/feed/_layout.js">

```javascript
import {Stack} from 'expo-router';

export default function FeedStack() {
    // Cette Stack est À L'INTÉRIEUR de l'onglet Feed
    return (
        <Stack>
            <Stack.Screen name="index" options={{title: 'Mon Flux'}}/>
            <Stack.Screen name="details" options={{title: 'Détail du Post'}}/>
        </Stack>
    );
}
```

</tab>
<tab title="app/(tabs)/feed/index.js">

```javascript
import {View, Text, Button} from 'react-native';
import {Link, useRouter} from 'expo-router';

export default function FeedIndex() {
    const router = useRouter();

    return (
        <View style={{flex: 1, justifyContent: 'center', alignItems: 'center'}}>
            <Text>Liste des news</Text>

            {/* Méthode 1 : Link */}
            <Link href="/(tabs)/feed/details" style={{color: 'blue', margin: 10}}>
                Voir Détail (Link)
            </Link>

            {/* Méthode 2 : Router Impératif */}
            <Button
                title="Voir Détail (Button)"
                onPress={() => router.push('/(tabs)/feed/details')}
            />
        </View>
    );
}
```

</tab>
</tabs>

---

## Auto-évaluation

### QCM

**1. Comment créer une route dynamique pour afficher le profil d'un utilisateur par son ID ?**


1. Créer un fichier `app/user/[id].js`.
2. Créer un fichier `app/user/{id}.js`.
3. Créer un fichier `app/user.js` et lire les props.

**2. À quoi sert un dossier dont le nom est entre parenthèses, comme `(tabs)` ?**

1. C'est un dossier de sauvegarde.
2. C'est un "Route Group" : il organise les fichiers sans ajouter de segment à l'URL.
3. C'est un dossier ignoré par Expo Router.

**3. Dans Expo Router, quel composant remplace le `navigation.navigate()` classique ?**

1. `<GoTo />`
2. `<Anchor />`
3. `<Link href="..." />`

### Questions Ouvertes

**4. Expliquez le rôle du fichier `_layout.js`.**

**5. Si je veux que ma page de détails s'affiche par-dessus la barre d'onglets (la cachant), où dois-je placer mon
fichier `details.js` dans l'arborescence ?**

### Correction Auto-évaluation {collapsible="true"}

**Réponses QCM :**

1. **1** (Les crochets `[]` définissent les paramètres dynamiques).
2. **2** (Groupes logiques).
3. **3** (Inspiré du web).

**Réponses Questions Ouvertes :**

4. `_layout.js` sert à définir une enveloppe (Wrapper) pour les routes d'un dossier. C'est là qu'on initialise les
   navigateurs (Stack, Tabs, Drawer) ou qu'on ajoute des éléments persistants (Headers, Context Providers) qui
   englobent les pages enfants.
5. Il faut placer `details.js` **en dehors** du groupe `(tabs)`, souvent à la racine `app/details.js` ou dans un autre
     groupe au même niveau que `(tabs)`. Ainsi, la navigation traitera `(tabs)` et `details` comme deux écrans d'une
     même Stack racine.

---

## Conclusion

Vous avez maintenant une application structurée, navigable et évolutive.
L'approche "File-based" d'Expo Router simplifie énormément la lecture du projet : regardez les dossiers, vous comprenez
l'application.

Dans le prochain module, nous allons connecter cette belle structure au monde extérieur. Comment faire pour que, si je
clique sur un lien `myapp://product/12` dans un email, mon application s'ouvre directement sur la bonne page ?
Réponse au Module 7 : **Deep Linking et URL Schemes**.

## Projets suggérés

* **Niveau Débutant :** Créez une app avec 2 pages : Accueil et "A propos". Ajoutez un lien sur l'accueil pour aller
  sur "A propos", et un bouton "Retour" (natif) sur la page "A propos".
* **Niveau Intermédiaire :** Reproduisez la navigation d'Instagram :
    * Onglets : Home, Search, Profile.
    * Sur Profile : Une grille de photos.
    * Clic sur photo -> Ouvre le détail de la photo (dans une Stack interne à l'onglet Profile).
    * Ajoutez un bouton "Settings" dans le Header du Profile qui ouvre une modale.