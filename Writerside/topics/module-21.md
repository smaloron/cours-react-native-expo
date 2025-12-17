# Module 21 : Base de Données Relationnelle Locale (SQLite & ORM)

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Comprendre les limites du stockage "Clé-Valeur" (`AsyncStorage`) pour les données complexes.
* Mettre en place une base de données SQLite locale performante avec `expo-sqlite`.
* Utiliser **Drizzle ORM** pour interagir avec la base de données en TypeScript pur (Type-Safety).
* Gérer l'évolution du schéma de données (Migrations) sans perdre les données utilisateurs.
* Architecture une application "Offline-First" où la base de données est la source unique de vérité.

## Introduction : Le placard vs La bibliothèque

Jusqu'à présent, pour stocker des données, nous avons utilisé `AsyncStorage` (ou `SecureStore`).
Imaginez `AsyncStorage` comme un grand sac fourre-tout. Vous pouvez y jeter des objets (JSON), mais si vous voulez
retrouver "toutes les chaussettes rouges", vous devez vider tout le sac sur le sol, tout trier à la main, puis tout
remettre. C'est lent et désorganisé.

**SQLite** est comme une bibliothèque parfaitement classée. Si vous voulez "tous les livres de l'auteur X publiés en
2020", vous ne videz pas les rayons. Vous consultez l'index et allez directement chercher les 3 livres concernés.

Sur mobile, dès que vous avez des listes d'objets, des relations (un Client a plusieurs Factures) ou besoin de filtres
complexes, `AsyncStorage` n'est plus adapté. Il faut passer à une base de données relationnelle.

## Notions Abordées

| Notion                          | Compétence Visée (REAC)                                 |
|:--------------------------------|:--------------------------------------------------------|
| JSI (JavaScript Interface)      | Optimiser les performances de l'application.            |
| ORM (Object-Relational Mapping) | Sécuriser et typer les interactions avec les données.   |
| Migrations                      | Assurer la pérennité et l'évolutivité de l'application. |

## 1. Architecture Moderne : JSI et expo-sqlite

### L'histoire

Historiquement, utiliser SQLite en React Native était lent car les données devaient passer par le "Bridge" (le pont de
communication JSON asynchrone), sérialisées en texte, puis désérialisées. Pour insérer 1000 lignes, c'était une
éternité.

La nouvelle version de `expo-sqlite` utilise l'architecture **JSI** (JavaScript Interface). Cela permet au code
JavaScript d'appeler directement des fonctions C++ (le langage de SQLite) de manière synchrone, sans passer par le pont.
C'est infiniment plus rapide.

### Diagramme de Performance

```plantuml
@startuml
package "React Native Legacy" as RL{
  [JS Code] -u-> [Bridge (JSON)] : "INSERT INTO..."
  [Bridge (JSON)] -u-> [SQLite Native] : Copie lente
}

package "React Native JSI (Expo SQLite)" as JSI {
  [JS Code] -u-> [SQLite Native] : Appel Direct C++ (Mémoire partagée)
}

note bottom of RL
  Goulot d'étranglement
  Sérialisation coûteuse
end note

note bottom of JSI
  Performance quasi-native
  Lecture synchrone possible
end note

[RL] -[hidden]u---> [JSI]
@enduml
```

### Installation

`npx expo install expo-sqlite drizzle-orm`

### Exemple de code (Bas niveau)

Même si nous utiliserons un ORM ensuite, il est bon de voir comment ouvrir la DB.

```tsx
import {useSQLiteContext, SQLiteProvider} from 'expo-sqlite';
import {Text, View} from 'react-native';

export default function App() {
    return (
        <SQLiteProvider databaseName="ma_bdd.db">
            <MainComponent/>
        </SQLiteProvider>
    );
}

function MainComponent() {
    // Accès au contexte SQLite
    const db = useSQLiteContext();

    // Exemple d'exécution brute (Déconseillé en prod, on préfère l'ORM)
    const runQuery = () => {
        // .getAllSync est possible grâce au JSI !
        const rows = db.getAllSync('SELECT * FROM users');
        console.log(rows);
    };

    return <View><Text>DB Ready</Text></View>;
}
```

## 2. Type-Safety avec Drizzle ORM

### L'histoire {id="l-histoire_2"}

Écrire du SQL brut (`SELECT * FORM users`) est dangereux. Vous avez vu la faute de frappe ("FORM") ? Votre éditeur de
code ne l'a pas vue. L'application plantera chez le client.
De plus, quand vous récupérez les données, TypeScript ne sait pas si `user.age` est un nombre ou du texte.
**Drizzle ORM** résout cela. Vous définissez votre schéma en TypeScript, et l'ORM génère le SQL pour vous. Si vous
changez le nom d'une colonne, TypeScript vous avertit partout où vous l'utilisez.

### Définition du Schéma

On crée un fichier `db/schema.ts` :

```tsx
import {sqliteTable, text, integer} from 'drizzle-orm/sqlite-core';

// Définition de la table 'tasks'
export const tasks = sqliteTable('tasks', {
    id: integer('id').primaryKey({autoIncrement: true}),
    title: text('title').notNull(),
    isCompleted: integer('is_completed', {mode: 'boolean'}).default(false),
});
```

### Utilisation dans l'App

Drizzle transforme les requêtes objets en SQL optimisé.

```tsx
import {drizzle} from 'drizzle-orm/expo-sqlite';
import {useSQLiteContext} from 'expo-sqlite';
import {tasks} from './db/schema';
import {eq} from 'drizzle-orm';

// Dans votre composant
const db = useSQLiteContext();
const drizzleDb = drizzle(db);

// Lecture
const allTasks = await drizzleDb.select().from(tasks);

// Insertion
await drizzleDb.insert(tasks).values({
    title: "Apprendre Drizzle",
    isCompleted: false
});

// Mise à jour (Type-safe !)
await drizzleDb.update(tasks)
    .set({isCompleted: true})
    .where(eq(tasks.id, 1));
```

### Exercice 1 : Modélisation Produit

1. Installez les dépendances (`drizzle-orm`).
2. Créez un fichier schéma pour une table `products`.
3. Champs : `id` (entier, clé primaire), `name` (texte), `price` (entier, stocké en centimes), `stock` (entier).
4. Écrivez (sur papier ou IDE) la commande Drizzle pour insérer un "Iphone 15" à 99900 centimes avec 5 en stock.

#### Correction exercice 1 {collapsible="true"}

```tsx
// schema.ts
import {sqliteTable, text, integer} from 'drizzle-orm/sqlite-core';

export const products = sqliteTable('products', {
    id: integer('id').primaryKey({autoIncrement: true}),
    name: text('name').notNull(),
    price: integer('price').notNull(), // En centimes
    stock: integer('stock').default(0),
});

// Commande d'insertion
/*
await db.insert(products).values({
  name: "Iphone 15",
  price: 99900,
  stock: 5
});
*/
```

## 3. Migrations : L'évolution sans douleur

### L'histoire {id="l-histoire_1"}

Vous lancez votre application v1.0 avec une table `User` (nom, email).
Six mois plus tard, pour la v2.0, vous voulez ajouter un champ `telephone`.
Si vous changez juste le code, l'application v2.0 va essayer de lire un champ qui n'existe pas dans la base de données
créée par la v1.0 sur le téléphone de l'utilisateur. Crash assuré.
Une **Migration** est un script qui dit : "Si la base est en version 1, exécute `ALTER TABLE User ADD COLUMN telephone`,
puis passe en version 2".

### Gestion avec Drizzle

Drizzle possède un outil puissant `drizzle-kit` pour générer ces fichiers SQL automatiquement en comparant votre code
TypeScript et l'état de la base.
Pour simplifier dans le cadre d'Expo, on utilise souvent le hook `useMigrations` de `drizzle-orm/expo-sqlite/migrator`
qui joue les fichiers SQL stockés dans le dossier `drizzle`.

### Diagramme de flux Migration

```plantuml
@startuml

participant App
participant "SQLite DB" as DB

App -> DB : Ouvre la base
App -> DB : Vérifie la version actuelle (ex: v1)
alt Des migrations sont disponibles (v2, v3)
  App -> DB : Exécute script v2.sql (ALTER TABLE...)
  App -> DB : Exécute script v3.sql (CREATE TABLE...)
  App -> DB : Met à jour version -> v3
else Base à jour
  App -> DB : Ne fait rien
end
App -> App : Lancement de l'interface utilisateur
@enduml
```

## TP Récapitulatif : Todo List "Offline-First" Persistante

Vous allez créer une application de gestion de tâches qui ne perd jamais les données, même si on ferme l'application.

**Objectifs :**

1. Configurer `expo-sqlite` et `drizzle-orm`.
2. Créer le schéma `tasks`.
3. Utiliser le hook `useLiveQuery` de Drizzle (c'est magique : ça remplace `useEffect` + `useState`, la vue se met à
   jour toute seule dès que la DB change).
4. Interface : Ajouter une tâche, cocher une tâche, supprimer une tâche.

**Structure du projet :**

* `db/schema.ts` : Votre table.
* `db/client.ts` : Initialisation (Singleton).
* `App.tsx` : Interface.

#### Correction du TP {collapsible="true"}

```tsx
// 1. db/schema.ts
import {sqliteTable, text, integer} from 'drizzle-orm/sqlite-core';

export const tasks = sqliteTable('tasks', {
    id: integer('id').primaryKey({autoIncrement: true}),
    title: text('title').notNull(),
    isCompleted: integer('is_completed', {mode: 'boolean'}).default(false),
});

// 2. App.tsx
import React, {useState} from 'react';
import {
    View, Text, TextInput, TouchableOpacity, FlatList, StyleSheet, SafeAreaView
} from 'react-native';
import {SQLiteProvider, useSQLiteContext} from 'expo-sqlite';
import {drizzle} from 'drizzle-orm/expo-sqlite';
import {useLiveQuery} from 'drizzle-orm/expo-sqlite';
import {eq} from 'drizzle-orm';
import {tasks} from './db/schema';

// Configuration de la migration automatique (simplifiée ici : création table si inexistante)
// En production, on utiliserait le vrai système de migration.
const initializeDb = async (db: any) => {
    await db.execAsync(`
    PRAGMA journal_mode = WAL;
    CREATE TABLE IF NOT EXISTS tasks (
      id INTEGER PRIMARY KEY AUTOINCREMENT, 
      title TEXT NOT NULL, 
      is_completed BOOLEAN DEFAULT 0
    );
  `);
};

export default function App() {
    return (
        <SQLiteProvider databaseName="todo.db" onInit={initializeDb}>
            <TodoScreen/>
        </SQLiteProvider>
    );
}

function TodoScreen() {
    const sqlite = useSQLiteContext();
    const db = drizzle(sqlite);
    const [text, setText] = useState('');

    // Magie : useLiveQuery observe la table 'tasks'. 
    // Dès qu'un insert/update a lieu, ce composant re-render automatiquement.
    const {data} = useLiveQuery(
        db.select().from(tasks)
    );

    const addTask = async () => {
        if (!text.trim()) return;
        await db.insert(tasks).values({title: text, isCompleted: false});
        setText('');
    };

    const toggleTask = async (id: number, currentStatus: boolean) => {
        await db.update(tasks)
            .set({isCompleted: !currentStatus})
            .where(eq(tasks.id, id));
    };

    const deleteTask = async (id: number) => {
        await db.delete(tasks).where(eq(tasks.id, id));
    };

    return (
        <SafeAreaView style={styles.container}>
            <Text style={styles.header}>Ma Database Locale</Text>

            <View style={styles.inputRow}>
                <TextInput
                    style={styles.input}
                    value={text}
                    onChangeText={setText}
                    placeholder="Nouvelle tâche..."
                />
                <TouchableOpacity style={styles.btn} onPress={addTask}>
                    <Text style={styles.btnText}>Ajouter</Text>
                </TouchableOpacity>
            </View>

            <FlatList
                data={data}
                keyExtractor={(item) => item.id.toString()}
                renderItem={({item}) => (
                    <View style={styles.card}>
                        <TouchableOpacity
                            style={styles.checkArea}
                            onPress={() => toggleTask(item.id, item.isCompleted || false)}
                        >
                            <Text style={styles.checkbox}>
                                {item.isCompleted ? "✅" : "⬜"}
                            </Text>
                            <Text style={[styles.title, item.isCompleted && styles.strikethrough]}>
                                {item.title}
                            </Text>
                        </TouchableOpacity>

                        <TouchableOpacity onPress={() => deleteTask(item.id)}>
                            <Text style={styles.delete}>🗑️</Text>
                        </TouchableOpacity>
                    </View>
                )}
            />
        </SafeAreaView>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1, padding: 20, backgroundColor: '#f5f5f5'},
    header: {fontSize: 24, fontWeight: 'bold', marginBottom: 20, textAlign: 'center'},
    inputRow: {flexDirection: 'row', marginBottom: 20},
    input: {
        flex: 1, backgroundColor: 'white', padding: 15,
        borderRadius: 8, marginRight: 10
    },
    btn: {
        backgroundColor: 'blue', justifyContent: 'center',
        padding: 15, borderRadius: 8
    },
    btnText: {color: 'white', fontWeight: 'bold'},
    card: {
        flexDirection: 'row', alignItems: 'center', justifyContent: 'space-between',
        backgroundColor: 'white', padding: 15, marginBottom: 10, borderRadius: 8
    },
    checkArea: {flexDirection: 'row', alignItems: 'center', flex: 1},
    checkbox: {marginRight: 10, fontSize: 18},
    title: {fontSize: 16},
    strikethrough: {textDecorationLine: 'line-through', color: 'gray'},
    delete: {fontSize: 20}
});
```

## Auto-évaluation

<div>
Pourquoi l'architecture JSI est-elle plus performante que l'ancien Bridge pour SQLite ?

1. Elle utilise un serveur distant.
2. Elle compresse les données en ZIP.
3. Elle permet au JS d'appeler directement le C++ de manière synchrone sans sérialisation JSON.
4. Elle utilise Java au lieu de C++.

</div>

<div>
Quel est l'avantage principal d'utiliser un ORM comme Drizzle plutôt que du SQL brut ?

1. C'est plus rapide à l'exécution.
2. Cela évite les erreurs de syntaxe SQL et offre l'autocomplétion TypeScript (Type-Safety).
3. Cela permet d'utiliser MongoDB.
4. Cela réduit la taille de l'application.

</div>

<div>
Dans le code `tasks.id`, d'où vient la propriété `.id` ?

1. Elle est devinée par React.
2. Elle est définie dans le schéma TypeScript (`sqliteTable`).
3. C'est une méthode native de JavaScript.
4. Elle vient d'un fichier JSON externe.

</div>

<div>
Que se passe-t-il si vous ajoutez une colonne à votre schéma Drizzle mais que vous ne jouez pas de migration sur le téléphone de l'utilisateur ?

1. L'application plante dès qu'elle essaie d'accéder à cette nouvelle colonne (erreur "no such column").
2. SQLite ajoute la colonne automatiquement.
3. L'application télécharge une nouvelle base de données.
4. Rien, ça marche parfaitement.

</div>

<div>
Expliquez le concept de "Source unique de vérité" (Single Source of Truth) avec une base de données locale.
(Question ouverte)
</div>

#### Correction Auto-évaluation {collapsible="true"}

1. **3. Elle permet au JS d'appeler directement le C++...** : C'est la clé de la performance des nouvelles libs React
   Native.
2. **2. Cela évite les erreurs de syntaxe...** : La sécurité et la productivité sont les atouts majeurs.
3. **2. Elle est définie dans le schéma...** : Drizzle utilise cette définition pour générer le SQL.
4. **1. L'application plante...** : La structure physique de la base (fichier .db) n'est pas synchronisée avec votre
   code JS.
5. **Réponse ouverte :** L'interface utilisateur ne stocke pas les données elle-même (dans un state local temporaire).
   Elle ne fait que *refléter* ce qu'il y a dans la base de données. Si on ajoute une tâche, on l'écrit en DB. La DB
   notifie l'UI, qui se met à jour. Cela garantit que les données affichées sont toujours celles qui sont persistées.

## Conclusion

Vous savez maintenant gérer des données sérieuses.

* `AsyncStorage` est pour les réglages simples (Thème sombre : oui/non).
* **SQLite + Drizzle** est pour les données métier (Clients, Commandes, Messages).

En maîtrisant la base de données locale, vous ouvrez la porte aux applications "Offline-First" robustes, capables de
gérer des milliers d'éléments sans ralentissement.

### Pour aller plus loin

* **Recherche Full-Text (FTS) :** Utilisez le module FTS de SQLite pour permettre une recherche ultra-rapide dans du
  texte (comme un moteur de recherche interne).
* **Sync Engine :** Le défi ultime. Synchroniser votre base SQLite locale avec une base PostgreSQL distante (serveur)
  quand le réseau revient (Gestion des conflits, timestamp, etc.). Regardez `PowerSync` ou `WatermelonDB` pour ces cas
  avancés.

## Suggestions de Projets

* **Niveau Débutant : "Journal de Dépenses"**
    * Table `Depenses` (montant, categorie, date).
    * Afficher le total des dépenses du mois (requête SQL SUM ou aggrégation Drizzle).

* **Niveau Intermédiaire : "Catalogue Produit Offline"**
    * Importer un gros fichier JSON de 1000 produits dans SQLite au premier lancement.
    * Implémenter des filtres performants (Prix < 50€ ET Catégorie = 'Vêtements') via des requêtes `where()`.

* **Niveau Avancé : "App de Chat Chiffrée"**
    * Stocker les messages en local.
    * Utiliser `SQLCipher` (via configuration expo-sqlite) pour chiffrer le fichier `.db` avec un mot de passe, rendant
      les données illisibles si on vole le téléphone.