# Module 23 : Cartographie Interactive et Géolocalisation

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Intégrer des cartes natives (Google Maps sur Android, Apple Maps sur iOS) avec `react-native-maps`.
* Configurer correctement les clés d'API Google (le point critique).
* Géolocaliser l'utilisateur et suivre ses déplacements avec `expo-location`.
* Placer des marqueurs personnalisés et dessiner sur la carte.

## Introduction : Ne perdez pas le Nord

Imaginez que vous deviez guider un touriste dans votre ville.
Option A : Vous lui donnez une photo statique d'un plan papier. Il ne peut pas zoomer, il ne sait pas où il est, et le
plan ne se met pas à jour.
Option B : Vous lui donnez un GPS moderne. Il voit sa position (le point bleu), il peut rechercher des restaurants et
voir le trafic.

Dans le développement mobile, afficher une image de carte ne suffit pas. Les utilisateurs s'attendent à l'
interactivité : pincer pour zoomer, pivoter, cliquer sur des points d'intérêt.
Cependant, contrairement au web où une simple `<iframe>` suffit, sur mobile, nous utilisons les composants natifs
ultra-performants du téléphone. Cela demande une configuration rigoureuse, notamment pour les clés de sécurité.

## Notions Abordées

| Notion                  | Compétence Visée (REAC)                                       |
|:------------------------|:--------------------------------------------------------------|
| `react-native-maps`     | Intégrer des services de cartographie.                        |
| API Keys (Google Cloud) | Configurer l'environnement technique et sécuriser les accès.  |
| `Region` & `Delta`      | Maîtriser l'affichage et l'échelle des données géographiques. |
| `expo-location`         | Exploiter les capteurs du terminal mobile.                    |

## 1. Le Standard : react-native-maps

### L'histoire

React Native ne possède pas de composant "Carte" par défaut. La communauté a créé `react-native-maps` qui est devenu le
standard officiel, supporté par Expo.
Sous le capot, ce composant est un caméléon :

* Sur **iOS**, il utilise **Apple Maps** (MapKit) par défaut.
* Sur **Android**, il utilise **Google Maps**.

### Configuration Critique (Attention !)

C'est ici que 80% des étudiants bloquent. Sur Android, Google Maps ne s'affiche pas sans une clé API valide. Si la clé
est mauvaise, l'application plante ou affiche une carte vide (grise/beige) avec le logo Google.

**Les étapes clés :**

1. Aller sur Google Cloud Console.
2. Créer un projet et activer le **"Maps SDK for Android"**.
3. Créer une **API Key**.
4. L'ajouter dans `app.json`.

```json
{
  "expo": {
    "android": {
      "config": {
        "googleMaps": {
          "apiKey": "VOTRE_CLE_API_GOOGLE_CLOUD"
        }
      }
    }
  }
}
```

<warning>
Cette configuration nécessite un nouveau build de développement (Prebuild) pour être prise en compte sur Android. Un simple rechargement JS ne suffit pas car on touche aux fichiers natifs (AndroidManifest.xml).
</warning>

### Diagramme d'Architecture

```plantuml
@startuml
package "React Native Code" {
  [MapView]
}

package "Native Layer" {
  [Wrapper Android]
  [Wrapper iOS]
}

package "Providers" {
  [Google Maps SDK]
  [Apple MapKit]
}

[MapView] --> [Wrapper Android] : Si Android
[MapView] --> [Wrapper iOS] : Si iOS

[Wrapper Android] --> [Google Maps SDK] : Requiert API Key
[Wrapper iOS] --> [Apple MapKit] : Natif (Pas de clé requise)
@enduml
```

### Exemple de Code Simple

```tsx
import React from 'react';
import MapView from 'react-native-maps';
import {StyleSheet, View} from 'react-native';

export default function BasicMap() {
    return (
        <View style={styles.container}>
            <MapView style={styles.map}/>
        </View>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1},
    map: {width: '100%', height: '100%'},
});
```

## 2. Contrôler la Caméra (Région et Delta)

### L'histoire {id="l-histoire_3"}

Afficher la carte du monde, c'est bien. Afficher la rue de l'utilisateur, c'est mieux.
Pour cadrer la carte, on définit une `Region`.
Une région est composée de :

* `latitude` / `longitude` : Le centre de la carte.
* `latitudeDelta` / `longitudeDelta` : Le niveau de zoom. Plus le delta est petit, plus on est zoomé (on voit une petite
  portion de latitude).

### Analogie du Delta

Imaginez que vous tenez un cadre photo devant une carte murale.

* Si vous plaquez le cadre contre la carte (Delta petit), vous ne voyez que Paris.
* Si vous reculez de 2 mètres (Delta grand), vous voyez toute la France dans le cadre.

### Exercice 1 : Centrer sur la Tour Eiffel

Affichez une carte centrée sur la Tour Eiffel (Lat: 48.8584, Long: 2.2945).
Le zoom doit être assez proche pour voir le Champ de Mars (Delta environ 0.01).

#### Correction exercice 1 {collapsible="true"}

```tsx
import React from 'react';
import MapView from 'react-native-maps';
import {StyleSheet, View} from 'react-native';

export default function EiffelTowerMap() {
    return (
        <View style={styles.container}>
            <MapView
                style={styles.map}
                initialRegion={{
                    latitude: 48.8584,
                    longitude: 2.2945,
                    latitudeDelta: 0.01, // Zoom vertical
                    longitudeDelta: 0.01, // Zoom horizontal
                }}
            />
        </View>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1},
    map: {width: '100%', height: '100%'},
});
```

## 3. Géolocalisation avec expo-location

### L'histoire {id="l-histoire_2"}

Pour centrer la carte sur l'utilisateur, il faut d'abord savoir où il est. Cela implique des données privées, donc : *
*Permissions**.
Le module `expo-location` permet de demander l'accès et de récupérer les coordonnées GPS.

### Exemple de suivi (Tracking)

```tsx
import React, {useEffect, useState} from 'react';
import {Text, View} from 'react-native';
import * as Location from 'expo-location';

export default function GpsTracker() {
    const [location, setLocation] = useState<Location.LocationObject | null>(null);
    const [errorMsg, setErrorMsg] = useState<string | null>(null);

    useEffect(() => {
        (async () => {
            // 1. Demander la permission
            let {status} = await Location.requestForegroundPermissionsAsync();
            if (status !== 'granted') {
                setErrorMsg('Permission refusée');
                return;
            }

            // 2. Récupérer la position actuelle
            let location = await Location.getCurrentPositionAsync({});
            setLocation(location);
        })();
    }, []);

    if (errorMsg) return <Text>{errorMsg}</Text>;

    return (
        <View>
            <Text>Latitude: {location?.coords.latitude}</Text>
            <Text>Longitude: {location?.coords.longitude}</Text>
        </View>
    );
}
```

## 4. Marqueurs et Personnalisation

### L'histoire {id="l-histoire_1"}

Les épingles rouges par défaut (Markers) sont ennuyeuses et ne donnent pas d'information contextuelle. Si vous faites
une app pour trouver des bornes de recharge électrique, vous voulez une icône d'éclair, pas une épingle rouge.
`react-native-maps` permet d'utiliser n'importe quel composant React comme marqueur.

### Structure du Marqueur

* `<Marker>` : Le point sur la carte.
* `<Callout>` : La bulle d'information qui s'ouvre au clic (natif iOS/Android).

### Exemple Concret

```tsx
<MapView region={...}>
    <Marker
        coordinate={{latitude: 48.8584, longitude: 2.2945}}
        title="Tour Eiffel"
        description="Le symbole de Paris"
    >
        {/* Contenu visuel personnalisé du marqueur */}
        <View style={{backgroundColor: 'blue', padding: 5, borderRadius: 5}}>
            <Text style={{color: 'white'}}>🗼</Text>
        </View>

        {/* Bulle d'info personnalisée (optionnel) */}
        <Callout>
            <View style={{width: 100}}>
                <Text style={{fontWeight: 'bold'}}>Info</Text>
                <Text>Il y a du monde aujourd'hui.</Text>
            </View>
        </Callout>
    </Marker>
</MapView>
```

## TP Récapitulatif : CinéMap

Vous allez créer une application pour trouver les cinémas autour de soi.

**Données simulées :**

```ts
const CINEMAS = [
    {id: 1, name: "Le Grand Rex", lat: 48.870, lon: 2.348},
    {id: 2, name: "UGC Les Halles", lat: 48.862, lon: 2.346},
    {id: 3, name: "MK2 Bibliothèque", lat: 48.833, lon: 2.378},
];
```

**Objectifs :**

1. Demander la permission de localisation au lancement.
2. Afficher la carte centrée sur l'utilisateur (ou Paris par défaut si refus).
3. Afficher un Marqueur pour chaque cinéma.
    * Le marqueur doit être un carré violet.
4. Au clic sur un marqueur, afficher le nom du cinéma dans une bulle (`Callout`).
5. Ajouter un bouton flottant (FAB) "Me localiser" qui recentre la carte sur la position GPS de l'utilisateur.

<note>
Pour recentrer la carte par programmation, vous aurez besoin d'une `ref` vers le MapView et de la méthode `animateToRegion`.
</note>

#### Correction du TP {collapsible="true"}

```tsx
import React, {useEffect, useState, useRef} from 'react';
import {StyleSheet, View, Text, TouchableOpacity, Alert} from 'react-native';
import MapView, {Marker, Callout, Region} from 'react-native-maps';
import * as Location from 'expo-location';

// Données
const CINEMAS = [
    {id: 1, name: "Le Grand Rex", lat: 48.870, lon: 2.348},
    {id: 2, name: "UGC Les Halles", lat: 48.862, lon: 2.346},
    {id: 3, name: "MK2 Bibliothèque", lat: 48.833, lon: 2.378},
];

const PARIS_REGION = {
    latitude: 48.8566,
    longitude: 2.3522,
    latitudeDelta: 0.1,
    longitudeDelta: 0.1,
};

export default function CineMap() {
    const [location, setLocation] = useState<Location.LocationObject | null>(null);
    const mapRef = useRef<MapView>(null);

    useEffect(() => {
        (async () => {
            let {status} = await Location.requestForegroundPermissionsAsync();
            if (status !== 'granted') {
                Alert.alert('Permission refusée', 'La carte sera centrée sur Paris.');
                return;
            }

            let userLocation = await Location.getCurrentPositionAsync({});
            setLocation(userLocation);
        })();
    }, []);

    const centerOnUser = () => {
        if (location && mapRef.current) {
            const userRegion: Region = {
                latitude: location.coords.latitude,
                longitude: location.coords.longitude,
                latitudeDelta: 0.05,
                longitudeDelta: 0.05,
            };
            mapRef.current.animateToRegion(userRegion, 1000); // Animation 1s
        } else {
            Alert.alert("Position inconnue", "Attendez que le GPS vous localise.");
        }
    };

    return (
        <View style={styles.container}>
            <MapView
                ref={mapRef}
                style={styles.map}
                initialRegion={PARIS_REGION}
                showsUserLocation={true} // Affiche le point bleu natif
                showsMyLocationButton={false} // On fait notre propre bouton
            >
                {CINEMAS.map((cinema) => (
                    <Marker
                        key={cinema.id}
                        coordinate={{latitude: cinema.lat, longitude: cinema.lon}}
                        title={cinema.name}
                    >
                        {/* Custom Marker View */}
                        <View style={styles.markerContainer}>
                            <View style={styles.markerSquare}/>
                            <View style={styles.markerArrow}/>
                        </View>

                        <Callout>
                            <View style={styles.callout}>
                                <Text style={styles.calloutTitle}>{cinema.name}</Text>
                                <Text>Cinéma partenaire</Text>
                            </View>
                        </Callout>
                    </Marker>
                ))}
            </MapView>

            {/* Bouton FAB "Me Localiser" */}
            <TouchableOpacity style={styles.fab} onPress={centerOnUser}>
                <Text style={styles.fabText}>📍 Moi</Text>
            </TouchableOpacity>
        </View>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1},
    map: {width: '100%', height: '100%'},

    // Styles du Marqueur
    markerContainer: {alignItems: 'center'},
    markerSquare: {
        width: 30,
        height: 30,
        backgroundColor: '#8e44ad', // Violet
        borderRadius: 5,
        borderWidth: 2,
        borderColor: 'white',
    },
    markerArrow: {
        width: 0,
        height: 0,
        backgroundColor: 'transparent',
        borderStyle: 'solid',
        borderLeftWidth: 5,
        borderRightWidth: 5,
        borderTopWidth: 8,
        borderLeftColor: 'transparent',
        borderRightColor: 'transparent',
        borderTopColor: '#8e44ad',
    },

    // Styles du Callout
    callout: {padding: 5, alignItems: 'center'},
    calloutTitle: {fontWeight: 'bold', fontSize: 16},

    // Styles du Bouton Flottant
    fab: {
        position: 'absolute',
        bottom: 30,
        right: 30,
        backgroundColor: 'white',
        paddingVertical: 15,
        paddingHorizontal: 20,
        borderRadius: 30,
        elevation: 5, // Ombre Android
        shadowColor: '#000', // Ombre iOS
        shadowOffset: {width: 0, height: 2},
        shadowOpacity: 0.25,
        shadowRadius: 3.84,
    },
    fabText: {fontWeight: 'bold', color: '#333'}
});
```

## Auto-évaluation

<div>
Quel fichier doit-on modifier pour ajouter la clé API Google Maps sur Android ?

1. `package.json`
2. `app.json` (ou `app.config.js`)
3. `index.js`
4. `google-services.json`

</div>

<div>
Que représente le `latitudeDelta` dans une Région ?

1. La vitesse de déplacement de la carte.
2. L'étendue verticale de la zone visible (niveau de zoom).
3. Le décalage horaire.
4. La précision du GPS.

</div>

<div>
Comment rendre un Marqueur interactif pour afficher plus d'informations au clic ?

1. En utilisant `onPress` sur le Marqueur et un `Alert`.
2. En imbriquant un composant `<Callout>` à l'intérieur du `<Marker>`.
3. Ce n'est pas possible, les marqueurs sont statiques.
4. En changeant la couleur du marqueur.

</div>

<div>
Si `expo-location` retourne une erreur de permission, que devez-vous faire ?

1. Forcer l'activation du GPS.
2. Gérer le cas gracieusement (ex: afficher une carte par défaut ou un message d'explication).
3. Faire crasher l'application.
4. Relancer la demande en boucle jusqu'à acceptation.

</div>

<div>
Pourquoi la carte peut-elle apparaître vide (grille beige) sur un émulateur Android alors qu'elle fonctionne sur iOS ?
(Question ouverte)
</div>

#### Correction Auto-évaluation {collapsible="true"}

1. **2. `app.json`** : Dans la section `android.config.googleMaps.apiKey`.
2. **2. L'étendue verticale...** : Plus le delta est petit, plus le zoom est fort.
3. **2. En imbriquant un composant `<Callout>`...** : C'est le standard pour afficher les info-bulles.
4. **2. Gérer le cas gracieusement** : L'expérience utilisateur ne doit pas être brisée par un refus de permission.
5. **Réponse ouverte :** C'est généralement un problème de clé API Google Maps (absente, invalide, ou restrictions SHA-1
   incorrectes dans la console Google Cloud), ou parce que les Google Play Services ne sont pas à jour sur l'émulateur.
   iOS utilise Apple Maps qui ne nécessite pas de clé API tierce pour l'affichage de base.

## Conclusion

Vous savez maintenant intégrer le monde réel dans vos applications.

* Vous maîtrisez l'affichage de cartes natives.
* Vous savez gérer la position de l'utilisateur.
* Vous pouvez annoter la carte avec des informations pertinentes.

La cartographie est une compétence très demandée (Logistique, Food Tech, Voyage, Immobilier). La difficulté principale
reste la configuration des clés API : soyez rigoureux sur cette étape, et le reste suivra.

### Pour aller plus loin

* **Tracé d'itinéraires (Polylines) :** Dessiner le chemin entre le point A et le point B (nécessite d'interroger une
  API de routing comme Google Directions API pour obtenir les points).
* **Clustering :** Quand il y a 1000 cinémas, regrouper les marqueurs proches en une seule bulle "100" qui s'éclate au
  zoom (librairie `react-native-map-clustering`).

## Suggestions de Projets

* **Niveau Débutant : "Carnet de Vacances"**
    * L'utilisateur appuie longuement sur la carte (`onLongPress`) pour ajouter un marqueur "J'étais ici".
    * Les marqueurs sont sauvegardés dans `AsyncStorage` ou SQLite.

* **Niveau Intermédiaire : "Tracker de Running"**
    * Utiliser `watchPositionAsync` pour enregistrer la position chaque seconde.
    * Dessiner une `<Polyline>` qui suit le parcours de l'utilisateur en temps réel.

* **Niveau Avancé : "Clone Uber (Vue Carte)"**
    * Afficher une voiture (image personnalisée) qui se déplace doucement entre deux points (animation de coordonnées).
    * Gérer l'orientation de la voiture (rotation du marqueur) selon la direction.