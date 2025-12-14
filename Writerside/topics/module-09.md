# Module 9 : Le SDK Expo (Accès Hardware)


Le web est "prisonnier" du navigateur. Une application native, elle, a des super-pouvoirs : elle peut voir (Caméra),
entendre (Micro), savoir où elle est (GPS), ressentir le mouvement (Accéléromètre) et vibrer (Haptics).

Expo fournit une collection gigantesque de modules universels prêts à l'emploi pour accéder à ces capteurs : c'est ce
qu'on appelle le **SDK Expo**. Plus besoin de configurer Gradle ou CocoaPods manuellement pour chaque capteur, tout est
standardisé.

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Explorer et installer les modules du SDK (ex: `expo-location`, `expo-camera`).
* Comprendre le cycle de vie critique des **Permissions** (Demander -> Vérifier -> Utiliser).
* Gérer le refus de l'utilisateur proprement (UX/UI).
* Utiliser le retour haptique pour améliorer l'expérience tactile.

---

## 1. Le principe des Permissions

### Introduction : "Jacques a dit..."

Sur mobile, la règle est stricte : **Confidentialité par défaut**.
Vous ne pouvez pas accéder à la vie privée de l'utilisateur (sa position, ses photos, ses contacts) sans son accord
explicite.

Si vous essayez d'exécuter `Location.getCurrentPositionAsync()` sans avoir obtenu la permission, l'application lancera
une erreur fatale.

### Le Cycle (Flow)

Le pattern est toujours le même avec Expo :

1. **Check (Vérifier) :** Est-ce que j'ai déjà la permission ? (`getPermissionsAsync`)
2. **Request (Demander) :** Si non, je la demande. Cela ouvre une pop-up système. (`requestPermissionsAsync`)
3. **Result (Résultat) :**
    * *Granted (Accordé)* : Super, je lance la fonction.
    * *Denied (Refusé)* : Mince. J'affiche un message gentil expliquant pourquoi j'en avais besoin, et je désactive la
      fonctionnalité.

### Diagramme de Séquence

```plantuml
@startuml
skinparam sequenceMessageAlign center
actor User
participant App
participant "Expo SDK" as SDK
participant "OS (Android/iOS)" as OS

App -> SDK : requestForegroundPermissionsAsync()
activate SDK

SDK -> OS : Demande affichage pop-up système
activate OS

OS -> User : "Autoriser l'app à accéder à la position ?"
User --> OS : "Oui" (Granted)

OS --> SDK : Status: GRANTED
deactivate OS

SDK --> App : Status: GRANTED
deactivate SDK

App -> SDK : getCurrentPositionAsync()
SDK --> App : { lat: 48.85, long: 2.35 }
@enduml
```

---

## 2. Géolocalisation (`expo-location`)

### Introduction

C'est le module le plus courant. Il permet de connaître la position GPS.
Attention : Le GPS consomme de la batterie. On peut choisir la précision (haute ou basse).

### Mise en Pratique

Commençons par installer le module :

```bash
npx expo install expo-location
```

Le code typique ressemble à ça :

```javascript
let {status} = await Location.requestForegroundPermissionsAsync();
if (status !== 'granted') {
    alert('Permission refusée');
    return;
}
let location = await Location.getCurrentPositionAsync({});
```

---

## 3. Feedback Haptique (`expo-haptics`)

### Introduction {id="introduction_1"}

Le retour haptique, c'est la petite vibration subtile que vous sentez quand vous réglez une heure sur l'iPhone, ou quand
vous likez un tweet.
Ce n'est pas la grosse vibration "BZZZZ" d'un appel. C'est un "toc" sec et précis.
Cela ajoute une dimension tactile à votre app.

### Utilisation

C'est très simple, pas besoin de permission !

```bash
npx expo install expo-haptics
```

```javascript
import * as Haptics from 'expo-haptics';

// Quand l'utilisateur appuie sur un bouton important
const onPress = () => {
    Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);
    // ... action ...
};

// Quand une tâche est réussie (ex: Paiement validé)
const onSuccess = () => {
    Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success);
};
```

---

## TP Guidé : "Où suis-je ?" (GPS + Haptics)

Nous allons créer un composant qui :

1. Affiche un bouton "Me Localiser".
2. Vibre légèrement quand on clique.
3. Demande la permission GPS.
4. Si accordé, affiche la Latitude, Longitude et l'adresse postale (Reverse Geocoding).
5. Vibre "Succès" quand les données arrivent.

### Étape 1 : Installation

Installez les dépendances :

```bash
npx expo install expo-location expo-haptics
```

### Étape 2 : Le Code

Créez un nouveau fichier `app/where-am-i.js`.

```javascript
import React, {useState} from 'react';
import {View, Text, Button, StyleSheet, ActivityIndicator} from 'react-native';
import * as Location from 'expo-location';
import * as Haptics from 'expo-haptics';

export default function WhereAmI() {
    const [location, setLocation] = useState(null);
    const [address, setAddress] = useState(null);
    const [errorMsg, setErrorMsg] = useState(null);
    const [loading, setLoading] = useState(false);

    const handleLocate = async () => {
        // 1. Feedback Tactile (Click)
        Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Medium);

        setLoading(true);
        setErrorMsg(null);
        setLocation(null);
        setAddress(null);

        try {
            // 2. Demander la permission
            let {status} = await Location.requestForegroundPermissionsAsync();

            if (status !== 'granted') {
                setErrorMsg('Permission refusée ! Nous ne pouvons pas vous localiser.');
                setLoading(false);
                return;
            }

            // 3. Récupérer la position
            let loc = await Location.getCurrentPositionAsync({});
            setLocation(loc);

            // 4. Reverse Geocoding (Lat/Long -> Adresse)
            let addresses = await Location.reverseGeocodeAsync({
                latitude: loc.coords.latitude,
                longitude: loc.coords.longitude
            });

            if (addresses.length > 0) {
                setAddress(addresses[0]);
            }

            // 5. Feedback Tactile (Success)
            Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success);

        } catch (error) {
            setErrorMsg(error.message);
        } finally {
            setLoading(false);
        }
    };

    return (
        <View style={styles.container}>
            <Button title="📍 Où suis-je ?" onPress={handleLocate} disabled={loading}/>

            {loading && <ActivityIndicator size="large" color="#0000ff" style={{marginTop: 20}}/>}

            {errorMsg ? <Text style={styles.error}>{errorMsg}</Text> : null}

            {location && (
                <View style={styles.resultContainer}>
                    <Text style={styles.coords}>
                        Lat: {location.coords.latitude.toFixed(4)} | Long: {location.coords.longitude.toFixed(4)}
                    </Text>
                    {address && (
                        <Text style={styles.address}>
                            {address.street}, {address.city} {"\n"}
                            {address.region}, {address.country}
                        </Text>
                    )}
                </View>
            )}
        </View>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1, alignItems: 'center', justifyContent: 'center', padding: 20},
    error: {color: 'red', marginTop: 20, textAlign: 'center'},
    resultContainer: {marginTop: 20, alignItems: 'center', backgroundColor: '#f0f0f0', padding: 15, borderRadius: 10},
    coords: {fontSize: 16, fontWeight: 'bold', marginBottom: 10},
    address: {fontSize: 14, color: '#555', textAlign: 'center'}
});
```

### Correction Complète du TP

{collapsible="true"}
> **Astuces pour tester :**
> * **Émulateur Android :** Il faut souvent définir une position fictive. Cliquez sur les 3 points ("Extended
    Controls") > Location > Sélectionnez un point sur la carte > "Set Location".
> * **Simulateur iOS :** Menu Features > Location > Custom Location (ou Apple).
> * **Vrai Téléphone :** C'est le meilleur test. Vérifiez que la vibration fonctionne !
>
> *Note : `reverseGeocodeAsync` nécessite une connexion internet pour interroger les serveurs de cartographie.*

---

## Auto-évaluation

### QCM

**1. Quelle est la première étape OBLIGATOIRE avant d'utiliser la caméra ou le GPS ?**

1. Importer la librairie.
2. Demander la permission à l'utilisateur (`requestPermissionsAsync`).
3. Vérifier la connexion internet.

**2. Que se passe-t-il si l'utilisateur refuse la permission "Location" ?**

1. L'application se ferme automatiquement.
2. L'application continue de fonctionner, mais la fonction `getCurrentPositionAsync` renverra une erreur ou ne
   s'exécutera pas. C'est au développeur de gérer ce cas.
3. Expo force l'activation du GPS à distance.

**3. À quoi sert le module `expo-haptics` ?**

1. À faire sonner le téléphone.
2. À afficher des notifications visuelles.
3. À fournir un retour tactile (vibrations précises) pour améliorer l'expérience utilisateur.

### Questions Ouvertes

**4. Expliquez pourquoi l'expérience utilisateur est meilleure si on utilise `expo-haptics` lors d'un succès (ex:
paiement validé).**

**5. Si je veux accéder à la position de l'utilisateur même quand l'application est fermée (Background Location), est-ce
que le module `expo-location` standard suffit ?**

### Correction Auto-évaluation {collapsible="true"}

**Réponses QCM :**

1. **2** (Sans permission, l'OS bloque l'accès hardware).
2. **2** (C'est le scénario "Happy Path" vs "Unhappy Path").
3. **3** (C'est le sens du toucher numérique).

**Réponses Questions Ouvertes :**

4. Le retour haptique confirme physiquement à l'utilisateur que son action a été prise en compte. Cela crée une
   sensation de "réalisme" et de réactivité. Un succès validé par une petite vibration rassure inconsciemment
   l'utilisateur.
5. Non, c'est beaucoup plus complexe. Il faut configurer des permissions spéciales ("Always Allow" au lieu de "While
     Using") et définir une tâche de fond (Task Manager). De plus, cela nécessite souvent d'ajouter des configurations
     dans le `app.json` (voir Module 10 sur les Config Plugins).

---

## Conclusion

Vous avez transformé votre téléphone en outil intelligent.
Vous savez maintenant interagir avec le monde physique.

Mais attention : "Un grand pouvoir implique de grandes responsabilités". N'abusez pas des permissions. Ne demandez le
GPS que si c'est vraiment utile. Sinon, l'utilisateur désinstallera votre app.

Maintenant, voyons comment modifier la configuration profonde de l'application (comme ajouter des permissions spéciales
dans le Manifest Android) sans toucher au code natif.
Rendez-vous au **Module 10 : Configuration Native Avancée**.