# Module 8 : State Management & Réseau

Jusqu'à présent, nos composants étaient un peu isolés. Ils géraient leurs propres petites données (`useState`). Mais une
vraie application, c'est comme un restaurant :

1. Il faut aller chercher les ingrédients à l'extérieur (le Marché = **API / Réseau**).
2. Il faut que le cuisinier dise au serveur que le plat est prêt (Communication entre composants = **Global State**).

Si vous codez toute la logique de téléchargement de données directement dans vos boutons et vos vues, votre code va
devenir un plat de spaghettis immangeable.
Dans ce module, nous allons apprendre à **structurer** proprement la logique et les données.

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Séparer la logique métier (Hooks) de l'interface graphique (UI).
* Gérer les états d'un appel réseau : Chargement (Loading), Erreur, et Données.
* Comprendre le problème du "Prop Drilling".
* Utiliser **Zustand** pour créer un store global (l'alternative moderne et simple à Redux).

---

## 1. Séparation des Couches : Custom Hooks

### Introduction : Le Serveur et le Cuisinier

Imaginez votre composant React comme un serveur de restaurant.

* **Son rôle :** Sourire au client, afficher le menu, apporter l'assiette.
* **Ce qu'il ne doit pas faire :** Partir en cuisine, éplucher les patates et cuire la viande.

En code, c'est pareil :

* Le **Composant (UI)** affiche les données.
* Le **Custom Hook (Logic)** va chercher les données.

### Exemple : Mauvaise vs Bonne Pratique

<tabs>
<tab title="❌ Mauvaise Pratique">
Tout est mélangé dans le composant. Si on veut réutiliser cette logique ailleurs, on doit copier-coller.

```javascript
export default function UserList() {
    const [users, setUsers] = useState([]);

    useEffect(() => {
        // La logique est collée à la vue 😱
        fetch('https://jsonplaceholder.typicode.com/users')
            .then(res => res.json())
            .then(data => setUsers(data));
    }, []);

    return <View>{/* Affichage */}</View>;
}
```

</tab>
<tab title="✅ Bonne Pratique">
On extrait la logique dans un fichier `useUsers.js`.

```javascript
// hooks/useUsers.js
export function useUsers() {
    const [users, setUsers] = useState([]);

    useEffect(() => {
        fetch('https://jsonplaceholder.typicode.com/users')
            .then(res => res.json())
            .then(data => setUsers(data));
    }, []);

    return users; // On retourne juste la donnée
}

// UserList.js
export default function UserList() {
    // Le composant est propre et lisible
    const users = useUsers();
    return <View>{/* Affichage */}</View>;
}
```

</tab>
</tabs>

### Diagramme de Séquence

```plantuml
@startuml
skinparam sequenceMessageAlign center
participant "Composant UI\n(UserList)" as UI
participant "Custom Hook\n(useUsers)" as Hook
participant "API / Serveur" as API

UI -> Hook : Appelle le hook
activate Hook
Hook -> API : fetch()
activate API
API --> Hook : Réponse JSON
deactivate API
Hook -> Hook : setUsers(data)
Hook --> UI : Retourne la liste
deactivate Hook
UI -> UI : Affiche la liste
@enduml
```

---

## 2. Gérer le Réseau (Loading & Error)

### Introduction

Le réseau, c'est lent et ça peut casser. Votre utilisateur ne doit pas regarder un écran blanc figé pendant 3 secondes.
Il faut gérer 3 états :

1. **Loading** : "Je travaille..." (Afficher un spinner).
2. **Error** : "Oups, pas d'internet" (Afficher un message).
3. **Success** : "Voici les données".

### Exercice 1 : Le Hook Robuste

Créez un hook `useFetchTodos` qui récupère une liste de tâches depuis `https://jsonplaceholder.typicode.com/todos`.
Il doit retourner un objet : `{ data, isLoading, error }`.
Utilisez `try/catch` et `async/await`.

### Correction exercice 1

{collapsible="true"}

```javascript
import {useState, useEffect} from 'react';

export function useFetchTodos() {
    const [data, setData] = useState([]);
    const [isLoading, setIsLoading] = useState(true);
    const [error, setError] = useState(null);

    useEffect(() => {
        const fetchData = async () => {
            try {
                // Simulation de délai pour voir le spinner
                // await new Promise(resolve => setTimeout(resolve, 1000));

                const response = await fetch('https://jsonplaceholder.typicode.com/todos');
                if (!response.ok) throw new Error('Erreur réseau');

                const json = await response.json();
                setData(json);
            } catch (err) {
                setError(err.message);
            } finally {
                setIsLoading(false);
            }
        };

        fetchData();
    }, []);

    return {data, isLoading, error};
}
```

---

## 3. Zustand : Le Store Global

### Introduction : Le problème du "Prop Drilling"

Imaginez que vous avez un composant `App` qui contient `Page`, qui contient `Header`, qui contient `UserMenu`, qui
contient `Avatar`.
Si `App` a l'info "URL de l'avatar", il doit la passer à `Page`, qui la passe à `Header`... jusqu'en bas. C'est le *
*Prop Drilling**. C'est fatiguant et difficile à maintenir.

La solution : Un **Store Global**. C'est comme une armoire dans le couloir. N'importe quel composant, peu importe où il
est, peut ouvrir l'armoire et prendre ce dont il a besoin.

Nous utiliserons **Zustand** (Allemand pour "État"), car c'est infiniment plus simple que Redux.

### Mise en place

1. Installation : `npm install zustand`
2. Création du store :

```javascript
// store/useCountStore.js
import {create} from 'zustand';

// set est la fonction magique pour mettre à jour l'état
export const useCountStore = create((set) => ({
    count: 0,
    increase: () => set((state) => ({count: state.count + 1})),
    reset: () => set({count: 0}),
}));
```

3. Utilisation :

```javascript
import {useCountStore} from '../store/useCountStore';

function MyComponent() {
    const count = useCountStore((state) => state.count);
    return <Text>{count}</Text>;
}
```

### Diagramme d'Architecture

```plantuml
@startuml
' Permet de mélanger des rectangles et des classes
allow_mixing

' Utilisation de "class" pour structurer proprement Données et Actions
class "Store Global (Zustand)" as Store {
    .. Données ..
    Count, User...
    __ Actions __
    login()
    increment()
}

rectangle "Écran A (Home)" as ScreenA
rectangle "Écran B (Profile)" as ScreenB
rectangle "Composant C (Bouton)" as CompC

ScreenA <--> Store : Lit / Modifie
ScreenB <--> Store : Lit
CompC --> Store : Modifie (Action)

note right of Store : Source unique de vérité.\nPlus besoin de passer des props partout.
@enduml
```

---

## TP Guidé : Application de Films avec Favoris

Nous allons combiner **Hooks** (pour charger les films) et **Zustand** (pour gérer les favoris globalement).

**Objectif :**
Une liste de films. Un bouton "Cœur" sur chaque film.
Quand on clique sur le cœur, le nombre de favoris dans le header se met à jour, et l'état est partagé.

### Étape 1 : Le Store (Zustand)

Créez `store/favoritesStore.js`. Il doit contenir :

* Un tableau `ids` (liste des IDs favoris).
* Une action `toggleFavorite(id)` qui ajoute l'ID s'il n'est pas là, ou le retire s'il est là.

```javascript
import {create} from 'zustand';

export const useFavoritesStore = create((set) => ({
    ids: [],
    toggleFavorite: (id) => set((state) => {
        if (state.ids.includes(id)) {
            // On retire
            return {ids: state.ids.filter(itemId => itemId !== id)};
        } else {
            // On ajoute
            return {ids: [...state.ids, id]};
        }
    })
}));
```

### Étape 2 : Le Hook de Données

Créez `hooks/useMovies.js`. Il retourne une liste statique de films pour l'instant (ou fetch si vous voulez).

```javascript
import {useState, useEffect} from 'react';

export function useMovies() {
    const [movies, setMovies] = useState([]);
    // Simulation API
    useEffect(() => {
        setMovies([
            {id: 1, title: 'Inception'},
            {id: 2, title: 'Interstellar'},
            {id: 3, title: 'Dunkirk'},
        ]);
    }, []);
    return {movies};
}
```

### Étape 3 : L'UI

Assemblez le tout dans `App.js`.

* Affichez le nombre de favoris tout en haut (`ids.length`).
* Listez les films.
* Changez la couleur du bouton selon si l'ID est dans le store ou non.

### Correction Complète du TP

{collapsible="true"}

```javascript
import React from 'react';
import {View, Text, Button, FlatList, StyleSheet, SafeAreaView} from 'react-native';
import {create} from 'zustand';

// 1. STORE ZUSTAND
const useFavoritesStore = create((set) => ({
    ids: [],
    toggleFavorite: (id) => set((state) => {
        const exists = state.ids.includes(id);
        return {
            ids: exists
                ? state.ids.filter(x => x !== id)
                : [...state.ids, id]
        };
    })
}));

// 2. DONNÉES (Simulées directement ici pour l'exemple)
const MOVIES = [
    {id: '1', title: 'Inception'},
    {id: '2', title: 'The Matrix'},
    {id: '3', title: 'Interstellar'},
    {id: '4', title: 'Parasite'},
];

// 3. COMPOSANT LIGNE
const MovieRow = ({item}) => {
    // On récupère juste ce qu'il faut du store
    const ids = useFavoritesStore(state => state.ids);
    const toggle = useFavoritesStore(state => state.toggleFavorite);

    const isFav = ids.includes(item.id);

    return (
        <View style={styles.row}>
            <Text style={styles.title}>{item.title}</Text>
            <Button
                title={isFav ? "❤️" : "🤍"}
                onPress={() => toggle(item.id)}
                color={isFav ? "red" : "gray"}
            />
        </View>
    );
};

// 4. COMPOSANT PRINCIPAL
export default function App() {
    const count = useFavoritesStore(state => state.ids.length);

    return (
        <SafeAreaView style={styles.container}>
            <View style={styles.header}>
                <Text style={styles.headerText}>Mes Films</Text>
                <Text style={styles.favCount}>Favoris : {count}</Text>
            </View>

            <FlatList
                data={MOVIES}
                keyExtractor={item => item.id}
                renderItem={({item}) => <MovieRow item={item}/>}
            />
        </SafeAreaView>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1, backgroundColor: '#fff'},
    header: {
        padding: 20,
        backgroundColor: '#eee',
        flexDirection: 'row',
        justifyContent: 'space-between',
        alignItems: 'center'
    },
    headerText: {fontSize: 24, fontWeight: 'bold'},
    favCount: {fontSize: 18, fontWeight: 'bold', color: 'blue'},
    row: {
        padding: 20,
        borderBottomWidth: 1,
        borderColor: '#ccc',
        flexDirection: 'row',
        justifyContent: 'space-between',
        alignItems: 'center'
    },
    title: {fontSize: 18}
});
```

---

## Auto-évaluation

### QCM

**1. Pourquoi est-il déconseillé de faire des appels `fetch` directement dans le corps d'un composant (
sans `useEffect`) ?**

1. C'est interdit par JavaScript.
2. Cela provoquerait une boucle infinie de requêtes (le composant se rend, lance la requête, met à jour le state, se
   rend à nouveau...).
3. Cela ralentit le téléphone uniquement sur Android.

**2. Qu'est-ce que le "Prop Drilling" ?**

1. Une technique pour percer l'écran du téléphone.
2. Le fait de passer des données d'un parent à un enfant très lointain en traversant plein de composants inutiles.
3. Une méthode pour optimiser les performances des props.

**3. Avec Zustand, comment met-on à jour le store ?**

1. En modifiant la variable directement (`store.count = 2`).
2. En utilisant la fonction `set` fournie lors de la création du store.
3. En envoyant un email au serveur.

### Questions Ouvertes

**4. Citez les 3 états classiques qu'on doit gérer lors d'un appel API.**

**5. Dans quel cas choisiriez-vous d'utiliser un Store Global (Zustand) plutôt qu'un simple `useState` local ?**

### Correction Auto-évaluation {collapsible="true"}

**Réponses QCM :**

1. **2** (C'est l'erreur classique du débutant : fetch dans le render = DDoS de son propre API).
2. **2** (C'est un problème de maintenabilité du code).
3. **2** (La fonction `set` garantit l'immutabilité et notifie les composants des changements).

**Réponses Questions Ouvertes :**

4. **Loading** (Chargement), **Error** (Erreur), **Success/Data** (Données reçues).
5. On choisit un Store Global quand la donnée doit être partagée entre des composants qui n'ont pas de lien de parenté
     direct (ex: Header et Page de détails) ou pour éviter de passer des props à travers trop de niveaux (ex: Thème,
     Utilisateur connecté, Panier).

---

## Conclusion

Vous savez maintenant structurer une application "intelligente".
Les Hooks gèrent la logique, le Store gère la mémoire globale, et l'UI ne fait qu'afficher le résultat. C'est le secret
des applications maintenables.

Maintenant que nous avons des données et de la navigation, il est temps d'exploiter les capacités uniques du téléphone.
Rendez-vous au **Module 9 : Le SDK Expo (Accès Hardware)** pour jouer avec le GPS et la Caméra !