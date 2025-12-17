Voici le support de cours pour le **Module 18**.

# Module 18 : Stratégie Offline-First (TanStack Query)

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Détecter l'état de la connexion réseau (Online/Offline) et adapter l'interface.
* Mettre en place TanStack Query (React Query) pour gérer l'état serveur et le cache.
* Implémenter le pattern "Stale-While-Revalidate" pour afficher des données même sans connexion.
* Créer une "Optimistic UI" pour rendre l'application ultra-réactive, masquant la latence réseau.

## Introduction : L'effet "Tunnel de Métro"

Vous utilisez une application de prise de notes. Vous entrez dans un ascenseur ou un tunnel de métro. Vous appuyez sur "
Sauvegarder".

* **Scénario A (Mauvais) :** Un loader tourne indéfiniment, puis une alerte surgit : "Erreur réseau". Vos données sont
  perdues.
* **Scénario B (Offline-First) :** L'application confirme la sauvegarde immédiatement. Elle garde la note en mémoire et
  la synchronisera silencieusement quand le réseau reviendra.

Le mobile est un environnement instable par nature. Une application qui ne fonctionne que lorsque la 4G est parfaite est
une application frustrante. Dans ce module, nous allons apprendre à ne plus faire attendre l'utilisateur.

## Notions Abordées

| Notion                             | Compétence Visée (REAC)                                        |
|:-----------------------------------|:---------------------------------------------------------------|
| `NetInfo`                          | Gérer les contraintes techniques de mobilité.                  |
| TanStack Query (`useQuery`)        | Interagir avec une base de données distante et gérer le cache. |
| Optimistic Updates (`useMutation`) | Améliorer l'expérience utilisateur et la fluidité.             |
| Invalidations & Refetch            | Assurer la cohérence des données.                              |

## 1. Détection Réseau avec NetInfo

### L'histoire

Avant de vouloir gérer le mode hors-ligne, l'application doit savoir si elle est connectée. C'est la base. Sans cette
information, vous tentez d'envoyer des requêtes qui sont vouées à l'échec, gaspillant de la batterie et frustrant
l'utilisateur.

### La Solution Technique

La librairie standard de la communauté est `@react-native-community/netinfo`. Elle permet d'écouter les changements d'
état (Wifi, Cellulaire, Aucune connexion).

### Exemple Concret

```tsx
import React, {useEffect, useState} from 'react';
import {View, Text, StyleSheet} from 'react-native';
import NetInfo from '@react-native-community/netinfo';

export default function NetworkStatus() {
    const [isConnected, setIsConnected] = useState<boolean | null>(true);

    useEffect(() => {
        // S'abonner aux changements d'état
        const unsubscribe = NetInfo.addEventListener(state => {
            console.log("Type de connexion", state.type);
            console.log("Est connecté ?", state.isConnected);
            setIsConnected(state.isConnected);
        });

        // Nettoyage à la destruction du composant
        return () => unsubscribe();
    }, []);

    if (isConnected) {
        return null; // Tout va bien, on n'affiche rien
    }

    return (
        <View style={styles.offlineContainer}>
            <Text style={styles.offlineText}>
                Pas de connexion Internet
            </Text>
        </View>
    );
}

const styles = StyleSheet.create({
    offlineContainer: {
        backgroundColor: '#b91c1c', // Rouge foncé
        padding: 10,
        alignItems: 'center',
    },
    offlineText: {
        color: 'white',
        fontWeight: 'bold',
    }
});
```

### Exercice 1 : Le Gardien du Réseau

Créez un composant `ConnectivityBanner` qui s'affiche en haut de l'écran (position absolute ou en haut d'une SafeView).

* Si connecté : Bannière verte "En ligne" qui disparaît après 2 secondes.
* Si déconnecté : Bannière rouge "Hors ligne" qui reste affichée tant que la connexion n'est pas revenue.

#### Correction exercice 1 {collapsible="true"}

```tsx
import React, {useEffect, useState} from 'react';
import {View, Text, StyleSheet} from 'react-native';
import NetInfo from '@react-native-community/netinfo';

export default function ConnectivityBanner() {
    const [isConnected, setIsConnected] = useState<boolean | null>(true);
    const [showOnlineMessage, setShowOnlineMessage] = useState(false);

    useEffect(() => {
        const unsubscribe = NetInfo.addEventListener(state => {
            const online = state.isConnected;

            // Si on passe de hors ligne à en ligne
            if (isConnected === false && online === true) {
                setShowOnlineMessage(true);
                setTimeout(() => setShowOnlineMessage(false), 2000);
            }

            setIsConnected(online);
        });

        return () => unsubscribe();
    }, [isConnected]);

    if (isConnected === false) {
        return (
            <View style={[styles.banner, styles.error]}>
                <Text style={styles.text}>Vous êtes hors ligne</Text>
            </View>
        );
    }

    if (showOnlineMessage) {
        return (
            <View style={[styles.banner, styles.success]}>
                <Text style={styles.text}>Connexion rétablie</Text>
            </View>
        );
    }

    return null;
}

const styles = StyleSheet.create({
    banner: {
        padding: 12,
        alignItems: 'center',
        width: '100%',
    },
    error: {backgroundColor: '#ef4444'}, // Rouge
    success: {backgroundColor: '#22c55e'}, // Vert
    text: {color: 'white', fontWeight: '600'}
});
```

## 2. TanStack Query : La fin des `useEffect` manuels

### L'histoire {id="l-histoire_2"}

Traditionnellement, pour charger des données, vous créez un state `data`, un state `loading`, un state `error`, et un
`useEffect`. C'est verbeux.
De plus, si l'utilisateur change d'écran et revient, vous rechargez tout. L'application paraît lente.
**TanStack Query** (anciennement React Query) agit comme une couche de gestion de mémoire cache intelligente entre votre
serveur et votre UI.

### Le concept : Stale-While-Revalidate

Cette stratégie signifie : "Affiche immédiatement les vieilles données (Stale) que tu as en cache, pendant que tu vas
vérifier en arrière-plan (Revalidate) s'il y a du nouveau".

### Diagramme de flux

```plantuml
@startuml
skinparam handwritten true
participant Component
participant Cache
participant Server

Component -> Cache : Demande données (clé: 'todos')
alt Données en cache ?
  Cache --> Component : Retourne données immédiates
  note right: L'utilisateur voit le contenu instantanément
else Pas de cache
  Cache --> Component : Retourne null / loading
end

Cache -> Server : Fetch en arrière-plan
Server --> Cache : Nouvelles données JSON
Cache -> Cache : Met à jour le cache
Cache --> Component : Pousse la mise à jour
note right: L'UI se rafraîchit discrètement
@enduml
```

### Mise en place

Il faut envelopper l'application avec un `QueryClientProvider`.

```tsx
// App.tsx
import {QueryClient, QueryClientProvider} from '@tanstack/react-query';

const queryClient = new QueryClient();

export default function App() {
    return (
        <QueryClientProvider client={queryClient}>
            <MonApplication/>
        </QueryClientProvider>
    );
}
```

### Utilisation de `useQuery`

```tsx
import {useQuery} from '@tanstack/react-query';
import {Text, View, ActivityIndicator} from 'react-native';

// Fonction de fetch standard (découplée du composant)
const fetchTodos = async () => {
    const res = await fetch('https://jsonplaceholder.typicode.com/todos');
    if (!res.ok) throw new Error('Erreur réseau');
    return res.json();
};

export default function TodoList() {
    const {data, isLoading, isError, error} = useQuery({
        queryKey: ['todos'], // Clé unique pour le cache
        queryFn: fetchTodos,
        staleTime: 1000 * 60, // Les données restent "fraîches" 1 minute
    });

    if (isLoading) return <ActivityIndicator/>;
    if (isError) return <Text>Erreur : {error.message}</Text>;

    return (
        <View>
            {/* data est typé automatiquement si fetchTodos l'est */}
            <Text>Nombre de tâches : {data.length}</Text>
        </View>
    );
}
```

### Exercice 2 : Liste d'utilisateurs avec Cache

1. Utilisez l'API publique `https://jsonplaceholder.typicode.com/users`.
2. Affichez la liste des noms.
3. Ajoutez un bouton "Rafraîchir" qui utilise la méthode `refetch` fournie par `useQuery`.
4. Observez le comportement : quand vous rechargez le composant, les données apparaissent instantanément (grâce au
   cache) avant même la fin de la requête réseau.

#### Correction exercice 2 {collapsible="true"}

```tsx
import React from 'react';
import {
    View, Text, FlatList, Button, ActivityIndicator, StyleSheet
} from 'react-native';
import {useQuery} from '@tanstack/react-query';

interface User {
    id: number;
    name: string;
    email: string;
}

const fetchUsers = async (): Promise<User[]> => {
    // Simulation d'un délai pour bien voir le cache
    await new Promise(resolve => setTimeout(resolve, 1000));

    const response = await fetch('https://jsonplaceholder.typicode.com/users');
    if (!response.ok) throw new Error('Network response was not ok');
    return response.json();
};

export default function CachedUsers() {
    const {
        data,
        error,
        isLoading,
        isFetching, // Vrai si une requête est en cours (même si on a des données)
        refetch
    } = useQuery({
        queryKey: ['users'],
        queryFn: fetchUsers,
    });

    if (isLoading) {
        return <ActivityIndicator size="large" color="#0000ff"/>;
    }

    if (error) {
        return <Text>Une erreur est survenue</Text>;
    }

    return (
        <View style={styles.container}>
            <View style={styles.header}>
                <Text style={styles.title}>Utilisateurs</Text>
                {/* Petit indicateur discret de chargement arrière-plan */}
                {isFetching && <ActivityIndicator size="small"/>}
            </View>

            <FlatList
                data={data}
                keyExtractor={(item) => item.id.toString()}
                renderItem={({item}) => (
                    <View style={styles.item}>
                        <Text style={styles.name}>{item.name}</Text>
                        <Text style={styles.email}>{item.email}</Text>
                    </View>
                )}
            />

            <Button title="Forcer le rafraîchissement" onPress={() => refetch()}/>
        </View>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1, padding: 20, paddingTop: 50},
    header: {
        flexDirection: 'row',
        justifyContent: 'space-between',
        marginBottom: 20
    },
    title: {fontSize: 24, fontWeight: 'bold'},
    item: {
        padding: 15,
        backgroundColor: '#f0f0f0',
        marginBottom: 10,
        borderRadius: 8
    },
    name: {fontWeight: 'bold', fontSize: 16},
    email: {color: '#666'}
});
```

## 3. UI Optimiste : Mentir à l'utilisateur (pour son bien)

### L'histoire {id="l-histoire_1"}

Sur Instagram, quand vous "likez" une photo, le cœur devient rouge instantanément. L'application n'attend pas que le
serveur en Californie réponde "OK, like enregistré". Elle suppose que ça va marcher. C'est l'**Optimistic UI**.
Si jamais la requête échoue 2 secondes plus tard, le cœur redevient blanc et un message d'erreur apparaît. Mais dans 99%
des cas, l'utilisateur a ressenti une fluidité parfaite.

### Diagramme de séquence

```plantuml
@startuml
skinparam handwritten true
actor User
participant UI
participant "React Query Context" as Context
participant Server

User -> UI : Clique "Like"
UI -> Context : onMutate()
Context -> Context : 1. Annule requêtes en cours
Context -> Context : 2. Snapshot (sauvegarde état actuel)
Context -> UI : 3. Force l'état à "Liké" (Optimiste)
note right: L'utilisateur voit le résultat\nINSTANTANÉMENT

Context -> Server : Envoie requête POST
alt Succès
  Server --> Context : 200 OK
  Context -> Context : Invalide le cache (refetch propre)
else Erreur
  Server --> Context : 500 Error
  Context -> UI : Rollback (Restaure le Snapshot)
  Context -> UI : Affiche Toast Erreur
end
@enduml
```

### Exemple Concret : useMutation

C'est la partie la plus complexe mais la plus puissante. Nous utilisons `onMutate` pour mettre à jour le cache
manuellement avant même que la requête ne parte.

```tsx
import {useMutation, useQueryClient} from '@tanstack/react-query';

const queryClient = useQueryClient();

const mutation = useMutation({
    mutationFn: (newTodo: string) => postTodoToServer(newTodo),

    // Appelé AVANT que la mutation ne s'exécute
    onMutate: async (newTodo) => {
        // 1. Annuler les refetchs en cours pour ne pas écraser notre mise à jour optimiste
        await queryClient.cancelQueries({queryKey: ['todos']});

        // 2. Sauvegarder l'état actuel (pour pouvoir revenir en arrière en cas d'erreur)
        const previousTodos = queryClient.getQueryData(['todos']);

        // 3. Mettre à jour le cache de manière optimiste
        queryClient.setQueryData(['todos'], (old: any[]) => [
            ...old,
            {id: Date.now(), title: newTodo, temp: true}, // Fake ID
        ]);

        // Retourne le contexte pour le rollback
        return {previousTodos};
    },

    // En cas d'erreur
    onError: (err, newTodo, context) => {
        // 4. On remet les données comme avant
        queryClient.setQueryData(['todos'], context?.previousTodos);
    },

    // Dans tous les cas (succès ou erreur)
    onSettled: () => {
        // 5. On demande au serveur la vraie liste pour être sûr d'être synchro
        queryClient.invalidateQueries({queryKey: ['todos']});
    },
});
```

### Exercice 3 : Todo List Optimiste

Créez une simple liste de tâches.
Le bouton "Ajouter" doit ajouter l'élément à la liste **immédiatement**.
Simulez une requête serveur lente (2 secondes) dans `mutationFn`.
L'élément doit apparaître instantanément.

#### Correction exercice 3 {collapsible="true"}

```tsx
import React, {useState} from 'react';
import {
    View, Text, TextInput, Button, FlatList, StyleSheet
} from 'react-native';
import {
    useQuery, useMutation, useQueryClient, QueryClient, QueryClientProvider
} from '@tanstack/react-query';

// --- Simulation API ---
let SERVER_TODOS = [{id: 1, text: "Acheter du pain"}];

const fetchTodos = async () => {
    await new Promise(r => setTimeout(r, 500));
    return [...SERVER_TODOS];
};

const addTodoApi = async (text: string) => {
    await new Promise(r => setTimeout(r, 2000)); // 2 secondes de latence !
    const newTodo = {id: Date.now(), text};
    SERVER_TODOS.push(newTodo);
    return newTodo;
};

// --- Composant Principal ---
function TodoApp() {
    const [text, setText] = useState('');
    const queryClient = useQueryClient();

    const {data: todos} = useQuery({
        queryKey: ['todos'],
        queryFn: fetchTodos,
        initialData: [],
    });

    const {mutate} = useMutation({
        mutationFn: addTodoApi,
        onMutate: async (newText) => {
            // 1. Stop background sync
            await queryClient.cancelQueries({queryKey: ['todos']});

            // 2. Snapshot
            const previousTodos = queryClient.getQueryData(['todos']);

            // 3. Update Optimiste
            queryClient.setQueryData(['todos'], (old: any[]) => [
                ...old,
                {id: Math.random(), text: newText, opacity: 0.5} // Opacité pour montrer que c'est temporaire
            ]);

            return {previousTodos};
        },
        onError: (err, newTodo, context) => {
            queryClient.setQueryData(['todos'], context?.previousTodos);
            alert("Échec de l'ajout !");
        },
        onSettled: () => {
            queryClient.invalidateQueries({queryKey: ['todos']});
            setText('');
        }
    });

    return (
        <View style={styles.container}>
            <View style={styles.inputRow}>
                <TextInput
                    value={text}
                    onChangeText={setText}
                    style={styles.input}
                    placeholder="Nouvelle tâche"
                />
                <Button title="Ajouter" onPress={() => mutate(text)}/>
            </View>

            <FlatList
                data={todos}
                keyExtractor={(item) => item.id.toString()}
                renderItem={({item}) => (
                    <View style={[styles.item, item.opacity ? {opacity: 0.5} : {}]}>
                        <Text>{item.text} {item.opacity ? '(Envoi...)' : ''}</Text>
                    </View>
                )}
            />
        </View>
    );
}

// Wrapper pour fournir le client
const client = new QueryClient();
export default function Wrapper() {
    return (
        <QueryClientProvider client={client}>
            <TodoApp/>
        </QueryClientProvider>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1, padding: 20, paddingTop: 50},
    inputRow: {flexDirection: 'row', marginBottom: 20},
    input: {flex: 1, borderWidth: 1, padding: 10, marginRight: 10, borderRadius: 5},
    item: {padding: 15, borderBottomWidth: 1, borderColor: '#eee'}
});
```

## TP Récapitulatif : "Le Carnet d'Explorateur"

Vous allez créer une application simple pour prendre des notes de terrain.

**Scénario :** Un explorateur est en pleine jungle (connexion intermittente). Il doit pouvoir consulter ses notes
précédentes et en ajouter de nouvelles.

**Étapes :**

1. **Configuration :** Installez React Query et configurez le Provider.
2. **Lecture (Query) :** Affichez une liste de notes (Titre + Date). Utilisez une fausse API qui renvoie un tableau
   JSON. Activez un `staleTime` de 5 minutes.
3. **Écriture (Mutation) :** Créez un formulaire pour ajouter une note. Implémentez une **Optimistic Update** pour que
   la note apparaisse immédiatement dans la liste lors du clic sur "Sauvegarder".
4. **Feedback Réseau :** Utilisez `NetInfo` pour afficher un petit point rouge ou vert dans le header selon l'état de la
   connexion.

<note>
Pour le TP, simulez l'API avec des `setTimeout` et une variable globale ou un tableau local, comme dans l'exercice 3.
</note>

#### Correction du TP {collapsible="true"}

```tsx
import React, {useState, useEffect} from 'react';
import {
    View, Text, TextInput, TouchableOpacity, FlatList, StyleSheet, SafeAreaView
} from 'react-native';
import {
    useQuery, useMutation, useQueryClient, QueryClient, QueryClientProvider
} from '@tanstack/react-query';
import NetInfo from '@react-native-community/netinfo';

// --- Simulation API & DB ---
interface Note {
    id: string;
    content: string;
    date: string;
}

let DB: Note[] = [
    {id: '1', content: 'Observation des oiseaux rares', date: new Date().toISOString()},
    {id: '2', content: 'Source d\'eau trouvée au nord', date: new Date().toISOString()}
];

const getNotes = async (): Promise<Note[]> => {
    console.log("Fetching notes...");
    await new Promise(r => setTimeout(r, 1000)); // Latence réseau
    return [...DB];
};

const postNote = async (content: string): Promise<Note> => {
    console.log("Posting note...");
    await new Promise(r => setTimeout(r, 1500)); // Latence réseau
    const newNote = {
        id: Date.now().toString(),
        content,
        date: new Date().toISOString()
    };
    DB.push(newNote);
    return newNote;
};

// --- Composant Principal ---
function ExplorerApp() {
    const [input, setInput] = useState('');
    const [isOnline, setIsOnline] = useState<boolean | null>(true);
    const queryClient = useQueryClient();

    // Gestion réseau
    useEffect(() => {
        const unsub = NetInfo.addEventListener(state => setIsOnline(state.isConnected));
        return () => unsub();
    }, []);

    // 1. Lecture
    const {data: notes} = useQuery({
        queryKey: ['notes'],
        queryFn: getNotes,
        staleTime: 1000 * 60 * 5, // 5 min de cache
        initialData: [],
    });

    // 2. Écriture Optimiste
    const {mutate} = useMutation({
        mutationFn: postNote,
        onMutate: async (newContent) => {
            await queryClient.cancelQueries({queryKey: ['notes']});

            const previousNotes = queryClient.getQueryData<Note[]>(['notes']);

            // Création note temporaire
            const tempNote: Note = {
                id: Math.random().toString(),
                content: newContent,
                date: new Date().toISOString()
            };

            queryClient.setQueryData(['notes'], (old: Note[] = []) => [...old, tempNote]);

            return {previousNotes};
        },
        onError: (err, vars, context) => {
            if (context?.previousNotes) {
                queryClient.setQueryData(['notes'], context.previousNotes);
            }
            alert("Erreur de sauvegarde");
        },
        onSettled: () => {
            queryClient.invalidateQueries({queryKey: ['notes']});
            setInput('');
        }
    });

    return (
        <SafeAreaView style={styles.container}>
            {/* Header avec Statut Réseau */}
            <View style={styles.header}>
                <Text style={styles.title}>Carnet d'Explorateur</Text>
                <View style={[styles.badge, isOnline ? styles.badgeOnline : styles.badgeOffline]}>
                    <Text style={styles.badgeText}>{isOnline ? 'ONLINE' : 'OFFLINE'}</Text>
                </View>
            </View>

            {/* Liste des notes */}
            <FlatList
                data={notes}
                keyExtractor={item => item.id}
                contentContainerStyle={styles.list}
                renderItem={({item}) => (
                    <View style={styles.card}>
                        <Text style={styles.noteContent}>{item.content}</Text>
                        <Text style={styles.noteDate}>
                            {new Date(item.date).toLocaleTimeString()}
                        </Text>
                    </View>
                )}
            />

            {/* Input Zone */}
            <View style={styles.footer}>
                <TextInput
                    style={styles.input}
                    value={input}
                    onChangeText={setInput}
                    placeholder="Nouvelle observation..."
                />
                <TouchableOpacity
                    style={styles.button}
                    onPress={() => {
                        if (input.trim()) mutate(input);
                    }}
                >
                    <Text style={styles.buttonText}>+</Text>
                </TouchableOpacity>
            </View>
        </SafeAreaView>
    );
}

// --- Bootstrap ---
const client = new QueryClient();
export default function App() {
    return (
        <QueryClientProvider client={client}>
            <ExplorerApp/>
        </QueryClientProvider>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1, backgroundColor: '#f5f5f5'},
    header: {
        flexDirection: 'row',
        justifyContent: 'space-between',
        alignItems: 'center',
        padding: 20,
        backgroundColor: 'white',
        elevation: 2
    },
    title: {fontSize: 20, fontWeight: 'bold'},
    badge: {paddingHorizontal: 8, paddingVertical: 4, borderRadius: 12},
    badgeOnline: {backgroundColor: '#dcfce7'}, // Vert clair
    badgeOffline: {backgroundColor: '#fee2e2'}, // Rouge clair
    badgeText: {fontSize: 10, fontWeight: 'bold', color: '#333'},
    list: {padding: 20},
    card: {
        backgroundColor: 'white',
        padding: 15,
        marginBottom: 10,
        borderRadius: 8,
        borderLeftWidth: 4,
        borderLeftColor: '#3b82f6'
    },
    noteContent: {fontSize: 16, color: '#333'},
    noteDate: {fontSize: 12, color: '#999', marginTop: 5},
    footer: {
        flexDirection: 'row',
        padding: 15,
        backgroundColor: 'white',
        borderTopWidth: 1,
        borderTopColor: '#eee'
    },
    input: {
        flex: 1,
        backgroundColor: '#f0f2f5',
        borderRadius: 20,
        paddingHorizontal: 15,
        height: 45
    },
    button: {
        width: 45,
        height: 45,
        backgroundColor: '#3b82f6',
        borderRadius: 25,
        justifyContent: 'center',
        alignItems: 'center',
        marginLeft: 10
    },
    buttonText: {color: 'white', fontSize: 24, fontWeight: 'bold'}
});
```

## Auto-évaluation

<div>
Quel hook de TanStack Query permet de récupérer des données et de les mettre en cache ?

1. `useFetch`
2. `useQuery`
3. `useMutation`
4. `useCache`

</div>

<div>
À quoi sert la propriété `onMutate` dans `useMutation` ?

1. À valider les données côté serveur.
2. À exécuter du code avant que la requête ne parte (utile pour l'Optimistic UI).
3. À gérer les erreurs 404.
4. À transformer la réponse JSON.

</div>

<div>
Si je veux que mes données soient considérées comme "fraîches" et ne pas recharger pendant 5 minutes, quelle option utiliser ?

1. `cacheTime: 5000`
2. `refreshInterval: 5`
3. `staleTime: 1000 * 60 * 5`
4. `keepAlive: true`

</div>

<div>
Quelle méthode de `QueryClient` permet de forcer le rafraîchissement d'une requête spécifique depuis n'importe où dans l'app ?

1. `client.reload('key')`
2. `client.fetch('key')`
3. `client.invalidateQueries({ queryKey: ['key'] })`
4. `client.deleteCache('key')`

</div>

<div>
Pourquoi utilise-t-on `@react-native-community/netinfo` ?
(Question ouverte)
</div>

#### Correction Auto-évaluation {collapsible="true"}

1. **2. `useQuery`** : C'est le hook principal de lecture.
2. **2. À exécuter du code avant...** : C'est là qu'on manipule le cache pour donner l'illusion de l'immédiateté.
3. **3. `staleTime`** : Définit la durée pendant laquelle les données sont considérées comme valides sans revalidation.
4. **3. `client.invalidateQueries...`** : Marquer une requête comme "invalide" force React Query à aller chercher les
   nouvelles données immédiatement.
5. **Réponse ouverte :** Pour connaître l'état de la connexion (Wifi, 4G, hors ligne) et adapter le comportement de
   l'application (afficher une erreur, bloquer certaines actions, ou passer en mode offline).

## Conclusion

Vous venez de faire un grand pas vers le développement professionnel. Vous ne vous contentez plus de dire "Ça charge..."
à vos utilisateurs.

* Vous savez détecter les pannes de réseau.
* Vous savez utiliser le cache pour afficher du contenu instantanément.
* Vous maîtrisez l'art de l'Optimistic UI pour masquer la latence.

Vos applications sont maintenant plus robustes et plus agréables à utiliser, même dans le métro !

### Pour aller plus loin

* **Persistance du cache :** Regardez `createAsyncStoragePersister` pour que le cache de React Query survive même si
  l'utilisateur ferme complètement l'application (Restart).
* **Offline Queue :** Avec `useMutation`, si le réseau est coupé, comment stocker la requête dans une file d'attente
  pour la rejouer quand internet revient ? (React Query le gère en partie, mais des libs comme `expo-sqlite` peuvent
  aider pour des cas complexes).

## Suggestions de Projets

* **Niveau Débutant : "App Météo avec Cache"**
    * Récupérer la météo. Si l'utilisateur relance l'app sans réseau, afficher la dernière météo connue avec une
      mention "Dernière mise à jour : il y a 2h".

* **Niveau Intermédiaire : "Clone Twitter/X (Read-only)"**
    * Afficher un fil d'actualité.
    * Implémenter le "Pull to Refresh" avec `refetch`.
    * Gérer la pagination infinie avec `useInfiniteQuery` (notion avancée de React Query).

* **Niveau Avancé : "Task Manager Offline"**
    * Une Todo List complète.
    * Implémenter Création / Édition / Suppression en Optimistic UI.
    * Persister le cache dans `AsyncStorage` pour que les données soient là au redémarrage en mode avion.