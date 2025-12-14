# Module 11 : Stockage Sécurisé

Une application doit souvent se souvenir de choses : "L'utilisateur est-il connecté ?", "Quel est son token API ?", "
A-t-il déjà vu le tutoriel ?", "Préfère-t-il le mode sombre ?".

Pour cela, on utilise la **persistance de données**. Mais attention ! On ne stocke pas tout au même endroit.
Stocker un mot de passe dans un fichier texte simple est une faute grave.

Dans ce module, nous allons apprendre à utiliser le "Coffre-fort" du téléphone.

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Distinguer `AsyncStorage` (Préférences) et `SecureStore` (Secrets).
* Comprendre pourquoi le stockage sécurisé est asynchrone.
* Implémenter un cycle complet d'authentification : Sauvegarder, Lire, et Supprimer un token de manière sécurisée.

---

## 1. Le Coffre-fort vs Le Post-it

### Introduction : L'analogie

Il existe deux manières principales de stocker des données simples sur le mobile :

1. **AsyncStorage (Le Post-it) :**
    * C'est comme coller un post-it sur le frigo.
    * C'est facile, rapide, mais **tout le monde peut le lire** si on a accès physiquement à l'appareil (ou via un
      backup non chiffré).
    * **Usage :** Préférences UI (Langue, Thème), Cache non sensible, État "Déjà vu".

2. **SecureStore (Le Coffre-fort) :**
    * C'est un coffre-fort numérique verrouillé.
    * Sur iOS, il utilise le **Keychain**. Sur Android, le **Keystore**.
    * Les données sont **chiffrées** par une puce dédiée du téléphone. Même si on vole le fichier, on ne peut pas le
      lire sans la clé matérielle.
    * **Usage :** Tokens d'authentification (JWT), Mots de passe, Clés API privées.

### Diagramme de sécurité

```plantuml
@startuml
skinparam componentStyle rectangle

package "Application" {
    [Thème UI (Dark/Light)] as Theme
    [Token API (JWT)] as Token
}

package "Stockage Téléphone" {
    node "AsyncStorage" as Async {
        [Fichier JSON/XML]
        note right: Lisible en clair\n(Base64 ou Texte)
    }
    
    node "SecureStore" as Secure {
        [Keychain / Keystore]
        note right: Chiffré matériellement\n(AES-256)
    }
}

Theme --> Async : OK ✅
Token --> Async : ❌ DANGER (Faille de sécurité)
Token --> Secure : ✅ RECOMMANDÉ
@enduml
```

<warning>
    <strong>Note sur le Web :</strong> <code>expo-secure-store</code> ne fonctionne pas sur la version Web de React Native, car les navigateurs n'ont pas accès au Keychain système. Si vous visez aussi le web, il faut prévoir un plan B (comme stocker dans le localStorage, même si c'est moins sécurisé).
</warning>

---

## 2. Implémenter `expo-secure-store`

### Installation

```bash
npx expo install expo-secure-store
```

### Les Méthodes Clés

Tout est **Asynchrone** (`Promise`), car l'accès au disque et le déchiffrement prennent quelques millisecondes.

* `setItemAsync(key, value)` : Écrire (La valeur doit être une chaîne de caractères).
* `getItemAsync(key)` : Lire (Renvoie `null` si la clé n'existe pas).
* `deleteItemAsync(key)` : Supprimer.

---

## TP Guidé : Persistance de Connexion

Nous allons créer un écran de Login fictif.
Quand on clique sur "Login", on génère un faux token et on le sauvegarde.
Si on ferme et rouvre l'application, l'écran doit se souvenir que nous sommes connectés.

### Étape 1 : Le Service d'Abstraction

Créer un fichier `services/authStorage.js`.
C'est une bonne pratique de ne pas appeler `SecureStore` partout dans les composants, mais de centraliser la logique.

```javascript
import * as SecureStore from 'expo-secure-store';

const KEY = 'auth_token'; // Le nom de la clé dans le coffre

// Sauvegarder
export async function saveToken(token) {
    await SecureStore.setItemAsync(KEY, token);
}

// Lire
export async function getToken() {
    return await SecureStore.getItemAsync(KEY);
}

// Supprimer (Logout)
export async function deleteToken() {
    await SecureStore.deleteItemAsync(KEY);
}
```

### Étape 2 : L'Interface Utilisateur

Dans `App.js` (ou un écran dédié), gérez l'état de connexion.

```javascript
import React, {useState, useEffect} from 'react';
import {View, Button, Text, TextInput, StyleSheet, ActivityIndicator} from 'react-native';
import {saveToken, getToken, deleteToken} from './services/authStorage';

export default function LoginScreen() {
    const [token, setToken] = useState(null);
    const [isLoading, setIsLoading] = useState(true);
    const [username, setUsername] = useState('');

    // 1. Au démarrage, on vérifie le coffre-fort
    useEffect(() => {
        checkLogin();
    }, []);

    const checkLogin = async () => {
        try {
            const savedToken = await getToken();
            setToken(savedToken);
        } catch (e) {
            console.error("Erreur lecture token", e);
        } finally {
            setIsLoading(false);
        }
    };

    const handleLogin = async () => {
        // Simulation d'un appel API qui renverrait un token
        const fakeToken = "secret-token-abc-" + Date.now();

        await saveToken(fakeToken); // On le met au chaud
        setToken(fakeToken); // On met à jour l'UI
    };

    const handleLogout = async () => {
        await deleteToken(); // On vide le coffre
        setToken(null);
    };

    if (isLoading) {
        return (
            <View style={styles.center}>
                <ActivityIndicator size="large"/>
                <Text>Vérification de l'identité...</Text>
            </View>
        );
    }

    return (
        <View style={styles.container}>
            {token ? (
                // Mode Connecté
                <View style={styles.card}>
                    <Text style={styles.title}>Bienvenue ! 👋</Text>
                    <Text style={styles.code}>Token: {token.substring(0, 15)}...</Text>
                    <Button title="Se déconnecter" onPress={handleLogout} color="red"/>
                </View>
            ) : (
                // Mode Déconnecté
                <View style={styles.card}>
                    <Text style={styles.title}>Connexion</Text>
                    <TextInput
                        placeholder="Nom d'utilisateur"
                        value={username}
                        onChangeText={setUsername}
                        style={styles.input}
                    />
                    <Button title="Se connecter" onPress={handleLogin}/>
                </View>
            )}
        </View>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1, justifyContent: 'center', padding: 20, backgroundColor: '#f5f5f5'},
    center: {flex: 1, justifyContent: 'center', alignItems: 'center'},
    card: {backgroundColor: 'white', padding: 30, borderRadius: 10, elevation: 5},
    title: {fontSize: 24, marginBottom: 20, textAlign: 'center', fontWeight: 'bold'},
    input: {borderWidth: 1, borderColor: '#ccc', padding: 10, marginBottom: 20, borderRadius: 5},
    code: {color: 'gray', marginBottom: 20, textAlign: 'center', fontFamily: 'monospace'}
});
```

### Correction TP

{collapsible="true"}
> **Testez le flux :**
> 1. Lancez l'app. Vous voyez le formulaire de connexion.
> 2. Cliquez sur "Se connecter". L'écran change ("Bienvenue").
> 3. **Le test ultime :** Recharger l'application (Secouez le téléphone -> Reload, ou tapez `r` dans le terminal).
> 4. L'application doit afficher brièvement le spinner "Vérification..." puis afficher directement "Bienvenue" sans
     redemander le login.
> 5. Cliquez sur Logout. Rechargez l'app. Vous devez revenir au formulaire.

---

## Auto-évaluation

### QCM

**1. Quelle est la différence principale entre `SecureStore` et `AsyncStorage` ?**

1. SecureStore est payant, AsyncStorage est gratuit.
2. SecureStore chiffre les données (sécurité), AsyncStorage stocke en clair (préférences).
3. SecureStore est plus rapide.

**2. Que se passe-t-il si j'essaie de stocker un Objet JavaScript (`{ id: 1 }`) directement dans SecureStore ?**

1. Ça marche.
2. Ça plante. SecureStore n'accepte que des chaînes de caractères (Strings). Il faut utiliser `JSON.stringify()`.
3. L'objet est automatiquement converti en PDF.

**3. Pourquoi les méthodes de SecureStore sont-elles asynchrones (`await`) ?**

1. Pour faire joli.
2. Parce qu'elles font appel à une base de données distante.
3. Parce qu'elles accèdent au système de fichiers et au module de chiffrement matériel, ce qui n'est pas instantané. Il
   ne faut pas bloquer l'interface pendant ce temps.

### Questions Ouvertes

**4. Citez deux exemples de données que vous pouvez stocker dans `AsyncStorage` sans risque.**

**5. Sur Android, quel composant système est utilisé par `expo-secure-store` pour garantir la sécurité ?**

### Correction Auto-évaluation {collapsible="true"}

**Réponses QCM :**

1. **2** (La sécurité est le critère de choix).
2. **2** (Il faut toujours sérialiser vos objets en String avant de stocker).
3. **3** (Tout accès disque/IO doit être asynchrone pour ne pas figer l'UI).

**Réponses Questions Ouvertes :**

4. Le choix du thème (Dark/Light), la langue préférée de l'utilisateur, un drapeau "Tutoriel déjà vu", ou le cache
   d'une liste de produits (non confidentielle) pour un affichage hors-ligne.
5. Le **Android Keystore System**. Il permet de stocker des clés cryptographiques dans un conteneur matériel, ce qui
     les rend très difficiles à extraire, même si le téléphone est compromis (sauf root avancé).

---

## Conclusion

Félicitations ! Vous avez terminé la partie "Développement et Architecture" du cours.

Votre application est complète :

* Elle est belle (Flexbox, Images).
* Elle est performante (FlashList).
* Elle est navigable (Router).
* Elle est connectée au monde (API, Hardware).
* Elle est sécurisée (SecureStore).

Il reste une étape cruciale : **Sortir de votre ordinateur.**
Comment transformer ce code en une application téléchargeable sur le Google Play Store ou l'App Store ? Comment la
mettre à jour sans passer par la validation Apple ?

Nous abordons la dernière ligne droite : **L'Industrialisation (DevOps Mobile)**.
Rendez-vous au **Module 12 : Development Builds**.