Voici le support de cours pour le **Module 17**.

# Module 17 : Système de Design et Dark Mode avec NativeWind

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Détecter et réagir au thème du système (Sombre/Clair) de l'utilisateur.
* Comprendre les différences entre le styling CSS-in-JS classique et les classes utilitaires.
* Maîtriser NativeWind pour utiliser Tailwind CSS dans vos projets React Native.
* Créer un système de design cohérent et réutilisable qui supporte nativement le Dark Mode.

---

## Introduction : Le syndrome de l'écran blanc à 2h du matin

Imaginez que vous êtes confortablement installé dans votre lit, la chambre est plongée dans le noir. Vous ouvrez une
application pour vérifier une information rapide. L'écran s'allume avec un fond blanc pur et éclatant. C'est ce qu'on
appelle "l'effet flashbang". Vos yeux piquent, l'expérience est désagréable.

Aujourd'hui, le mode sombre (Dark Mode) n'est plus une option "gadget" : c'est une exigence d'accessibilité et de
confort. Pour un développeur, gérer deux thèmes différents peut vite devenir un cauchemar si le code est éparpillé.

C'est ici qu'interviennent les **Systèmes de Design** et des outils comme **NativeWind**. Nous allons apprendre à
construire des interfaces qui s'adaptent comme des caméléons à l'environnement de l'utilisateur.

---

## Notions Abordées

| Notion                      | Compétence Visée (REAC)                             |
|:----------------------------|:----------------------------------------------------|
| `useColorScheme`            | Adapter l'interface aux paramètres système.         |
| NativeWind (Tailwind CSS)   | Développer des composants d'interface structurés.   |
| Design Tokens & Thémisation | Concevoir une architecture logicielle réutilisable. |

---

## 1. Détection du Thème Système

### L'histoire

Le système d'exploitation (iOS ou Android) est comme un majordome. Il connaît les préférences de l'utilisateur. Si
l'utilisateur a réglé son téléphone pour passer en mode sombre au coucher du soleil, le majordome prévient toutes les
applications. Votre travail est d'écouter ce majordome.

### La Solution Technique

React Native propose un hook simple : `useColorScheme`. Il vous indique en temps réel si le thème actuel est `light`,
`dark` ou `null`.

### Exemple Concret

```tsx
import React from 'react';
import {Text, View, useColorScheme, StyleSheet} from 'react-native';

export default function ThemeAwareComponent() {
    // Récupère 'light' ou 'dark'
    const colorScheme = useColorScheme();

    const isDarkMode = colorScheme === 'dark';

    return (
        <View style={[
            styles.container,
            isDarkMode ? styles.darkContainer : styles.lightContainer
        ]}>
            <Text style={isDarkMode ? styles.darkText : styles.lightText}>
                Le thème actuel est : {colorScheme}
            </Text>
        </View>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1, alignItems: 'center', justifyContent: 'center'},
    lightContainer: {backgroundColor: '#ffffff'},
    darkContainer: {backgroundColor: '#1a1a1a'},
    lightText: {color: '#000000'},
    darkText: {color: '#ffffff'},
});
```

### Théorie

Le hook `useColorScheme` s'appuie sur les réglages système. Cependant, l'approche `StyleSheet` (CSS-in-JS) montrée
ci-dessus devient très lourde quand l'application grandit. On se retrouve à écrire deux fois chaque style, ce qui double
le risque d'erreur.

---

## 2. NativeWind : Tailwind CSS pour le Mobile

### L'histoire {id="l-histoire_2"}

Pourquoi apprendre un nouveau langage de style pour le mobile si vous connaissez déjà Tailwind CSS pour le web ?
NativeWind est un pont qui vous permet d'utiliser des classes comme `flex-1 bg-blue-500 items-center`. C'est rapide,
standardisé, et cela permet de partager des concepts de design entre vos projets Web et Mobile.

### Fonctionnement de NativeWind

```plantuml
@startuml
skinparam handwritten true

node "Code Source" {
  [Composant React Native] --> (className="bg-red-500")
}

node "Compilateur NativeWind" {
  (className="bg-red-500") --> [Transformation]
}

node "Rendu Natif" {
  [Transformation] --> [StyleSheet: { backgroundColor: '#ef4444' }]
}

note right of [Transformation]
  Traduit les classes CSS
  en objets styles natifs
  au moment du build.
end note
@enduml
```

### Configuration (Résumé)

Pour utiliser NativeWind, on configure un fichier `tailwind.config.js` et on utilise un plugin Babel qui transforme les
`className` en styles compréhensibles par React Native.

### Exemple Concret avec Dark Mode

```tsx
import React from 'react';
import {Text, View, Pressable} from 'react-native';

export default function NativeWindProfile() {
    return (
        // 'dark:' définit le style pour le mode sombre
        <View className="flex-1 bg-white dark:bg-slate-900 justify-center p-6">
            <View className="bg-slate-100 dark:bg-slate-800 p-4 rounded-xl shadow-lg">
                <Text className="text-xl font-bold text-slate-900 dark:text-white">
                    John Doe
                </Text>
                <Text className="text-slate-600 dark:text-slate-400 mt-2">
                    Développeur Fullstack passionné par le mobile.
                </Text>

                <Pressable
                    className="mt-4 bg-blue-600 dark:bg-blue-500 p-3 rounded-lg active:opacity-70"
                >
                    <Text className="text-white text-center font-semibold">
                        Suivre
                    </Text>
                </Pressable>
            </View>
        </View>
    );
}
```

### Exercice 1 : La Carte d'Article

Créez une carte d'article avec NativeWind qui contient :

1. Un titre en gras.
2. Une description courte.
3. Un badge "Nouveau" en haut à droite.
4. La carte doit avoir un fond gris clair en mode clair et gris très foncé en mode sombre.
5. Le texte du titre doit passer de noir à blanc.

**Correction exercice 1** {collapsible='true'}

```tsx
import React from 'react';
import {View, Text} from 'react-native';

export default function ArticleCard() {
    return (
        <View className="p-4 flex-1 justify-center bg-gray-50 dark:bg-black">
            <View className="relative bg-white dark:bg-gray-800 p-6 rounded-2xl shadow-sm">
                {/* Badge Nouveau */}
                <View className="absolute top-2 right-2 bg-green-500 px-2 py-1 rounded">
                    <Text className="text-white text-xs font-bold">NOUVEAU</Text>
                </View>

                <Text className="text-2xl font-extrabold text-gray-900 dark:text-white">
                    L'essor de React Native
                </Text>

                <Text className="mt-2 text-gray-600 dark:text-gray-300 leading-5">
                    Découvrez pourquoi de plus en plus d'entreprises
                    choisissent Expo et NativeWind pour leurs projets.
                </Text>
            </View>
        </View>
    );
}
```

---

## 3. Basculement Manuel du Thème

### L'histoire {id="l-histoire_1"}

Parfois, l'utilisateur veut que son téléphone soit en mode clair, mais que votre application spécifique soit en mode
sombre (par exemple pour une application de streaming vidéo). Vous devez donc pouvoir outrepasser le réglage système.

### 🛠️ La Solution : useColorScheme de NativeWind

NativeWind fournit un hook étendu qui permet de changer le mode programmatiquement.

### Exemple de Switcher

```tsx
import {useColorScheme} from "nativewind";
import {Switch, View, Text} from "react-native";

export default function ThemeToggle() {
    const {colorScheme, toggleColorScheme} = useColorScheme();

    return (
        <View className="flex-row items-center space-x-2">
            <Text className="dark:text-white">Mode Sombre</Text>
            <Switch
                value={colorScheme === "dark"}
                onValueChange={toggleColorScheme}
                // Couleurs du switch
                trackColor={{false: "#767577", true: "#81b0ff"}}
                thumbColor={colorScheme === "dark" ? "#f5dd4b" : "#f4f3f4"}
            />
        </View>
    );
}
```

---

## TP : Le Dashboard Multi-Thème

Vous allez construire un écran de Dashboard (Tableau de bord) complet et professionnel utilisant NativeWind.

### Étapes du TP :

1. **En-tête (Header) :**
    * Afficher un message "Bonjour, [Nom]".
    * Inclure le switch de thème (Clair/Sombre) créé précédemment.
    * Le header doit changer de couleur de fond entre le mode clair et sombre.

2. **Grille de Statistiques :**
    * Créer 4 petites cartes (en utilisant `flex-row flex-wrap` ou une `FlatList`).
    * Chaque carte affiche un titre (ex: "Ventes") et une valeur (ex: "1 240 €").
    * Les cartes doivent avoir une bordure subtile en mode clair et aucune bordure mais un fond gris foncé en mode
      sombre.

3. **Liste d'Activités :**
    * Afficher une liste de 3 ou 4 activités récentes.
    * Chaque ligne doit avoir une icône simulée (un cercle de couleur) et du texte.
    * Utiliser des classes de spacing Tailwind (`space-y-4`) pour organiser la liste.

4. **Bouton d'Action flottant (FAB) :**
    * Un bouton "+" en bas à droite de l'écran.
    * Le bouton doit être bleu en mode clair et violet en mode sombre.

**Correction du TP** {collapsible='true'}

```tsx
import React from 'react';
import {
    View,
    Text,
    ScrollView,
    TouchableOpacity,
    Switch,
    SafeAreaView
} from 'react-native';
import {useColorScheme} from 'nativewind';

// Composant de Carte Statistique
const StatCard = ({title, value}: { title: string, value: string }) => (
    <View
        className="w-[48%] mb-4 p-4 bg-white dark:bg-slate-800 border border-gray-100 dark:border-transparent rounded-2xl shadow-sm">
        <Text className="text-gray-500 dark:text-gray-400 text-sm font-medium">
            {title}
        </Text>
        <Text className="text-gray-900 dark:text-white text-xl font-bold mt-1">
            {value}
        </Text>
    </View>
);

export default function DashboardTP() {
    const {colorScheme, toggleColorScheme} = useColorScheme();
    const isDark = colorScheme === 'dark';

    return (
        <SafeAreaView className="flex-1 bg-gray-50 dark:bg-slate-900">
            <ScrollView className="flex-1 px-4">

                {/* 1. Header */}
                <View className="flex-row justify-between items-center py-8">
                    <View>
                        <Text className="text-gray-500 dark:text-gray-400 text-lg">
                            Bonjour,
                        </Text>
                        <Text className="text-gray-900 dark:text-white text-3xl font-bold">
                            Alexandre
                        </Text>
                    </View>
                    <Switch
                        value={isDark}
                        onValueChange={toggleColorScheme}
                    />
                </View>

                {/* 2. Grille de Stats */}
                <View className="flex-row flex-wrap justify-between">
                    <StatCard title="Projets" value="12"/>
                    <StatCard title="Heures" value="145h"/>
                    <StatCard title="Revenus" value="3 420 €"/>
                    <StatCard title="Clients" value="8"/>
                </View>

                {/* 3. Liste d'activités */}
                <Text className="text-gray-900 dark:text-white text-xl font-bold mt-6 mb-4">
                    Activités récentes
                </Text>
                <View className="space-y-4">
                    {[1, 2, 3].map((i) => (
                        <View key={i} className="flex-row items-center p-4 bg-white dark:bg-slate-800 rounded-xl">
                            <View
                                className="w-10 h-10 rounded-full bg-blue-100 dark:bg-blue-900 items-center justify-center">
                                <View className="w-4 h-4 rounded-full bg-blue-600"/>
                            </View>
                            <View className="ml-4">
                                <Text className="text-gray-900 dark:text-white font-semibold">
                                    Mise à jour du projet #{i}
                                </Text>
                                <Text className="text-gray-500 dark:text-gray-400 text-sm">
                                    Il y a {i}h
                                </Text>
                            </View>
                        </View>
                    ))}
                </View>

            </ScrollView>

            {/* 4. FAB Button */}
            <TouchableOpacity
                className="absolute bottom-8 right-8 w-16 h-16 bg-blue-600 dark:bg-purple-600 rounded-full items-center justify-center shadow-xl"
            >
                <Text className="text-white text-3xl">+</Text>
            </TouchableOpacity>
        </SafeAreaView>
    );
}
```

---

## Auto-évaluation

<div>
Que retourne le hook `useColorScheme` si l'utilisateur n'a défini aucune préférence système ?

1. `light`
2. `dark`
3. `null`
4. `system`

</div>

<div>
Dans NativeWind, quel préfixe utilise-t-on pour appliquer un style uniquement en mode sombre ?

1. `night:`
2. `dark-mode:`
3. `black:`
4. `dark:`

</div>

<div>
Quel est l'avantage principal de NativeWind par rapport à `StyleSheet.create` ?

1. Il rend l'application plus rapide à l'exécution.
2. Il permet d'utiliser des classes utilitaires CSS familières et réduit le code boilerplate.
3. Il permet d'écrire du code Java directement dans le JS.
4. Il remplace React Native par du HTML pur.

</div>

<div>
Comment s'appelle le concept qui consiste à définir des variables (couleurs, espacements) réutilisables dans tout un système de design ?

1. Design Tokens
2. Style Blocks
3. UI Fragments
4. Theme Schemas

</div>

<div>
Expliquez pourquoi il est préférable d'utiliser `SafeAreaView` plutôt qu'une `View` standard comme conteneur racine d'une page de dashboard.
(Question ouverte)
</div>

**Correction Auto-évaluation** {collapsible='true'}

1. **3. `null`** : Sur certains anciens appareils ou configurations, la valeur peut être indéterminée.
2. **4. `dark:`** : C'est la convention standard héritée de Tailwind CSS.
3. **2. Il permet d'utiliser des classes utilitaires...** : NativeWind facilite la maintenance et la lecture du code en
   évitant d'avoir des objets de style massifs en bas de chaque fichier.
4. **1. Design Tokens** : Ce sont les atomes de votre design (ex: `primary-color`, `border-radius-lg`).
5. **Réponse ouverte :** `SafeAreaView` permet d'éviter que le contenu de l'application ne soit masqué par des éléments
   physiques ou logiciels de l'appareil, comme l'encoche (notch) de l'iPhone, la barre d'état ou la barre de navigation
   Android.

---

## Conclusion

Félicitations ! Vous avez appris à créer des interfaces modernes et respectueuses des préférences visuelles de vos
utilisateurs.

* Vous savez détecter le thème via `useColorScheme`.
* Vous maîtrisez la puissance de Tailwind CSS sur mobile avec **NativeWind**.
* Vous savez comment construire des composants qui s'adaptent dynamiquement.

### Pour aller plus loin

* **Thèmes personnalisés :** Apprenez à étendre le fichier `tailwind.config.js` pour ajouter vos propres couleurs de
  marque (ex: `brand-primary`).
* **Accessibilité :** Le mode sombre est une chose, mais pensez aussi au contraste élevé et à la taille des polices (
  `useWindowDimensions`).

---

## Suggestions de Projets

* **Niveau Débutant : "Journal Intime"**
    * Une application simple pour écrire des notes.
    * Mode sombre automatique pour une écriture nocturne reposante.
    * Piste technique : Utiliser `AsyncStorage` pour sauvegarder la préférence de thème de l'utilisateur.

* **Niveau Intermédiaire : "App de News"**
    * Affichage d'une liste d'articles avec NativeWind.
    * Changement de thème fluide entre clair, sombre et système.
    * Piste technique : Créer un "ThemeContext" pour propager la préférence partout.

* **Niveau Avancé : "Système de Design Complet"**
    * Créer une bibliothèque de composants (Boutons, Inputs, Cards, Badges) totalement thémables.
    * Publier un storybook ou une application de démonstration du système.
    * Piste technique : Utiliser les variables CSS (Custom Properties) supportées par NativeWind v4+.