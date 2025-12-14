# Module 3 : Flexbox et Layout Mobile

Bonjour les architectes !

Dans le module précédent, nous avons allumé la lumière. Maintenant, il faut meubler la pièce.
Le plus grand défi du développement mobile, c'est la diversité des écrans. Un petit Android bon marché, un iPhone 15 Pro
Max géant, une tablette... Votre application doit être belle **partout**.

Oubliez le positionnement au pixel près ("je veux ce bouton à 150px du bord"). C'est fini.
Bienvenue dans le monde du **Flexbox**, l'art de concevoir des interfaces élastiques.

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Maîtriser le modèle **Flexbox** en React Native (et ses différences avec le Web).
* Comprendre les axes : `flexDirection`, `justifyContent`, `alignItems`.
* Utiliser `SafeAreaView` pour ne pas écrire sous l'encoche (Notch) de l'iPhone.
* Combiner dimensions relatives (`flex`) et absolues pour des UIs complexes.

---

## 1. Flexbox : Le Moteur de Mise en Page

### Introduction : L'analogie du Tetris fluide

Imaginez que vous rangez une valise.

* **Approche rigide (Web classique) :** "Je mets mes chaussettes à 10cm du bord gauche." Si la valise change de taille,
  les chaussettes flottent ou disparaissent.
* **Approche Flexbox :** "Je veux que mes chemises prennent tout l'espace disponible, et que mes chaussettes soient
  tassées tout en bas." Peu importe la taille de la valise, l'ordre et les proportions sont respectés.

### La Grande Différence avec le Web

Si vous venez du CSS, attention ! Il y a un piège majeur.

* **Web :** Par défaut, les éléments se mettent les uns à côté des autres (Ligne / `row`).
* **React Native :** Par défaut, les éléments se mettent les uns sous les autres (Colonne / `column`).

Pourquoi ? Parce qu'un téléphone se tient verticalement. C'est naturel d'empiler les choses.

### Théorie : Les Axes

Tout se joue sur deux axes :

1. **Axe Principal (Main Axis) :** Défini par `flexDirection`. Si c'est `column` (défaut), l'axe principal est
   vertical (↓).
2. **Axe Secondaire (Cross Axis) :** Perpendiculaire au principal. Si c'est `column`, l'axe secondaire est
   horizontal (→).

* `justifyContent` gère l'alignement sur l'**Axe Principal**.
* `alignItems` gère l'alignement sur l'**Axe Secondaire**.

### Diagramme de concept

```plantuml
@startuml
skinparam rectangle {
    BackgroundColor White
    BorderColor Black
}

package "Container (flexDirection: 'column')" {
    rectangle "Item 1" as I1
    rectangle "Item 2" as I2
    rectangle "Item 3" as I3
    
    I1 -[hidden]-> I2
    I2 -[hidden]-> I3
}

note right of I2
  <b>Axe Principal (Vertical)</b>
  Géré par <i>justifyContent</i>
  (ex: center, space-between)
end note

note bottom of I3
  <b>Axe Secondaire (Horizontal)</b>
  Géré par <i>alignItems</i>
  (ex: center, stretch, flex-start)
end note

@enduml
```

### Exemple de Code

<tabs>
<tab title="Centrage Parfait">

Pour centrer un élément parfaitement au milieu de l'écran (le Graal du CSS), c'est trivial avec React Native :

```javascript
<View style={{
    flex: 1,
    justifyContent: 'center', // Centre verticalement (Axe principal)
    alignItems: 'center'      // Centre horizontalement (Axe secondaire)
}}>
    <Text>Je suis au centre !</Text>
</View>
```

</tab>
<tab title="Ligne d'éléments">

Pour aligner des éléments horizontalement (ex: une barre d'icônes) :

```javascript
const styles = StyleSheet.create({
    box: {
        width: 50,
        height: 50,
        backgroundColor: 'red'
    },
    
    row : {
        flexDirection: 'row',      // Change l'axe principal en HORIZONTAL
        justifyContent: 'space-around', // Espacement égal autour
        alignItems: 'center'       // Centre verticalement dans la ligne 
    }
});
<View style={styles.row}>
    <View style={styles.box}/>
    <View style={styles.box}/>
    <View style={styles.box}/>
</View>
```

</tab>
</tabs>

### Exercice 1 : Le Drapeau

Créez un composant qui affiche le drapeau de la France (Bleu, Blanc, Rouge) en plein écran.
Les 3 bandes doivent être verticales et partager l'écran équitablement (33% chacune).

*Indice : Vous aurez besoin de `flexDirection: 'row'` pour mettre les bandes côte à côte, et d'une propriété `flex` sur
chaque bande.*

### Correction exercice 1

{collapsible="true"}

```javascript
import React from 'react';
import {View} from 'react-native';

export default function FrenchFlag() {
    return (
        // Le conteneur parent prend tout l'écran (flex: 1)
        // Et organise ses enfants en ligne (row)
        <View style={{flex: 1, flexDirection: 'row'}}>

            {/* Chaque enfant a flex: 1, donc ils se partagent l'espace équitablement */}
            <View style={{flex: 1, backgroundColor: 'blue'}}/>
            <View style={{flex: 1, backgroundColor: 'white'}}/>
            <View style={{flex: 1, backgroundColor: 'red'}}/>

        </View>
    );
}
```

---

## 2. La Propriété `flex` et les Dimensions

### Introduction : Le partage du gâteau

La propriété `flex` accepte un nombre. Ce nombre représente une "part du gâteau" (l'espace disponible).
Si j'ai deux vues :

* Vue A (`flex: 1`)
* Vue B (`flex: 2`)

Total des parts = 1 + 2 = 3.

* Vue A prendra 1/3 de l'écran.
* Vue B prendra 2/3 de l'écran.

C'est beaucoup plus robuste que de dire `height: 33%`, car `flex` gère intelligemment les marges et les barres de
navigation.

### Cas d'utilisation : Header, Body, Footer

C'est le pattern classique d'une application.

1. **Header** : Taille fixe (ex: 50px).
2. **Footer** : Taille fixe (ex: 80px).
3. **Body** : Prend *tout le reste* (`flex: 1`).

```javascript
<View style={{flex: 1}}>
    <View style={{height: 50, backgroundColor: 'red'}}/>
    {/* Header Fixe */}

    <View style={{flex: 1, backgroundColor: 'blue'}}/>
    {/* Body Elastique */}

    <View style={{height: 80, backgroundColor: 'green'}}/>
    {/* Footer Fixe */}
</View>
```

---

## 3. Le Piège du Mobile : SafeAreaView

### Introduction : L'attaque de l'encoche

Depuis l'iPhone X, les écrans ne sont plus rectangulaires. Ils ont des coins arrondis, des encoches (Notch) pour la
caméra en haut, et une barre "Home" virtuelle en bas.
Si vous collez une Vue tout en haut (`y=0`), votre texte sera caché derrière la caméra.

### La Solution : `SafeAreaView`

C'est un composant spécial qui ajoute automatiquement du "padding" (marge intérieure) pour éviter les zones dangereuses
de l'écran physique.

<warning>
    <strong>Attention :</strong> <code>SafeAreaView</code> fonctionne principalement sur iOS par défaut avec le composant React Native de base. Sur Android, c'est parfois plus subtil (barre de statut transparente).
    Dans un projet Expo moderne, on utilise souvent la librairie <code>react-native-safe-area-context</code> pour une gestion plus fine, mais le concept reste le même.
</warning>

### Exercice 2 : Protection

Regardez le code suivant. Pourquoi est-il problématique sur un iPhone récent ?

```javascript
<View style={{flex: 1, backgroundColor: 'yellow'}}>
    <Text>Mon Titre d'Application</Text>
</View>
```

Comment le corriger ?

### Correction exercice 2

{collapsible="true"}
> **Problème :** Le texte "Mon Titre d'Application" sera tout en haut de l'écran, potentiellement caché derrière
> l'encoche (Notch) ou l'heure/batterie.
>
> **Solution :** Utiliser SafeAreaView.
> ```javascript
> import { SafeAreaView, Text, Platform, StatusBar } from 'react-native';
> 
> export default function App() {
>   return (
>     <SafeAreaView style={{ 
>         flex: 1, 
>         backgroundColor: 'yellow',
>         // Petite astuce pour Android qui n'applique pas toujours le padding top automatiquement
>         paddingTop: Platform.OS === "android" ? StatusBar.currentHeight : 0
>     }}>
>         <Text>Mon Titre d'Application</Text>
>     </SafeAreaView>
>   );
> }
> ```

---

## 4. Positionnement Absolu

### Introduction : Sortir du flux

Parfois, on veut superposer des choses. Par exemple, une pastille de notification rouge sur une icône, ou un texte sur
une image.
Comme en CSS, `position: 'absolute'` sort l'élément du calcul Flexbox normal.

### Coordonnées

On utilise `top`, `bottom`, `left`, `right`.
Un élément en `absolute` se positionne par rapport à son parent **le plus proche**.

### Diagramme

```plantuml
@startuml
package "Parent (Relative)" {
    [Enfant Normal (Flex)]
    [Enfant Normal (Flex)]
    
    node "Enfant Absolu" as Abs
}

note right of Abs : top: 10\nright: 10
@enduml
```

---

## TP Guidé : Créer une Carte Produit (Card Layout)

Nous allons combiner tout ce que nous avons appris pour créer un composant UI très courant : une "Card" type Airbnb ou
Instagram.

### Objectif

Réaliser une carte contenant :

1. Une image (carré gris pour l'instant).
2. Un titre en dessous.
3. Une ligne contenant le prix (à gauche) et une note (à droite).

### Étape 1 : Le Squelette

Créez un nouveau composant `ProductCard.js`.
Commencez par une Vue conteneur avec un peu de style (marge, bordure arrondie, ombre).

```javascript
const styles = StyleSheet.create({
    card: {
        backgroundColor: 'white',
        borderRadius: 10,
        margin: 10,
        overflow: 'hidden', // Pour que l'image ne dépasse pas des bords arrondis
        // Ombres (iOS)
        shadowColor: "#000",
        shadowOffset: {width: 0, height: 2},
        shadowOpacity: 0.25,
        // Ombres (Android)
        elevation: 5,
    }
});
```

### Étape 2 : L'image et le titre

Ajoutez une vue pour simuler l'image et un texte. Rappelez-vous : `column` par défaut.

```javascript
<View style={styles.card}>
    {/* Simulation Image */}
    <View style={{height: 200, backgroundColor: '#ddd'}}/>

    <View style={{padding: 10}}>
        <Text style={{fontSize: 18, fontWeight: 'bold'}}>Appartement Cosy</Text>
    </View>
</View>
```

### Étape 3 : La ligne de détails (Le défi Flexbox)

Sous le titre, nous voulons le prix à gauche et la note à droite. Il faut donc une `row` avec un
`justifyContent: 'space-between'`.

```javascript
    <View style={{
    flexDirection: 'row',
    justifyContent: 'space-between',
    marginTop: 10
}}>
    <Text style={{color: 'gray'}}>50€ / nuit</Text>
    <Text style={{color: 'orange'}}>★ 4.8</Text>
</View>
```

### Correction Complète du TP

{collapsible="true"}

```javascript
import React from 'react';
import {View, Text, StyleSheet, SafeAreaView} from 'react-native';

export default function App() {
    return (
        <SafeAreaView style={styles.container}>
            <ProductCard/>
        </SafeAreaView>
    );
}

function ProductCard() {
    return (
        <View style={styles.card}>
            {/* Zone Image */}
            <View style={styles.imagePlaceholder}/>

            {/* Zone Contenu */}
            <View style={styles.content}>
                <Text style={styles.title}>Loft Moderne à Paris</Text>
                <Text style={styles.subtitle}>2 chambres • 80m²</Text>

                {/* Ligne Prix / Note */}
                <View style={styles.footer}>
                    <Text style={styles.price}>120€
                        <Text style={styles.perNight}>/ nuit</Text>
                    </Text>
                    <View style={styles.ratingContainer}>
                        <Text style={styles.rating}>★ 4.9</Text>
                    </View>
                </View>
            </View>
        </View>
    );
}

const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: '#f0f0f0',
        justifyContent: 'center', // Centre la carte à l'écran pour la démo
    },
    card: {
        backgroundColor: 'white',
        borderRadius: 12,
        marginHorizontal: 20,
        shadowColor: "#000",
        shadowOffset: {width: 0, height: 2},
        shadowOpacity: 0.1,
        shadowRadius: 4,
        elevation: 3,
        overflow: 'hidden'
    },
    imagePlaceholder: {
        height: 180,
        backgroundColor: '#ced4da',
    },
    content: {
        padding: 15,
    },
    title: {
        fontSize: 20,
        fontWeight: 'bold',
        marginBottom: 5,
    },
    subtitle: {
        fontSize: 14,
        color: '#6c757d',
        marginBottom: 15,
    },
    footer: {
        flexDirection: 'row', // IMPORTANT : Ligne horizontale
        justifyContent: 'space-between', // Pousse les éléments aux extrémités
        alignItems: 'center',
    },
    price: {
        fontSize: 18,
        fontWeight: 'bold',
        color: '#2c3e50',
    },
    perNight: {
        fontSize: 14,
        fontWeight: 'normal',
        color: '#6c757d'
    },
    rating: {
        color: '#f39c12',
        fontWeight: 'bold'
    }
});
```

---

## Auto-évaluation

### QCM

**1. Quelle est la valeur par défaut de `flexDirection` en React Native ?**

1. `flex`
2. `column`
3. `row`
4. `grid`

**2. Si j'ai `flexDirection: 'column'`, quelle propriété dois-je utiliser pour centrer mes éléments horizontalement ?**

1. `justifyContent: 'center'`
2. `textAlign: 'center'`
3. `alignContent: 'center'`
4. `alignItems: 'center'`

**3. J'ai 3 vues dans un parent `flex: 1`. Vue A (`flex: 1`), Vue B (`flex: 1`), Vue C (`flex: 2`). Quelle place prend
la Vue C ?**

1. 20%
2. 33%
3. 50%
4. 100%

### Questions Ouvertes

**4. Expliquez pourquoi l'utilisation de pixels fixes (ex: `width: 300`) est déconseillée pour la mise en page
principale d'une application mobile.**

**5. Dans quel cas précis utiliseriez-vous `position: 'absolute'` ? Donnez un exemple.**

### Correction Auto-évaluation {collapsible="true"}

**Réponses QCM :**

1. **1** (Column - Vertical).
2. **4** (AlignItems gère l'axe secondaire. Si l'axe principal est vertical, l'axe secondaire est horizontal).
3. **3** (Total flex = 1+1+2 = 4. Vue C = 2/4 = 50%).

**Réponses Questions Ouvertes :**

4. Les écrans de mobile ont des largeurs très variées (de 320px à plus de 430px). Un élément fixé à 300px sera trop
   petit sur un grand écran (laissant du vide) ou trop large sur un très petit écran (débordement). Le Flexbox permet
   de s'adapter au contenant.
5. Exemple typique : Un bouton "J'aime" (cœur) superposé sur une photo de produit. Ou un badge de notification (rond
     rouge avec un chiffre) superposé sur le coin d'une icône de cloche.

---

## Conclusion

Vous savez maintenant structurer vos