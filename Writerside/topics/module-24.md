# Module 24 : Notifications (Locales et Push)

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :
*   Comprendre la différence fondamentale entre une notification Locale et une notification Push.
*   Obtenir les permissions nécessaires auprès de l'utilisateur (iOS et Android).
*   Planifier des notifications locales (Rappels, Réveils).
*   Gérer les notifications Push avec le service unifié d'Expo.
*   Réagir au clic sur une notification pour rediriger l'utilisateur vers un écran spécifique.

## Introduction : La tape sur l'épaule

Imaginez que vous avez créé la meilleure application du monde, mais personne ne l'ouvre. Pourquoi ? Parce que les utilisateurs oublient. Ils ont 50 autres applications installées.
La notification est le seul moyen pour votre application de sortir de sa boîte et de venir taper sur l'épaule de l'utilisateur pour lui dire : "Eh, j'ai quelque chose d'important pour toi".

Cependant, c'est une arme à double tranchant. Trop de notifications, et l'utilisateur désinstalle l'application. Des notifications pertinentes augmentent la rétention.
Nous verrons deux types :
1.  **Locales :** Générées par le téléphone lui-même (ex: "Ton minuteur est fini"). Pas besoin d'internet.
2.  **Push :** Envoyées par un serveur distant (ex: "Nouveau message de Pierre"). Nécessite internet.

## Notions Abordées

| Notion | Compétence Visée (REAC) |
| :--- | :--- |
| `expo-notifications` | Développer des interactions natives avancées. |
| Expo Push Token | Identifier un appareil de manière unique. |
| Listeners | Gérer les événements asynchrones du cycle de vie. |

## 1. La Permission : Le Sésame

### L'histoire
Sur Android (avant la version 13), les notifications étaient autorisées par défaut. Sur iOS, c'est l'inverse : c'est interdit par défaut.
Aujourd'hui, les deux plateformes exigent une demande explicite. Si vous ne demandez pas, rien ne s'affichera. Jamais.

### Configuration
`npx expo install expo-notifications`

### Le Code de demande
Il faut toujours vérifier le statut actuel avant de demander.

```tsx
import * as Notifications from 'expo-notifications';
import { Alert, Platform } from 'react-native';

async function requestPermissions() {
  const { status: existingStatus } = await Notifications.getPermissionsAsync();
  let finalStatus = existingStatus;

  // Si pas déjà accordé, on demande
  if (existingStatus !== 'granted') {
    const { status } = await Notifications.requestPermissionsAsync();
    finalStatus = status;
  }

  if (finalStatus !== 'granted') {
    Alert.alert('Erreur', 'Pas de permission pour les notifications !');
    return false;
  }
  return true;
}
```

## 2. Notifications Locales (Sans Serveur)

### L'histoire {id="l-histoire_3"}
Vous faites une application de "To-Do List". L'utilisateur met une tâche "Sortir la pizza du four" dans 20 minutes.
Vous n'avez pas besoin d'un serveur complexe pour cela. Le téléphone sait compter le temps. Vous pouvez dire à l'OS : "Dans 1200 secondes, affiche ce message". Même si l'application est tuée ou le téléphone en mode avion, le message s'affichera.

### Configuration du Handler
Par défaut, si l'application est ouverte (au premier plan), la notification ne s'affiche pas visuellement. Il faut configurer le `NotificationHandler` pour changer cela.

```tsx
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: true,
    shouldSetBadge: false,
  }),
});
```

### Planification

```tsx
import { Button } from 'react-native';

export default function AlarmButton() {
  const scheduleAlarm = async () => {
    await Notifications.scheduleNotificationAsync({
      content: {
        title: "C'est l'heure !",
        body: "Votre pizza est prête 🍕",
        sound: 'default',
      },
      trigger: {
        seconds: 5, // S'affiche dans 5 secondes
      },
    });
  };

  return <Button title="Lancer minuteur" onPress={scheduleAlarm} />;
}
```

### Exercice 1 : Le Rappel d'Hydratation
Créez un bouton "Rappelle-moi de boire".
Au clic :
1.  Demandez la permission.
2.  Si accordée, planifiez une notification locale qui se déclenchera dans 10 secondes.
3.  Titre : "Hydratation", Corps : "Il est temps de boire un verre d'eau !".

#### Correction exercice 1 {collapsible="true"}

```tsx
import React, { useEffect } from 'react';
import { View, Button, StyleSheet, Alert } from 'react-native';
import * as Notifications from 'expo-notifications';

// Configuration pour voir la notif même si l'app est active
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: true,
    shouldSetBadge: false,
  }),
});

export default function WaterReminder() {
  
  const handleReminder = async () => {
    // 1. Permissions
    const { status } = await Notifications.requestPermissionsAsync();
    if (status !== 'granted') {
      Alert.alert("Permission refusée");
      return;
    }

    // 2. Planification
    await Notifications.scheduleNotificationAsync({
      content: {
        title: "Hydratation",
        body: "Il est temps de boire un verre d'eau !",
      },
      trigger: {
        seconds: 10,
      },
    });
    
    Alert.alert("Rappel programmé dans 10s");
  };

  return (
    <View style={styles.container}>
      <Button title="Rappelle-moi de boire" onPress={handleReminder} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center' }
});
```

## 3. Notifications Push (Avec Serveur)

### L'histoire {id="l-histoire_2"}
Pour envoyer un message à un utilisateur précis (ex: "Pierre a aimé votre photo"), votre serveur doit savoir à quel téléphone l'envoyer.
Chaque téléphone possède une adresse unique appelée **Push Token**.
Cependant, Apple (APNS) et Google (FCM) ont des systèmes différents. Expo simplifie cela avec un service intermédiaire. Votre serveur envoie le message à Expo, et Expo se débrouille pour parler à Apple ou Google.

### Diagramme de flux

```plantuml
@startuml
participant "App Mobile" as App
participant "Expo Push Service" as Expo
participant "Votre Backend" as Server
participant "Apple / Google" as Cloud

== Enregistrement ==
App -> Expo : getExpoPushTokenAsync()
Expo --> App : Retourne "ExponentPushToken[123abc...]"
App -> Server : Sauvegarde Token (User ID + Token)

== Envoi ==
Server -> Server : Décide d'envoyer une notif
Server -> Expo : POST /send (to: "ExponentPushToken...", body: "Salut")
Expo -> Cloud : Transfère au bon service (FCM/APNS)
Cloud -> App : Affiche la notification sur le téléphone
@enduml
```

### Récupération du Token
C'est la pièce d'identité de l'appareil.

```tsx
import * as Device from 'expo-device';
import * as Notifications from 'expo-notifications';
import Constants from 'expo-constants';

async function registerForPushNotificationsAsync() {
  if (!Device.isDevice) {
    console.log("Les Push Notifications ne marchent pas sur simulateur, il faut un vrai téléphone");
    return;
  }

  // ... code de demande de permission vu plus haut ...

  // Récupération du token
  // Le projectId est nécessaire avec les nouvelles versions d'Expo
  const projectId = Constants?.expoConfig?.extra?.eas?.projectId;
  
  const tokenData = await Notifications.getExpoPushTokenAsync({
    projectId, 
  });
  
  console.log("Mon Token est :", tokenData.data);
  return tokenData.data;
}
```

### Outil de test
Une fois que vous avez le token (affiché dans la console), vous n'avez pas besoin de coder un backend tout de suite.
Allez sur l'outil officiel : **Expo Push Notification Tool** (sur le site web d'Expo).
Collez votre token, écrivez un message, et cliquez sur "Send". Votre téléphone devrait sonner.

## 4. Interaction et Redirection

### L'histoire {id="l-histoire_1"}
L'utilisateur clique sur la notification "Nouveau message". Il s'attend à arriver directement sur la conversation, pas sur l'accueil.
Il faut écouter l'événement `addNotificationResponseReceivedListener`.

### Exemple de Routing

```tsx
useEffect(() => {
  // Écouteur de clic
  const subscription = Notifications.addNotificationResponseReceivedListener(response => {
    const data = response.notification.request.content.data;
    
    // Si la notification contient { "screen": "Profile" }
    if (data.screen === 'Profile') {
      navigation.navigate('Profile');
    }
  });

  return () => subscription.remove();
}, []);
```

## TP Récapitulatif : Le Minuteur Pomodoro

Vous allez créer un minuteur de productivité simple.

**Objectifs :**
1.  Un écran avec un gros texte "25:00".
2.  Un bouton "Travailler" qui lance un décompte.
3.  Quand le temps est écoulé (simulez 10 secondes pour le test) :
    *   Envoyer une notification locale "Pause terminée !".
    *   Jouer un son.
4.  Si l'utilisateur clique sur la notification, l'application doit afficher une alerte ou naviguer vers un écran "Pause".

**Conseils :**
*   Utilisez `scheduleNotificationAsync` pour la fin du timer.
*   Utilisez `addNotificationResponseReceivedListener` pour détecter le clic.

#### Correction du TP {collapsible="true"}

```tsx
import React, { useState, useEffect, useRef } from 'react';
import { StyleSheet, Text, View, Button, Alert, Platform } from 'react-native';
import * as Notifications from 'expo-notifications';

// Configuration Handler
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: true,
    shouldSetBadge: false,
  }),
});

export default function PomodoroApp() {
  const [timeLeft, setTimeLeft] = useState(10); // 10 secondes pour le test
  const [isRunning, setIsRunning] = useState(false);
  const notificationListener = useRef<any>();

  // 1. Setup Listeners
  useEffect(() => {
    // Demande permission au montage
    registerForPushNotificationsAsync();

    // Écoute le clic sur la notif
    notificationListener.current = Notifications.addNotificationResponseReceivedListener(response => {
      // Logique de redirection ou d'action
      const type = response.notification.request.content.data.type;
      if (type === 'timer_end') {
        Alert.alert("Bien joué !", "Prenez 5 minutes de pause maintenant.");
      }
    });

    return () => {
      Notifications.removeNotificationSubscription(notificationListener.current);
    };
  }, []);

  // 2. Logique du Timer
  useEffect(() => {
    let interval: NodeJS.Timeout;
    if (isRunning && timeLeft > 0) {
      interval = setInterval(() => {
        setTimeLeft((prev) => prev - 1);
      }, 1000);
    } else if (timeLeft === 0 && isRunning) {
      // Temps écoulé
      setIsRunning(false);
      triggerAlarm();
    }
    return () => clearInterval(interval);
  }, [isRunning, timeLeft]);

  const startTimer = () => {
    setTimeLeft(10); // Reset pour démo
    setIsRunning(true);
  };

  const triggerAlarm = async () => {
    await Notifications.scheduleNotificationAsync({
      content: {
        title: "Session terminée 🍅",
        body: "Bravo ! Il est temps de faire une pause.",
        data: { type: 'timer_end' }, // Données cachées pour le listener
      },
      trigger: null, // null = immédiat
    });
  };

  async function registerForPushNotificationsAsync() {
    const { status } = await Notifications.requestPermissionsAsync();
    if (status !== 'granted') {
      alert('Permission refusée pour les notifications!');
    }
  }

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Pomodoro</Text>
      <Text style={styles.timer}>{timeLeft} s</Text>
      
      <Button 
        title={isRunning ? "En cours..." : "Lancer Session"} 
        onPress={startTimer} 
        disabled={isRunning}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#fff', alignItems: 'center', justifyContent: 'center' },
  title: { fontSize: 32, fontWeight: 'bold', marginBottom: 20 },
  timer: { fontSize: 64, marginBottom: 30, color: '#333' },
});
```

## Auto-évaluation

<div>
Quelle est la différence principale entre une notification locale et une notification push ?

1. La locale est payante, le push est gratuit.
2. La locale est programmée par le téléphone lui-même (offline), le push vient d'un serveur distant (online).
3. La locale n'a pas de son.
4. Le push ne marche que sur iOS.
</div>

<div>
Qu'est-ce qu'un "Expo Push Token" ?

1. Un mot de passe pour se connecter à Expo.
2. Une adresse unique qui identifie un appareil spécifique pour lui envoyer des messages.
3. Une clé de chiffrement.
4. Un jeton de paiement.
</div>

<div>
Par défaut, si l'application est ouverte (foreground), la notification s'affiche-t-elle ?

1. Oui, toujours.
2. Non, il faut configurer le `NotificationHandler` pour forcer l'affichage.
3. Uniquement sur Android.
4. Uniquement si le téléphone vibre.
</div>

<div>
Comment passer des données invisibles (comme un ID de produit ou un nom d'écran) dans une notification ?

1. Dans le titre.
2. Dans le corps du message.
3. Dans l'objet `data` de la notification.
4. C'est impossible.
</div>

<div>
Pourquoi les notifications Push ne fonctionnent-elles généralement pas sur les simulateurs iOS ?
(Question ouverte)
</div>

#### Correction Auto-évaluation {collapsible="true"}

1.  **2. La locale est programmée par le téléphone...** : C'est la distinction clé d'architecture.
2.  **2. Une adresse unique...** : C'est l'équivalent d'une adresse postale pour le téléphone.
3.  **2. Non, il faut configurer le `NotificationHandler`...** : Par défaut, l'OS considère que si l'utilisateur est déjà sur l'app, il n'a pas besoin d'être notifié.
4.  **3. Dans l'objet `data`...** : Cet objet JSON est transmis au listener lors du clic.
5.  **Réponse ouverte :** Les simulateurs iOS ne peuvent pas se connecter aux serveurs APNS (Apple Push Notification Service). Apple restreint cette fonctionnalité aux appareils physiques. (Note : Xcode 14+ permet une simulation limitée, mais le test sur appareil réel reste la norme).

## Conclusion

Vous savez maintenant capter l'attention de l'utilisateur, qu'il soit dans votre application ou non.
Les notifications sont un outil puissant pour :
*   Les rappels (Locales).
*   L'engagement social et les alertes (Push).
*   La navigation profonde (Deep Linking via le clic).

Utilisez ce pouvoir avec sagesse : un utilisateur spammé est un utilisateur perdu.

---

