# Module 5 : Listes Hautes Performances

Bonjour les "Data Scrollers" ! 📜

C'est ici que l'on sépare les applications "jouets" des applications professionnelles.
Afficher 10 éléments, c'est facile. Afficher 10 000 éléments avec des images, des vidéos et des animations, tout en
gardant un scroll fluide à 60 images par seconde, c'est un art.

Sur le Web, le navigateur gère beaucoup de choses pour nous (le DOM est optimisé). Sur mobile, la mémoire est limitée.
Si vous essayez d'afficher 1000 vues en même temps, votre téléphone va chauffer et l'application va crasher ("Out Of
Memory").

Dans ce module, nous allons apprendre la **Virtualisation**.

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Comprendre pourquoi la méthode `.map()` (classique React Web) est dangereuse sur mobile.
* Utiliser `FlatList` pour gérer des listes infinies.
* Implémenter `FlashList` (la solution de Shopify) pour des performances extrêmes.
* Utiliser la **mémoïsation** pour éviter les rendus inutiles dans les listes.

---

## 1. Le Problème du `.map()`

### Introduction : L'analogie du Rouleau de Papyrus

Imaginez que vous deviez lire un livre de 1000 pages.

* **Approche `.map()` :** Vous déroulez un immense rouleau de papyrus de 5 kilomètres de long dans votre salon. Tout est
  ouvert, tout occupe de la place, même ce que vous ne lisez pas. Votre salon explose.
* **Approche Virtualisée :** Vous avez un livre. Vous ne voyez que 2 pages à la fois (la "fenêtre"). Quand vous tournez
  la page, le contenu change, mais le livre garde la même taille dans vos mains.

### Théorie

En React Web, on fait souvent :

```javascript
// A NE PAS FAIRE SUR MOBILE POUR DES GRANDES LISTES
<ScrollView>
    {users.map(user => <UserRow key={user.id} user={user}/>)}
</ScrollView>
```

Cela demande à React Native de créer immédiatement les vues natives pour **tous** les utilisateurs. Si vous avez 5000
contacts, c'est 5000 `View` + 5000 `Text` + 5000 `Image` chargés en RAM. C'est la mort de l'app.

### Diagramme : Rendering vs Windowing

```plantuml
@startuml
skinparam packageStyle rectangle

package "Approche .map() / ScrollView" {
    [Item 1] 
    [Item 2]
    [Item 3]
    [Item 4]
    [Item 5 (Hors écran)]
    [Item 6 (Hors écran)]
    [Item 7 (Hors écran)]
    
    note right of [Item 7 (Hors écran)] : Tout est rendu en mémoire.\nConsommation RAM : MAX
}

package "Approche Virtualisée (FlatList)" {
    rectangle "Fenêtre Visible (Viewport)" {
        [Item 1]
        [Item 2]
        [Item 3]
    }
    
    note right of [Item 3] : Seul ce qui est visible\n(ou presque) existe en mémoire.
}
@enduml
```

---

## 2. Le Standard : `FlatList`

### Introduction

`FlatList` est le composant natif de React Native pour gérer les listes. Il ne rend que les éléments visibles à
l'écran (et un petit tampon juste avant/après pour que le scroll soit fluide). Quand un élément sort de l'écran, sa
mémoire est libérée (ou recyclée).

### Les 3 Piliers de la FlatList

1. **data** : Le tableau de données brutes (Array).
2. **renderItem** : Une fonction qui explique comment dessiner **UNE** ligne.
3. **keyExtractor** : Une fonction qui donne un ID unique à chaque ligne (crucial pour que React sache quoi mettre à
   jour).

### Exemple de Code

```javascript
import {FlatList, View, Text, StyleSheet} from 'react-native';

const DATA = [
    {id: '1', title: 'Premier Item'},
    {id: '2', title: 'Deuxième Item'},
    {id: '3', title: 'Troisième Item'},
    // ... imaginez 1000 items
];

// Le composant pour UNE ligne
const Item = ({title}) => (
    <View style={styles.item}>
        <Text style={styles.title}>{title}</Text>
    </View>
);

export default function MyList() {
    return (
        <FlatList
            data={DATA}
            // On déstructure l'objet { item }
            renderItem={({item}) => <Item title={item.title}/>}
            keyExtractor={item => item.id}
        />
    );
}

const styles = StyleSheet.create({
    item: {padding: 20, borderBottomWidth: 1, borderBottomColor: '#ccc'},
    title: {fontSize: 18},
});
```

### Exercice 1 : Liste de Contacts

Créez une liste de 20 contacts fictifs (Tableau d'objets `{ id, name, phone }`).
Affichez-les dans une `FlatList`. Chaque ligne doit afficher le nom en gras et le téléphone en gris en dessous.

### Correction exercice 1

{collapsible="true"}

```javascript
import React from 'react';
import {FlatList, View, Text, StyleSheet, SafeAreaView} from 'react-native';

const CONTACTS = Array.from({length: 20}, (_, i) => ({
    id: i.toString(),
    name: `Contact ${i + 1}`,
    phone: `06 00 00 00 ${i < 10 ? '0' + i : i}`
}));

export default function ContactList() {
    return (
        <SafeAreaView style={{flex: 1}}>
            <FlatList
                data={CONTACTS}
                keyExtractor={(item) => item.id}
                renderItem={({item}) => (
                    <View style={styles.row}>
                        <Text style={styles.name}>{item.name}</Text>
                        <Text style={styles.phone}>{item.phone}</Text>
                    </View>
                )}
            />
        </SafeAreaView>
    );
}

const styles = StyleSheet.create({
    row: {padding: 15, borderBottomWidth: 1, borderColor: '#eee'},
    name: {fontSize: 18, fontWeight: 'bold'},
    phone: {color: 'gray', marginTop: 5}
});
```

---

## 3. Le Challenger : `FlashList` (Shopify)

### Introduction : Le Recyclage

`FlatList` est bien, mais elle a un défaut : elle détruit les vues qui sortent de l'écran et en recrée de nouvelles pour
celles qui entrent. Créer une vue coûte cher au processeur.

Shopify (qui utilise React Native massivement) a créé **FlashList**.
Leur idée : **Ne rien détruire.**
Quand la ligne "A" sort de l'écran par le haut, on prend sa coquille vide (`View`, `Text`), on la déplace tout en bas,
et on change juste le texte à l'intérieur pour afficher la ligne "Z". C'est le **Recyclage de Vues** (View Recycling),
une technique issue du monde natif Android (RecyclerView).

<note>
    <strong>Performance :</strong> FlashList peut être jusqu'à 5x plus rapide que FlatList sur les petits appareils Android. C'est le nouveau standard recommandé par Expo.
</note>

### Diagramme de Recyclage

```plantuml
@startuml
skinparam stateMessageAlign center

state "Écran Visible" as Screen {
    state "Ligne 2"
    state "Ligne 3"
    state "Ligne 4"
}

state "Pool de Recyclage" as Pool

state "Ligne 1" as L1
L1 --> Pool : Sort de l'écran (Haut)
Pool --> L1 : Change données -> Devient "Ligne 5"
L1 --> Screen : Rentre dans l'écran (Bas)

note right of Pool : Les composants UI ne sont pas détruits.\nIls sont réutilisés.
@enduml
```

### Mise en Pratique : `estimatedItemSize`

Pour que FlashList fonctionne, elle doit savoir combien mesure une ligne *avant* de l'afficher (pour calculer la barre
de scroll). C'est la prop `estimatedItemSize`.

```javascript
// Installation : npx expo install @shopify/flash-list
import {FlashList} from "@shopify/flash-list";

<FlashList
    data={DATA}
    renderItem={renderItem}
    estimatedItemSize={100} // Ma ligne fait environ 100px de haut
/>
```

---

## TP Guidé : Le "Crypto Ticker" (1000 items)

Nous allons simuler une application de trading affichant 1000 crypto-monnaies. Nous utiliserons `FlashList` pour
garantir la fluidité.

### Étape 1 : Génération de Données (Mock)

Nous allons créer une fonction pour générer un gros tableau.

```javascript
const generateData = (count) => {
    return new Array(count).fill(0).map((_, i) => ({
        id: i.toString(),
        symbol: `CRYPTO-${i}`,
        price: (Math.random() * 1000).toFixed(2),
        change: (Math.random() * 10 - 5).toFixed(2) // Entre -5% et +5%
    }));
};
const COINS = generateData(1000);
```

### Étape 2 : Le Composant Ligne (Optimisé)

Nous allons utiliser `React.memo`. Cela dit à React : "Si les props (le prix, le nom) n'ont pas changé, ne redessine pas
cette ligne, même si le parent bouge". C'est crucial dans les listes.

```javascript
import React, {memo} from 'react';
import {View, Text, StyleSheet} from 'react-native';

// On enveloppe le composant dans memo()
const CoinRow = memo(({item}) => {
    const isPositive = parseFloat(item.change) > 0;

    return (
        <View style={styles.row}>
            <View>
                <Text style={styles.symbol}>{item.symbol}</Text>
            </View>
            <View style={{alignItems: 'flex-end'}}>
                <Text style={styles.price}>${item.price}</Text>
                <Text style={{color: isPositive ? 'green' : 'red'}}>
                    {item.change}%
                </Text>
            </View>
        </View>
    );
});

const styles = StyleSheet.create({
    row: {
        flexDirection: 'row',
        justifyContent: 'space-between',
        padding: 15,
        borderBottomWidth: 1,
        borderColor: '#f0f0f0',
        height: 70 // Hauteur fixe aide FlashList
    },
    symbol: {fontWeight: 'bold', fontSize: 16},
    price: {fontWeight: 'bold'}
});
```

### Étape 3 : Assemblage avec FlashList

Installez `@shopify/flash-list` et assemblez le tout.

### Correction Complète du TP

{collapsible="true"}

```javascript
import React, {useMemo} from 'react';
import {View, Text, StyleSheet, SafeAreaView} from 'react-native';
import {FlashList} from '@shopify/flash-list';

// 1. Génération données
const generateData = (count) => {
    return new Array(count).fill(0).map((_, i) => ({
        id: i.toString(),
        symbol: `COIN-${i + 1}`,
        name: `Crypto Currency ${i + 1}`,
        price: (Math.random() * 5000).toFixed(2),
        change: (Math.random() * 20 - 10).toFixed(2)
    }));
};

// 2. Composant Ligne Mémoïsé
const CoinRow = React.memo(({item}) => {
    const isUp = parseFloat(item.change) > 0;
    return (
        <View style={styles.row}>
            <View style={styles.leftCol}>
                <View style={styles.iconPlaceholder}/>
                <View>
                    <Text style={styles.symbol}>{item.symbol}</Text>
                    <Text style={styles.name}>{item.name}</Text>
                </View>
            </View>
            <View style={styles.rightCol}>
                <Text style={styles.price}>${item.price}</Text>
                <Text style={[styles.change, {color: isUp ? '#4caf50' : '#f44336'}]}>
                    {isUp ? '▲' : '▼'} {item.change}%
                </Text>
            </View>
        </View>
    );
});

export default function CryptoMarket() {
    // On génère les données une seule fois
    const data = useMemo(() => generateData(2000), []);

    return (
        <SafeAreaView style={styles.container}>
            <View style={styles.header}>
                <Text style={styles.headerTitle}>Marché (2000 items)</Text>
            </View>

            <View style={{flex: 1, width: '100%'}}>
                <FlashList
                    data={data}
                    renderItem={({item}) => <CoinRow item={item}/>}
                    estimatedItemSize={70} // La hauteur de mon style 'row'
                    keyExtractor={item => item.id}
                />
            </View>
        </SafeAreaView>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1, backgroundColor: 'white'},
    header: {padding: 20, borderBottomWidth: 1, borderColor: '#eee'},
    headerTitle: {fontSize: 24, fontWeight: 'bold'},
    row: {
        height: 70, // Important pour l'estimation
        flexDirection: 'row',
        justifyContent: 'space-between',
        alignItems: 'center',
        paddingHorizontal: 20,
        borderBottomWidth: 1,
        borderColor: '#f5f5f5'
    },
    leftCol: {flexDirection: 'row', alignItems: 'center'},
    iconPlaceholder: {width: 40, height: 40, borderRadius: 20, backgroundColor: '#eee', marginRight: 10},
    symbol: {fontWeight: 'bold', fontSize: 16},
    name: {color: 'gray', fontSize: 12},
    rightCol: {alignItems: 'flex-end'},
    price: {fontWeight: 'bold', fontSize: 16},
    change: {fontSize: 12, fontWeight: 'bold'}
});
```

---

## Auto-évaluation

### QCM

**1. Pourquoi `.map()` est-il déconseillé pour les longues listes en React Native ?**

1. Parce que c'est une vieille syntaxe JavaScript.
2. Parce qu'il ne permet pas d'afficher des images.
3. Parce qu'il rend tous les éléments en mémoire simultanément, causant des problèmes de performance.

**2. À quoi sert la prop `keyExtractor` dans une FlatList/FlashList ?**

1. À permettre à React de différencier les éléments pour optimiser les mises à jour (réordonnancement, suppression).
2. À extraire des clés de sécurité pour l'API.
3. À trier la liste par ordre alphabétique.

**3. Quelle est la différence majeure entre `FlatList` et `FlashList` ?**

1. `FlashList` recycle les composants (instances) au lieu de les détruire et recréer, ce qui améliore les performances.
2. `FlashList` utilise Flash Player pour le rendu.
3. `FlashList` ne supporte pas le scroll horizontal.

### Questions Ouvertes

**4. Qu'est-ce que la "Virtualisation" dans le contexte des listes mobiles ?**

**5. Pourquoi la propriété `estimatedItemSize` est-elle obligatoire (ou fortement recommandée) dans `FlashList` ?**

### Correction Auto-évaluation {collapsible="true"}

**Réponses QCM :**

1. **3** (Surcharge mémoire).
2. **1** (Gestion du DOM virtuel et réconciliation).
3. **1** (Le recyclage est la clé de la performance native).

**Réponses Questions Ouvertes :**

4. La virtualisation est une technique consistant à ne rendre dans le DOM (ou la hiérarchie de vues natives) que les
   éléments actuellement visibles dans la fenêtre de l'utilisateur ("viewport"). Les éléments hors champ n'existent
   pas ou sont désactivés pour économiser la RAM et le CPU.
5. `FlashList` en a besoin pour calculer la taille totale de la barre de défilement (scrollbar) avant même d'avoir
     rendu les éléments. Sans cela, la barre de scroll sauterait et la position serait imprécise lors du chargement
     initial.

---

## Conclusion

Vous savez maintenant gérer l'affichage de données massives.
`FlatList` est votre outil quotidien. `FlashList` est votre arme secrète pour la performance.

Rappelez-vous : Sur mobile, la ressource la plus précieuse est la mémoire (RAM) et le temps CPU. Ne gâchez pas les
ressources en affichant ce que l'utilisateur ne regarde pas.

Dans le prochain module, nous allons connecter ces écrans entre eux. Comment passer de la liste des cryptos au détail
d'une crypto ? Rendez-vous au Module 6 : **Navigation par Fichiers**.

## Projets suggérés

* **Niveau Débutant :** Créez une "ToDo List" simple avec `FlatList`. Ajoutez un bouton pour ajouter une tâche au
  tableau et vérifiez qu'elle apparaît bien en bas.
* **Niveau Intermédiaire :** Créez une application "Pokedex". Récupérez les 151 premiers Pokémon via l'API (pokeapi.co),
  affichez-les dans une `FlashList` avec 2 colonnes (`numColumns={2}`). Utilisez `expo-image` pour les sprites.