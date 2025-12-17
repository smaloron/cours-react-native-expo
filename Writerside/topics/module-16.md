Voici le support de cours pour le **Module 16**.

# Module 16 : Animations Natives avec Reanimated

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :
*   Comprendre la différence critique entre le thread JavaScript et le thread UI.
*   Créer des animations fluides à 60 images par seconde (fps) garanties, même sur des appareils anciens.
*   Manipuler des éléments à l'écran avec le doigt (Gestures) grâce à `react-native-gesture-handler`.
*   Animer l'apparition et la disparition d'éléments de liste (Layout Animations).

## Introduction : La quête du 60 FPS

Avez-vous déjà utilisé une application où, lorsque vous faites glisser un élément, il suit votre doigt avec un léger retard ? Comme s'il était attaché à un élastique mou ? C'est une expérience utilisateur médiocre.

Le problème vient de l'architecture historique de React Native. D'un côté, vous avez le monde **JavaScript** (votre code, la logique). De l'autre, le monde **Natif** (l'écran, le rendu UI). Entre les deux, il y a un pont (le "Bridge").

Quand vous animez avec l'API standard, à chaque milliseconde, JS envoie un message : "Bouge de 1 pixel". Le pont est vite saturé. Résultat : l'animation saccade.

**Reanimated** change la donne. C'est comme donner une feuille de route complète au monde Natif et dire : "Exécute ça tout seul, ne m'appelle plus". Le code s'exécute directement sur le thread UI. Résultat : une fluidité parfaite, comme sur une application native pure.

## Notions Abordées

| Notion | Compétence Visée (REAC) |
| :--- | :--- |
| Worklets & Shared Values | Optimiser les performances de l'application mobile. |
| PanGestureHandler | Développer des interactions utilisateur avancées. |
| Layout Animations | Soigner l'expérience utilisateur (UX) et les transitions. |

## 1. Le concept des "Worklets" et Shared Values

### L'histoire
Imaginez que vous êtes chef de chantier (Thread JS). Vous avez un ouvrier (Thread UI).
*   **Méthode classique :** Vous criez chaque instruction : "Lève le bras", "Encore un peu", "Stop". Si vous êtes au téléphone (calcul lourd en JS), l'ouvrier ne bouge plus.
*   **Méthode Worklet :** Vous donnez une petite procédure écrite à l'ouvrier : "Si je siffle, lève le bras de 10cm". L'ouvrier le fait tout seul, même si vous êtes occupé ailleurs.

Ce petit bout de code qui s'exécute chez l'ouvrier (UI Thread), c'est un **Worklet**.

### Diagramme de flux

![](animation.svg)

### Exemple Concret
Pour utiliser Reanimated, on remplace `useState` par `useSharedValue` et on utilise le hook `useAnimatedStyle`.

```tsx
import React, { useEffect } from 'react';
import { View, Button, StyleSheet } from 'react-native';
import Animated, { 
  useSharedValue, 
  useAnimatedStyle, 
  withSpring 
} from 'react-native-reanimated';

export default function WorkletExample() {
  // 1. Une valeur partagée entre JS et UI Thread
  const offset = useSharedValue(0);

  // 2. Un style animé (Worklet) qui réagit aux changements
  const animatedStyles = useAnimatedStyle(() => {
    return {
      transform: [{ translateX: offset.value }],
    };
  });

  const moveSquare = () => {
    // 3. On modifie la valeur. L'UI réagit instantanément.
    // withSpring ajoute un effet de rebond physique naturel
    offset.value = withSpring(Math.random() * 200 - 100);
  };

  return (
    <View style={styles.container}>
      {/* 4. Il faut utiliser une Animated.View */}
      <Animated.View style={[styles.box, animatedStyles]} />
      <Button title="Bouger" onPress={moveSquare} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, alignItems: 'center', justifyContent: 'center' },
  box: { width: 100, height: 100, backgroundColor: 'blue', marginBottom: 20, borderRadius: 10 },
});
```

### Théorie
*   `useSharedValue` : Stocke une donnée (nombre, string, objet) accessible par le thread UI. Contrairement à un state React, changer `.value` ne déclenche pas un re-render complet du composant React, juste une mise à jour de la vue.
*   `useAnimatedStyle` : Crée un objet de style qui se met à jour automatiquement quand la shared value change.
*   `withSpring` / `withTiming` : Fonctions mathématiques qui calculent les valeurs intermédiaires pour créer le mouvement.

### Exercice 1 : Le cœur qui bat
Créez un composant avec une icône (ou un carré rouge) au centre.
Faites en sorte que ce carré grossisse (`scale` de 1 à 1.5) puis revienne à la normale en boucle, indéfiniment.
*Indice : utilisez `withRepeat` et `withSequence`.*

#### Correction exercice 1 {collapsible="true"}

```tsx
import React, { useEffect } from 'react';
import { View, StyleSheet } from 'react-native';
import Animated, { 
  useSharedValue, 
  useAnimatedStyle, 
  withRepeat, 
  withSequence, 
  withTiming, 
  Easing 
} from 'react-native-reanimated';

export default function Heartbeat() {
  const scale = useSharedValue(1);

  const style = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }],
  }));

  useEffect(() => {
    // Séquence : Grossir à 1.5, puis revenir à 1
    // Répéter : -1 signifie "infini"
    // true (reverse) : pour faire l'aller-retour fluide
    scale.value = withRepeat(
      withSequence(
        withTiming(1.5, { duration: 500, easing: Easing.ease }),
        withTiming(1, { duration: 500, easing: Easing.ease })
      ),
      -1, // Répétition infinie
      false // Pas de reverse automatique ici car géré par sequence
    );
  }, []);

  return (
    <View style={styles.container}>
      <Animated.View style={[styles.heart, style]} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center' },
  heart: {
    width: 100,
    height: 100,
    backgroundColor: 'red',
    borderRadius: 50, // Pour faire un rond
  },
});
```

## 2. Interactions Gestuelles (PanGestureHandler)

### L'histoire {id="l-histoire_2"}
Une application mobile sans gestes, c'est comme une voiture sans volant : on ne peut qu'aller tout droit. L'utilisateur veut toucher, glisser, pincer.
Le standard actuel combine `react-native-gesture-handler` (qui capte les doigts) avec `reanimated` (qui bouge les pixels).

### Exemple Concret : Carré déplaçable
Nous allons créer un carré que l'on peut attraper et déplacer, et qui revient à sa place quand on le lâche (effet élastique).

<warning>

N'oubliez pas d'envelopper la racine de votre application (dans `App.tsx` ou `_layout.tsx`) avec `<GestureHandlerRootView style={{ flex: 1 }}>`. Sinon, rien ne marchera sur Android.

</warning>

```tsx
import React from 'react';
import { StyleSheet, View } from 'react-native';
import Animated, { 
  useAnimatedStyle, 
  useSharedValue, 
  withSpring 
} from 'react-native-reanimated';
import { GestureDetector, Gesture } from 'react-native-gesture-handler';

export default function DraggableBox() {
  // Position X et Y
  const translateX = useSharedValue(0);
  const translateY = useSharedValue(0);
  
  // Mémorise la position de départ lors du geste
  const contextX = useSharedValue(0);
  const contextY = useSharedValue(0);

  // Définition du geste
  const pan = Gesture.Pan()
    .onStart(() => {
      // Au début du clic, on sauvegarde la position actuelle
      contextX.value = translateX.value;
      contextY.value = translateY.value;
    })
    .onUpdate((event) => {
      // On ajoute le déplacement du doigt à la position de départ
      translateX.value = contextX.value + event.translationX;
      translateY.value = contextY.value + event.translationY;
    })
    .onEnd(() => {
      // Quand on lâche, on revient au centre (0,0) avec un ressort
      translateX.value = withSpring(0);
      translateY.value = withSpring(0);
    });

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [
      { translateX: translateX.value },
      { translateY: translateY.value },
    ],
  }));

  return (
    <View style={styles.container}>
      <GestureDetector gesture={pan}>
        <Animated.View style={[styles.box, animatedStyle]} />
      </GestureDetector>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center' },
  box: { width: 100, height: 100, backgroundColor: '#8e44ad', borderRadius: 20 },
});
```

### Théorie {id="th-orie_2"}
L'API `GestureDetector` (introduite récemment) permet de définir des gestes de manière déclarative.
*   `onStart` : Le doigt touche l'écran.
*   `onUpdate` : Le doigt bouge (appelé à chaque frame, très rapide).
*   `onEnd` : Le doigt quitte l'écran.

### Exercice 2 : Le Switch manuel
Créez un conteneur gris (la piste) et un cercle blanc (le bouton).
L'utilisateur doit pouvoir glisser le cercle de gauche à droite.
*   Si on lâche le cercle après la moitié de la piste, il doit "snapper" (s'aimanter) à droite (Activé).
*   Sinon, il revient à gauche (Désactivé).
    Changez la couleur du cercle en vert quand il est à droite.

#### Correction exercice 2 {collapsible="true"}

```tsx
import React from 'react';
import { StyleSheet, View, Dimensions } from 'react-native';
import Animated, { 
  useAnimatedStyle, 
  useSharedValue, 
  withSpring, 
  interpolateColor 
} from 'react-native-reanimated';
import { GestureDetector, Gesture } from 'react-native-gesture-handler';

const TRACK_WIDTH = 300;
const KNOB_SIZE = 50;
const MAX_SLIDE = TRACK_WIDTH - KNOB_SIZE;

export default function SwipeSwitch() {
  const translateX = useSharedValue(0);
  const contextX = useSharedValue(0);

  const pan = Gesture.Pan()
    .onStart(() => {
      contextX.value = translateX.value;
    })
    .onUpdate((e) => {
      // Limiter le mouvement entre 0 et MAX_SLIDE
      let newValue = contextX.value + e.translationX;
      if (newValue < 0) newValue = 0;
      if (newValue > MAX_SLIDE) newValue = MAX_SLIDE;
      translateX.value = newValue;
    })
    .onEnd(() => {
      if (translateX.value > MAX_SLIDE / 2) {
        translateX.value = withSpring(MAX_SLIDE); // Go droite
      } else {
        translateX.value = withSpring(0); // Go gauche
      }
    });

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ translateX: translateX.value }],
    backgroundColor: interpolateColor(
      translateX.value,
      [0, MAX_SLIDE],
      ['white', '#2ecc71'] // Blanc à gauche, Vert à droite
    ),
  }));

  return (
    <View style={styles.container}>
      <View style={styles.track}>
        <GestureDetector gesture={pan}>
          <Animated.View style={[styles.knob, animatedStyle]} />
        </GestureDetector>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center' },
  track: {
    width: TRACK_WIDTH,
    height: KNOB_SIZE,
    backgroundColor: '#ddd',
    borderRadius: KNOB_SIZE / 2,
    justifyContent: 'center',
  },
  knob: {
    width: KNOB_SIZE,
    height: KNOB_SIZE,
    borderRadius: KNOB_SIZE / 2,
    borderWidth: 2,
    borderColor: '#ddd',
    position: 'absolute', // Important pour le placer dans la track
  },
});
```

## 3. Layout Animations (Entrée / Sortie)

### L'histoire {id="l-histoire_1"}
Supprimer un élément d'une liste (ex: une tâche terminée) est souvent brutal : l'élément disparaît instantanément et ceux du dessous sautent vers le haut. C'est agressif pour l'œil.
Reanimated fournit des animations "clé en main" pour gérer l'apparition (`Entering`) et la disparition (`Exiting`) ainsi que le réagencement (`Layout`).

### Exemple Concret {id="exemple-concret_1"}

```tsx
import React, { useState } from 'react';
import { View, Text, Button, ScrollView } from 'react-native';
import Animated, { FadeInUp, FadeOutLeft, Layout } from 'react-native-reanimated';

export default function TodoListAnim() {
  const [items, setItems] = useState([1, 2, 3]);

  const addItem = () => setItems([...items, Date.now()]);
  const removeItem = (id: number) => setItems(items.filter(i => i !== id));

  return (
    <View style={{ flex: 1, padding: 20, paddingTop: 50 }}>
      <Button title="Ajouter Item" onPress={addItem} />
      <ScrollView style={{ marginTop: 20 }}>
        {items.map((item) => (
          <Animated.View
            key={item}
            // Animation d'entrée : fondu + glissement vers le haut
            entering={FadeInUp}
            // Animation de sortie : fondu + glissement vers la gauche
            exiting={FadeOutLeft}
            // Animation de layout : fluidifie le mouvement des autres items
            layout={Layout.springify()}
            style={{ 
              backgroundColor: '#eee', 
              padding: 20, 
              marginVertical: 5, 
              borderRadius: 10 
            }}
          >
            <Text onPress={() => removeItem(item)}>Tâche #{item} (Tap to delete)</Text>
          </Animated.View>
        ))}
      </ScrollView>
    </View>
  );
}
```

### Théorie {id="th-orie_1"}
Il suffit d'ajouter les props `entering`, `exiting` ou `layout` à une `Animated.View`. Reanimated propose une bibliothèque d'effets prédéfinis : `FadeIn`, `SlideInRight`, `ZoomOut`, `BounceIn`, etc.

## TP Récapitulatif : "Swipe to Delete"

Vous allez implémenter une interface de liste d'emails classique.

**Objectifs :**
1.  Afficher une liste de messages.
2.  Permettre à l'utilisateur de glisser un message vers la gauche.
3.  Pendant le glissement, révéler un arrière-plan rouge avec un texte "Supprimer".
4.  Si l'utilisateur glisse assez loin, l'élément disparaît avec une animation de Layout, et les éléments du dessous remontent doucement.

**Étapes conseillées :**
1.  Créez un composant `ListItem` qui accepte une prop `onDelete`.
2.  Dans ce composant, utilisez `GestureDetector` pour gérer le `translateX`.
3.  Utilisez `interpolate` pour changer l'opacité du message pendant qu'il glisse (optionnel).
4.  Utilisez `runOnJS` pour appeler la fonction `onDelete` (car on ne peut pas appeler une fonction JS pure directement depuis le thread UI sans cette directive).

#### Correction du TP {collapsible="true"}

```tsx
import React, { useState } from 'react';
import { 
  StyleSheet, Text, View, Dimensions, TouchableOpacity 
} from 'react-native';
import Animated, { 
  useSharedValue, 
  useAnimatedStyle, 
  withSpring, 
  withTiming, 
  runOnJS,
  Layout,
  FadeOut
} from 'react-native-reanimated';
import { 
  Gesture, GestureDetector, GestureHandlerRootView 
} from 'react-native-gesture-handler';

const { width: SCREEN_WIDTH } = Dimensions.get('window');
const TRANSLATE_X_THRESHOLD = -SCREEN_WIDTH * 0.3; // Seuil de 30%

// Composant individuel pour une ligne
const ListItem = ({ item, onRemove }: { item: any, onRemove: () => void }) => {
  const translateX = useSharedValue(0);
  const itemHeight = useSharedValue(70); // Hauteur initiale

  const pan = Gesture.Pan()
    .onChange((event) => {
      // On autorise seulement le glissement vers la gauche
      if (event.translationX < 0) {
        translateX.value = event.translationX;
      }
    })
    .onEnd(() => {
      if (translateX.value < TRANSLATE_X_THRESHOLD) {
        // Glissé assez loin -> Supprimer
        // 1. Animer la sortie hors écran
        translateX.value = withTiming(-SCREEN_WIDTH, undefined, (isFinished) => {
            if (isFinished) {
               // 2. Appeler la fonction de suppression JS
               runOnJS(onRemove)();
            }
        });
      } else {
        // Pas assez loin -> Retour case départ
        translateX.value = withSpring(0);
      }
    });

  const rStyle = useAnimatedStyle(() => ({
    transform: [{ translateX: translateX.value }],
  }));

  const rIconStyle = useAnimatedStyle(() => {
     // L'icone "Supprimer" apparait progressivement
     const opacity = translateX.value < -20 ? 1 : 0;
     return { opacity };
  });

  return (
    <Animated.View 
        layout={Layout.springify()} 
        exiting={FadeOut}
        style={styles.itemContainer}
    >
      {/* Arrière-plan rouge (visible quand on glisse) */}
      <View style={styles.iconContainer}>
         <Animated.Text style={[styles.iconText, rIconStyle]}>
            SUPPRIMER
         </Animated.Text>
      </View>

      {/* Contenu glissable */}
      <GestureDetector gesture={pan}>
        <Animated.View style={[styles.item, rStyle]}>
          <Text style={styles.title}>{item.title}</Text>
          <Text style={styles.subtitle}>{item.subtitle}</Text>
        </Animated.View>
      </GestureDetector>
    </Animated.View>
  );
};

export default function SwipeToDeleteList() {
  const [tasks, setTasks] = useState([
    { id: 1, title: 'Email de Pierre', subtitle: 'Salut, on mange ensemble ?' },
    { id: 2, title: 'Facture Amazon', subtitle: 'Votre commande est expédiée' },
    { id: 3, title: 'Newsletter Tech', subtitle: 'Les nouveautés React Native' },
    { id: 4, title: 'Papa', subtitle: 'Appelle-moi quand tu peux' },
  ]);

  const removeTask = (id: number) => {
    // Cette fonction sera appelée via runOnJS
    setTasks((currentTasks) => currentTasks.filter((t) => t.id !== id));
  };

  return (
    <GestureHandlerRootView style={{ flex: 1, backgroundColor: '#f4f4f4' }}>
      <View style={styles.container}>
        <Text style={styles.headerTitle}>Boîte de réception</Text>
        {tasks.map((task) => (
          <ListItem 
            key={task.id} 
            item={task} 
            onRemove={() => removeTask(task.id)} 
          />
        ))}
      </View>
    </GestureHandlerRootView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, paddingTop: 60, paddingHorizontal: 15 },
  headerTitle: { fontSize: 24, fontWeight: 'bold', marginBottom: 20 },
  itemContainer: { marginVertical: 8 },
  item: {
    height: 70,
    width: '100%',
    backgroundColor: 'white',
    justifyContent: 'center',
    paddingLeft: 20,
    borderRadius: 10,
    // Ombre pour le relief
    shadowColor: '#000',
    shadowOpacity: 0.1,
    shadowOffset: { width: 0, height: 2 },
    shadowRadius: 5,
    elevation: 3,
  },
  title: { fontSize: 16, fontWeight: 'bold' },
  subtitle: { color: 'gray' },
  iconContainer: {
    height: 70,
    width: '100%',
    backgroundColor: '#ff4444',
    position: 'absolute',
    borderRadius: 10,
    justifyContent: 'center',
    alignItems: 'flex-end',
    paddingRight: 20,
  },
  iconText: { color: 'white', fontWeight: 'bold' },
});
```

## Auto-évaluation

<div>
Où s'exécutent les "Worklets" de Reanimated ?

1. Sur le thread JavaScript
2. Sur le thread UI (Natif)
3. Sur un serveur distant
4. Sur le Bridge
</div>

<div>
Quelle fonction permet de modifier une valeur partagée (`SharedValue`) pour créer une animation physique réaliste ?

1. `React.useState`
2. `withSpring`
3. `setTimeout`
4. `withJSON`
</div>

<div>
Quel composant est **obligatoire** pour que les gestes fonctionnent sur Android ?

1. `<View>`
2. `<SafeAreaView>`
3. `<GestureHandlerRootView>`
4. `<Animated.View>`
</div>

<div>
Pour exécuter une fonction JavaScript (comme `setTasks`) depuis un callback d'animation UI, que faut-il utiliser ?

1. `useCallback`
2. `runOnJS`
3. `async / await`
4. `useEffect`
</div>

<div>
Quelle est la prop à utiliser sur une `Animated.View` pour animer automatiquement sa disparition du DOM ? (Réponse courte)
</div>

#### Correction Auto-évaluation {collapsible="true"}

1.  **2. Sur le thread UI (Natif)** : C'est ce qui garantit les performances.
2.  **2. `withSpring`** : Elle simule la physique d'un ressort.
3.  **3. `<GestureHandlerRootView>`** : Sans elle, les événements tactiles ne sont pas captés correctement sur Android.
4.  **2. `runOnJS`** : Le thread UI ne connaît pas vos fonctions JS, il faut explicitement demander à JS de prendre le relais.
5.  **`exiting`** (ex: `exiting={FadeOut}`).

## Conclusion

Vous avez franchi une étape majeure. Vos applications ne sont plus statiques et rigides. Elles "vivent".
*   Avec les **Worklets**, vous garantissez la performance.
*   Avec **Gesture Handler**, vous créez de l'engagement physique.
*   Avec les **Layout Animations**, vous polissez l'expérience visuelle.

La différence entre une app "bof" et une app "wow" réside souvent dans ces micro-interactions.

### Pour aller plus loin
*   **Parallax :** Créez un en-tête d'image qui s'agrandit ou change d'opacité quand on scrolle la liste vers le bas (utiliser `useAnimatedScrollHandler`).
*   **Shared Element Transition :** L'animation complexe où une image d'une liste "vole" pour devenir l'image de l'écran de détail (nécessite `react-native-shared-element` ou la nouvelle implémentation expérimentale de Reanimated 3).

## Suggestions de Projets

*   **Niveau Débutant : Le bouton "Like"**
    *   Au clic, le cœur grossit (scale 1.2) puis reprend sa taille (scale 1) avec un effet de rebond (`withSpring`).

*   **Niveau Intermédiaire : Swipe Tinder**
    *   Une pile de cartes. On glisse à droite pour "J'aime", à gauche pour "Je passe".
    *   Nécessite de gérer la rotation en fonction de la translation X.

*   **Niveau Avancé : Clone de la BottomSheet d'Apple Maps**
    *   Un panneau en bas de l'écran qu'on peut tirer vers le haut.
    *   Il doit avoir des points d'ancrage (fermé, milieu, plein écran).
    *   Il doit suivre le doigt parfaitement et gérer la vélocité au lâcher.